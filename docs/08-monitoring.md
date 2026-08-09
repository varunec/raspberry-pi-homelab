# 08 — Monitoring and alerting

Prometheus, Alertmanager, node_exporter, cAdvisor and Grafana on a Raspberry Pi 5 — built alerts-first, because that is where the actual gap was.

---

## The mistake worth avoiding

The obvious way to start is "install Grafana, build a nice dashboard." That is backwards.

Every failure this homelab actually had went unnoticed for weeks or months:

| What happened | Would a dashboard have caught it? |
|---|---|
| 314 unclean shutdowns accumulated | No — a counter nobody read |
| Backup 4 months out of date | No — nothing plotted it |
| A repository silently stopped updating for 6 months | No — a warning line in apt output |
| Boot firmware a year behind | No |
| Application crash logs piling up | No |

**None of these were visualisation failures. They were alerting failures.** A graph only helps in the moment you happen to look at it, and nobody looks at a graph on a Tuesday afternoon to check whether a counter moved.

So: wire alerting first, prove a notification reaches your phone, *then* add dashboards. Otherwise you build a monitoring stack that produces the same silence as having none — but with more confidence attached to it.

## Resource cost on a Pi 5

Measured on an 8 GB Pi 5 running 13 other containers:

| Component | Memory |
|---|---|
| Prometheus | ~110 MB |
| Grafana | ~90 MB |
| node_exporter | ~25 MB |
| cAdvisor | ~60 MB |
| Alertmanager | ~40 MB |

Roughly **350 MB total**, on a host idling at 5% CPU with 5 GB free. Not the constraint people expect it to be.

Prometheus writes continuously to disk, so bound it:

```yaml
- --storage.tsdb.retention.time=90d
- --storage.tsdb.retention.size=8GB
```

---

## Blocker: the memory cgroup is disabled on Raspberry Pi OS

**Check this before deploying cAdvisor**, or you will build container monitoring that silently reports nothing.

```bash
docker stats --no-stream
# NAME              MEM USAGE / LIMIT   MEM %
# gitea             0B / 0B             0.00%     <-- every container
```

```bash
cat /sys/fs/cgroup/cgroup.controllers
# cpuset cpu io pids        <-- no "memory"
```

The Pi **bootloader** injects `cgroup_disable=memory` ahead of anything in `cmdline.txt`, so grepping your own `cmdline.txt` finds nothing and the cause looks invisible. Confirm with:

```bash
cat /proc/cmdline    # the real one, including firmware-injected params
```

Kernel cgroup parameters are applied in command-line order, so appending an enable flag (which lands later) wins:

```bash
# /boot/firmware/cmdline.txt - ONE line, no trailing newline
... cgroup_enable=memory cgroup_memory=1
```

> **`cmdline.txt` must stay a single line.** A stray newline means everything after it is ignored — including `root=`, which leaves the machine unbootable. Verify with `wc -l` (expect `0`) and `grep root= ` before rebooting.

After reboot:

```bash
cat /sys/fs/cgroup/cgroup.controllers
# cpuset cpu io memory pids     <-- memory present
```

Costs 1–2% RAM in accounting overhead. It also unlocks Docker memory limits, which you cannot enforce without it. Raspberry Pi OS disables it by default to reduce SD-card wear — a tradeoff that does not apply when booting from NVMe.

---

## Stack layout

```
/opt/stacks/monitoring/
├── compose.yaml
├── .env                      # Grafana admin password (mode 600)
├── prometheus/
│   ├── prometheus.yml
│   └── alerts.yml
├── alertmanager/
│   └── alertmanager.yml
├── grafana/
│   ├── provisioning/{datasources,dashboards}/
│   └── dashboards/
└── data/{prometheus,alertmanager,grafana}/
```

### Port choices matter on a busy host

Defaults collide with things already running:

| Service | Default | Used here | Collides with |
|---|---|---|---|
| Prometheus | 9090 | **9091** | ownCloud |
| Grafana | 3000 | **3001** | Gitea |
| cAdvisor | 8080 | **8081** | Pi-hole admin |
| Alertmanager | 9093 | 9093 | — |
| node_exporter | 9100 | 9100 | — |

