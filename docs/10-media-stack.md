# 10 — Media stack

Jellyfin as the player, with an optional `*arr` layer for library management. The part that matters most is the storage layout — get it wrong and imports silently double your disk usage.

---

## The Pi 5 constraint that shapes everything

**The Pi 5 has no hardware H.264 decoder.** The block that the Pi 4 had was removed from the BCM2712. It has HEVC decode only, and **no hardware encoder at all**.

So on a Pi 5, plan for **direct play** and treat transcoding as a failure mode. A single 1080p H.264 transcode will saturate all four cores and stutter.

Practically:

- Keep media as **H.264 or HEVC video, AAC/AC3 audio, in MP4 or MKV**
- Transcoding gets triggered by unusual codecs, subtitle burn-in, or a client asking for a lower bitrate
- Passing `/dev/dri` through is still worth doing — it helps HEVC decode — but it will not rescue an H.264 transcode

If a file direct-plays, Jellyfin is essentially just serving bytes and CPU stays near idle.

## Jellyfin

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    # Without this the container hostname is its random ID, which changes on
    # every recreate - and Jellyfin derives its default server name from the
    # hostname, so the server silently renames itself after each image update.
    hostname: jellyfin
    user: "1000:1000"
    group_add: ["44", "105"]        # video, render
    devices:
      - /dev/dri:/dev/dri
    volumes:
      - ./config:/config
      - ./cache:/cache
      # Same name inside and out. Mounted READ-ONLY: this library has no
      # automated backup, so the container cannot delete or alter it.
      - /media/ssd/ott:/ott:ro
    ports:
      - "8096:8096"
    healthcheck:
      # The image ships busybox wget, NOT curl. A curl-based healthcheck
      # fails permanently and the container never reports healthy.
      test: ["CMD-SHELL", "wget -q -O /dev/null http://localhost:8096/health || exit 1"]
```

### Name the mount the same on both sides

`/media/ssd/ott` → `/ott`, not `/media`. It costs nothing and removes a whole class of confusion later, when you are reading a compose file six months on and trying to remember which side of the colon you are looking at.

Library paths then read `/ott/movies`, `/ott/tv`, `/ott/music`.

### Read-only is a deliberate choice

If the library has no automated backup, a compromised or misbehaving container should not be able to delete it. Verify it actually applied:

```bash
docker exec jellyfin touch /ott/x
# touch: cannot touch '/ott/x': Read-only file system
```

Drop `:ro` only when you specifically want Jellyfin writing `.nfo` files, artwork or downloaded subtitles alongside the media.

### Naming conventions

Jellyfin matches films from the **path**:

```
movies/Interstellar (2014)/Interstellar (2014).mkv
tv/Breaking Bad/Season 01/Breaking Bad S01E01.mkv
```

The year in brackets does most of the work.

**Music is the opposite** — it is matched from **embedded tags**, not filenames. Artist, Album, Album Artist, track number. A folder called `90s Hits/` full of correctly tagged files will appear organised by their real artists, not as an album. [MusicBrainz Picard](https://picard.musicbrainz.org/) is the standard tool for fixing tags in bulk.

---

## The `*arr` layer

Radarr (films), Sonarr (TV), Lidarr (music), Bazarr (subtitles), Prowlarr (indexer manager) and a download client. They are library managers: they identify, rename, organise and monitor. They are content-agnostic — they do whatever the indexers you configure point at.

### One shared mount, or imports silently cost double

This is the single most important detail:

```yaml
volumes:
  - /media/ssd:/data          # ONE bind, in every container
```

```
/data/downloads     <- download client writes here
/data/ott/movies    <- Radarr imports to here
```

Radarr imports by **hardlink**, which requires the source and destination to be on the **same filesystem** *and* visible under a **single mount** inside the container. Mount downloads and library as two separate volumes and it silently falls back to a full copy — doubling disk usage and taking minutes per file instead of milliseconds.

Verify with the device number, not by eye:

```bash
docker exec radarr stat -c %d /data/downloads
docker exec radarr stat -c %d /data/ott/movies
# identical output = hardlinks will work
```

### Ports collide with everything

On a busy host almost every default is already taken:

| Service | Default | Collides with |
|---|---|---|
| qBittorrent WebUI | 8080 | Pi-hole admin |
| Sonarr | 8989 | — |
| Radarr | 7878 | — |
| Lidarr | 8686 | — |
| Bazarr | 6767 | — |
| Prowlarr | 9696 | — |

Check `sudo ss -tlnp` before adding anything, and set `WEBUI_PORT` explicitly for qBittorrent.

### Keep them off the internet

The `*arr` apps expose API keys, and torrent clients have a poor CVE history. LAN and VPN only. If you need remote access, reach them over the mesh VPN from [07 — Remote access](07-remote-access.md) rather than publishing a hostname.

### What Lidarr is not

Lidarr models **Artist → Album → Track**, sourced from MusicBrainz. It has **no concept of playlists**, and various-artists compilations map onto it poorly.

So a curated collection — "90s favourites", a film soundtrack mix — is not a Lidarr object. Build those as **Jellyfin playlists** instead, which work across artists and albums.

This bites hardest with film music, where tracks are credited to soundtrack albums under the music director rather than the singer. Expect poor matching regardless of source.

---

## Monitoring these services

Each exposes a cheap health endpoint, which makes them easy to probe (see [08 — Monitoring](08-monitoring.md)):

| Service | Endpoint |
|---|---|
| Jellyfin | `/health` |
| Radarr / Sonarr / Lidarr | `/ping` |
| Bazarr | `/` |

Add them the day you deploy them. Services installed and left unmonitored are exactly the ones that fail quietly.

---

## Sourcing

These tools index and organise; they do not supply content. Options that are unambiguously legitimate:

- **Rip discs you own** — MakeMKV plus HandBrake. Personal-backup rules vary by jurisdiction.
- **[The Internet Archive](https://archive.org/details/feature_films)** — a large public-domain film collection, also distributed over BitTorrent, so it works directly with this stack.
- **Purchased DRM-free downloads.**
- **Your own recordings** — home video, and family photos via Immich.

Pointing an automated pipeline at indexers that exist to distribute copyrighted material is a different thing from running the software, and worth being deliberate about rather than drifting into.
