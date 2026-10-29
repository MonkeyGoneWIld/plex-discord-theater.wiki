# Updating and Backups

---

## Updating

```bash
cd plex-discord-theater
git pull
docker compose up -d --build
```

`--build` is what picks up the new client bundle after a `git pull`. Changing
*configuration* needs only a restart — settings are read at runtime.

Then confirm it came back:

```bash
docker compose ps
docker compose logs | grep Config
```

### After an update

Ask everyone to **close and reopen the Activity**. Sessions do not survive a
server restart, and they will otherwise see "Session expired" mid-browse.

### If an update breaks something

Roll back to the previous release tag:

```bash
git checkout v2.0.0
docker compose up -d --build
```

Your data is in a Docker volume and is not touched by this.

---

## What persists

Everything lives in SQLite under the container's data volume:

| Data | Notes |
|---|---|
| Sessions | Short-lived; lost on restart, which is fine |
| Room and instance registrations | Rebuilt as people rejoin |
| Local watch history | For users who have **not** linked a Plex account |
| Linked Plex account tokens | **Encrypted at rest** |
| Title details cache | Rebuilt by cache warming; safe to lose |
| Artwork cache | Regenerates itself; safe to lose |

This survives container rebuilds. It does not survive deleting the volume.

The **stream cache** (`stream-cache` in the data folder, or wherever
`STREAM_CACHE_DIR` points) is not kept: it holds copied films only while they
play, each stream's folder goes when it ends, and the whole folder is cleared
when the server starts.

---

## Backups

The thing genuinely worth backing up is **linked account records and local watch
history**. Everything else regenerates.

```bash
docker compose stop
docker run --rm -v plex-discord-theater_data:/data -v "$PWD:/backup" \
  alpine tar czf /backup/theater-data.tar.gz --exclude=stream-cache -C /data .
docker compose start
```

Adjust the volume name to match your `docker-compose.yml`. The `--exclude`
leaves out the stream cache, which can be tens of gigabytes if the server
stopped mid-film and is cleared at the next start anyway.

### Restoring

```bash
docker compose stop
docker run --rm -v plex-discord-theater_data:/data -v "$PWD:/backup" \
  alpine sh -c "rm -rf /data/* && tar xzf /backup/theater-data.tar.gz -C /data"
docker compose start
```

### Back up `.env` too

It holds your Discord secret and Plex tokens. Keep a copy somewhere safe and
**not** in the repository.

> [!IMPORTANT]
> If `PLEX_LINK_SECRET` is unset, linked Plex tokens are encrypted with
> `DISCORD_CLIENT_SECRET`. Restoring a backup after rotating that secret leaves
> every linked account undecryptable, and users must relink. Set
> [`PLEX_LINK_SECRET`](Configuration-Reference#plex_link_secret) explicitly and
> keep it with your backups.

---

## Housekeeping

### Logs

Rotated at 64 MB and kept for 7 days by default. Tune with `LOG_MAX_FILE_MB` and
`LOG_RETENTION_DAYS`.

Pull them out with:

```bash
docker cp plex-discord-theater:/data/logs ./logs
```

### Artwork cache

Capped at 10 GB by default (`THUMB_CACHE_MAX_SIZE`). It manages itself; deleting
it just means posters reload once.

### Stream cache

Copied films past `DIRECT_STREAM_MEMORY_MB` while they play, up to 13.5 GB an
hour for a 30 Mbps Blu-ray, with no limit but the disk. It empties itself as
streams end. If the data volume is on a small or slow disk, point
`STREAM_CACHE_DIR` at an SSD; see
[Stream caches](Configuration-Reference#stream-caches).

### Checking disk use

```bash
docker system df -v | grep plex-discord-theater
```

---

## Moving to another machine

1. Back up the data volume, as above.
2. Copy `.env` across.
3. Clone the repository on the new host.
4. Restore the volume.
5. `docker compose up -d --build`.
6. Repoint DNS or your tunnel at the new host.

If the public address changes, update the URL mapping in the Discord Developer
Portal and both `REDIRECT_URI` and `ALLOWED_ORIGINS`.