Audit with `sudo ss -tlnp` before choosing.

### node_exporter needs host visibility

```yaml
network_mode: host
pid: host
volumes:
  - /proc:/host/proc:ro
  - /sys:/host/sys:ro
  - /:/host/root:ro,rslave
```

Without `network_mode: host` and `pid: host` it reports the container's view of the world rather than the machine's. Because it is then *not* on the compose network, Prometheus reaches it via:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

---

## Custom metrics without extra containers

A dedicated `smartctl_exporter` works, but the **textfile collector** covers SMART, backup age and apt state in one mechanism — no privileged container, no extra image to keep updated.

```yaml
- --collector.textfile.directory=/host/root/var/lib/node_exporter/textfile
```

A systemd timer writes `.prom` files there every 5 minutes:

```
nvme_unsafe_shutdowns 314
nvme_media_errors 0
nvme_percentage_used 1
apt_security_upgrades_pending 42
config_backup_last_commit_timestamp_seconds 1786288889
```

Grant only what the script needs:

```
varun ALL=(root) NOPASSWD: /usr/sbin/nvme smart-log /dev/nvme0n1
```

### Two bugs this cost me

**1. `grep -c` breaks the naive idiom.** It prints `0` **and** exits 1 when there are no matches:

```bash
D="$(grep -c ' SHUTDOWN ' file || echo 0)"   # WRONG: D becomes "0\n0"
```

Both zeros are captured, producing a stray bare `0` line in the `.prom` file. node_exporter rejects it as `invalid metric name` and **discards the entire file** — every custom metric vanishes, with no clue at the Prometheus end. Correct form:

```bash
D="$(grep -c ' SHUTDOWN ' file 2>/dev/null)"; D="${D:-0}"
```

Catch it with the collector's own health metric:

```bash
curl -s localhost:9100/metrics | grep node_textfile_scrape_error
# node_textfile_scrape_error 0     <-- 1 means your file is being thrown away
```

Also write `.prom` files **atomically** (temp file + `mv`) — node_exporter may read the directory mid-write.

**2. Repository health cannot be inferred from file mtimes.** My first attempt compared each apt index's age against the freshest and flagged 4 broken repos. All four were fine: Debian *stable*'s index legitimately goes weeks unchanged, so age cannot distinguish "nothing new" from "failed to fetch".

Do a real check instead, on a daily timer:

```bash
apt-get update --error-on=any    # non-zero if ANY repo failed
```

This matters because apt reports a failed signature check as a **warning** and keeps serving its stale cached index — the exact failure that froze a third-party repo here for six months.

---

## Alerts worth having

Twelve rules, each mapped to something that actually went wrong:

```yaml
- alert: UncleanShutdownDetected
  expr: increase(nvme_unsafe_shutdowns[1h]) > 0
  labels: { severity: critical }

- alert: SSDMediaErrors
  expr: nvme_media_errors > 0        # must always be zero
  for: 5m

- alert: BackupStale
  expr: (time() - backup_last_success_timestamp_seconds) / 86400 > 30

- alert: AptRepoBroken
  expr: apt_repo_errors > 0
  for: 1h
```

Plus host down, disk filling (per mount), temperature, memory pressure, reboot, SSD wear, pending security updates.

Use an inhibit rule so one dead host does not fire everything at once:

```yaml
inhibit_rules:
  - source_matchers: [severity="critical", alertname="HostDown"]
    target_matchers: [severity=~"warning|info"]
    equal: [instance]
```

---

## Delivering alerts to a phone

**Use an external notification service, not a self-hosted one.** A notifier running on the machine it monitors dies together with the thing it is supposed to tell you about. [ntfy.sh](https://ntfy.sh) is free, needs no account, and has apps for both platforms.

### Alertmanager cannot set custom headers

ntfy reads title, priority and tags from HTTP headers, and Alertmanager's `webhook_configs` provides no way to set them. POSTing raw Alertmanager JSON "works" but arrives as an unreadable blob on a phone.

A ~120-line stdlib Python service bridges it — receives the webhook, formats it, POSTs to ntfy with proper headers. Run it as a hardened systemd unit:

```ini
[Service]
EnvironmentFile=/etc/alertmanager-ntfy.env
DynamicUser=yes
NoNewPrivileges=yes
ProtectSystem=strict
```

Map severity to ntfy priority (`critical`→5, `warning`→4, `info`→3) and send resolved notifications with a distinct tag.

### Keep the topic out of version control

On ntfy.sh, **the topic name is the only thing protecting your alert stream** — anyone who knows it can read your alerts and publish fake ones. Generate a long random one:

```bash
TOPIC="rpi-$(openssl rand -hex 16)"
```

Put it in `/etc/alertmanager-ntfy.env` at mode `600`, **not** in `alertmanager.yml`, which is world-readable and gets collected by config backups. Verify:

```bash
grep -c ntfy.sh /opt/stacks/monitoring/alertmanager/alertmanager.yml   # expect 0
```

### Prove delivery, don't assume it

Inject a real alert and read the message back off the topic:

```bash
curl -XPOST localhost:9093/api/v2/alerts -H 'Content-Type: application/json' -d '[{
  "labels": {"alertname":"DeliveryTest","severity":"warning"},
  "annotations": {"summary":"End-to-end test"},
  "startsAt": "'"$(date -Iseconds)"'"}]'

sleep 45   # group_wait is 30s by default
curl -s "https://ntfy.sh/$TOPIC/json?poll=1"
```

This is worth the effort. During this build a guard clause silently skipped adding `extra_hosts` to the Alertmanager service — every service showed healthy, and the webhook could never have resolved its target. Nothing would have surfaced that until a real alert failed to arrive months later.

---

## cAdvisor

```yaml
image: gcr.io/cadvisor/cadvisor:v0.55.1
privileged: true
devices: [/dev/kmsg:/dev/kmsg]
command:
  - --docker_only=true
  - --housekeeping_interval=30s
  - --disable_metrics=percpu,sched,tcp,udp,advtcp,process,hugetlb,referenced_memory,cpu_topology,resctrl
```

The default metric set is a firehose and expensive on a Pi; trim it.

> **Version tags are not contiguous.** `v0.53.0` looks like it should exist and does not — published tags jump `0.52.1 → 0.54.1 → 0.55.1`. Query the registry rather than guessing:
> ```bash
> curl -s https://gcr.io/v2/cadvisor/cadvisor/tags/list | python3 -m json.tool
> ```

---

## Grafana

Provision the datasource and dashboards **from disk** so they survive a container rebuild:

```
grafana/provisioning/datasources/prometheus.yml
grafana/provisioning/dashboards/default.yml
grafana/dashboards/*.json
```

The datasource URL is the **internal** port, not the published one — container-to-container on the compose network:

```yaml
url: http://prometheus:9090      # not :9091
```

Harden the defaults:

```yaml
- GF_AUTH_ANONYMOUS_ENABLED=false
- GF_USERS_ALLOW_SIGN_UP=false
- GF_ANALYTICS_REPORTING_ENABLED=false
- GF_ANALYTICS_CHECK_FOR_UPDATES=false
```

Put the admin password in `.env` at mode `600`, never inline in `compose.yaml`.

---

## Verifying the whole thing

```bash
# Targets - all should be "up"
curl -s localhost:9091/api/v1/targets | python3 -m json.tool | grep -e health -e scrapeUrl

# Rules loaded
curl -s localhost:9091/api/v1/rules | python3 -m json.tool | grep alertname

# Custom metrics arrived
curl -s 'localhost:9091/api/v1/query?query=nvme_unsafe_shutdowns'

# Textfile collector healthy
curl -s localhost:9100/metrics | grep node_textfile_scrape_error

# Container metrics (proves the cgroup fix)
curl -s 'localhost:9091/api/v1/query?query=container_memory_working_set_bytes'
```

If container memory returns nothing, revisit the cgroup section above.

---

## What this still does not do

Monitoring tells you something broke. It does not fix it, and it is **not a backup**. A perfectly instrumented Pi with no backups still loses everything when the SSD fails — you will simply get a very precise notification about it.

See [06 — Lessons](06-lessons.md) for the priority order.
