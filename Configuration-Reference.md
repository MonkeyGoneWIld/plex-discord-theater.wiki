# Configuration Reference

Every environment variable, what it does, and when you would change it.

All of these go in `.env` next to `docker-compose.yml`. No quotes around values,
no spaces around the `=`.

Anything not set simply turns its feature off — the related row, tab or button
is hidden rather than broken.

---

## Required

These six must be set or the server refuses to start.

### `DISCORD_CLIENT_ID`

Your Discord Application ID, from **General Information** in the Developer
Portal.

Not a secret — it is served to every viewer's browser.

Read at **runtime**: the server injects it into the page on each request. A
restart is enough to change it, and one container image works for any
deployment.

### `DISCORD_CLIENT_SECRET`

From **OAuth2 → Reset Secret**. A real secret — keep it out of screenshots and
commits.

Also doubles as the fallback encryption key for linked Plex accounts if
`PLEX_LINK_SECRET` is unset, which is why rotating it can force users to relink.

### `PLEX_URL`

Where the **container** reaches Plex. `http://192.168.1.50:32400` or
`http://plex:32400`, never `http://localhost:32400`.

See [Plex Setup](Plex-Setup#setting-plex_url).

### `PLEX_TOKEN`

The server owner's Plex token. Browses the library and starts streams.

See [Plex Setup](Plex-Setup#getting-plex_token).

### `REDIRECT_URI`

Your public HTTPS address, e.g. `https://watch.example.com`. Must match the URL
mapping in the Discord Developer Portal exactly — scheme included, no trailing
slash.

### `ALLOWED_ORIGINS`

Which origins may call the API. Normally identical to `REDIRECT_URI`.

Comma-separated if you genuinely need more than one:
`https://watch.example.com,https://alt.example.com`.

---

## Access control

### `ALLOWED_GUILD_IDS`

Comma-separated Discord server IDs allowed to use this backend. Leave empty to
allow any server the app is installed in.

```env
ALLOWED_GUILD_IDS=123456789012345678,987654321098765432
```

Membership is checked against Discord rather than taken on trust, so a user
cannot simply claim to be in an allowed server.

To find a server ID: enable **Developer Mode** in Discord (**Settings →
Advanced**), then right-click the server icon → **Copy Server ID**.

> This is useful alongside a **verified** app, which cannot be made private —
> see [Private or verified?](Discord-Application-Setup#private-or-verified).

### `ADMIN_SECRET`

Optional shared secret guarding the `/api/plex/hls/sessions` diagnostic
endpoint, which lists active transcode sessions. Leave unset unless you need it.

### `QBT_MANAGER_API_KEY`

Optional shared secret for the private, read-only qBittorrent Manager API. Set
the same value as `THEATER_API_KEY` in `plex-qbt-manager`. Leave unset to disable
the endpoint. See [qBittorrent Manager API](qBittorrent-Manager-API).

---

## Plex extras

### `PLEX_ACCOUNT_TOKEN`

A plex.tv **account** token, as opposed to the **server** token in `PLEX_TOKEN`.

Needed for two things:

- **Plex Discover detail pages.** Without it, searching for a film you do not
  own returns a result whose detail page is blank — the Plex cloud rejects a
  server token.
- **Seerr sign-in.** Requests are made as your Seerr account by authenticating
  with this token, so no Seerr API key is needed.

Falls back to `PLEX_TOKEN` if unset, which will not work for the cloud lookups
above. See [Plex Setup](Plex-Setup#getting-plex_account_token).

### `PLEX_LINK_SECRET`

Encryption key for per-user linked Plex tokens, which are stored encrypted at
rest.

Generate a long random value and **keep it across deployments and backups**:

```bash
openssl rand -hex 32
```

If unset, `DISCORD_CLIENT_SECRET` is used instead — which means rotating that
secret forces every user to relink their Plex account. Setting this explicitly
avoids that coupling.

---

## Video quality

### `VIDEO_BITRATE_KBPS` · `VIDEO_PEAK_BITRATE_KBPS`

Transcode bitrate targets in kbps. Defaults are `12000` average and `20000`
peak.

**Per-viewer bandwidth scales directly with this**, so it is the main lever if
your upload is tight:

| Setting | Roughly | Good for |
|---|---|---|
| `VIDEO_BITRATE_KBPS=4000` | ~4 Mbps each | Tight upload, or many viewers |
| `VIDEO_BITRATE_KBPS=8000` | ~8 Mbps each | A sensible middle |
| `VIDEO_BITRATE_KBPS=12000` | ~12 Mbps each | Default; good quality |

If your room is bigger than three or four people, the [VPS Relay](VPS-Relay) is
a better answer than dropping quality.

---

## Optional integrations

Each of these is covered in more detail in
[Optional Integrations](Optional-Integrations).

| Variable | Unlocks | Get one from |
|---|---|---|
| `TMDB_API_KEY` | Full collection rows and "More Like This" | [TMDB API settings](https://www.themoviedb.org/settings/api) |
| `TVDB_API_KEY` | Missing-episode lists matching Sonarr's numbering | [TheTVDB API](https://thetvdb.com/api-information) |
| `TVDB_PIN` | Only for a subscriber TVDB key; a free project key needs none | Your TVDB account |
| `SEERR_URL` | The Request button | Your Overseerr / Jellyseerr URL |
| `QBT_MANAGER_API_KEY` | Viewer-aware upload budgets and Discord pause state | Generate a long random secret |

---

## VPS relay

### `VPS_RELAY_URL` · `VPS_RELAY_KEY`

Route video segments through a VPS so your home server only uploads one copy.
Setting these also disables peer-to-peer sharing, since the relay makes it
unnecessary.

Full walkthrough: [VPS Relay](VPS-Relay).

---

## Caching and performance

### `THUMB_CACHE_TTL_MS` · `THUMB_CACHE_MAX_MB`

Artwork cache lifetime and size cap. Defaults: 90 days, 10 GB. Raise the cap on
a large library if you see posters reloading.

### `WARM_CACHE` · `WARM_CACHE_MAX_ITEMS` · `WARM_CACHE_DELAY_MS` · `WARM_CACHE_INTERVAL_MIN`

After startup the server walks your library in the background and pre-fetches
what a detail page needs, so opening a title is a cache hit instead of several
round trips while you look at a loading skeleton.

The cache is kept in the data volume, so restarts and updates reuse it: only
titles that changed in Plex are refreshed, plus a weekly freshness pass.

It is deliberately slow — one title at a time with a pause between — so it stays
off the critical path of a server that is also transcoding video.

| Variable | Default | Meaning |
|---|---|---|
| `WARM_CACHE` | `1` | `0` turns it off entirely |
| `WARM_CACHE_MAX_ITEMS` | `600` | Titles to keep warm, newest first |
| `WARM_CACHE_DELAY_MS` | `250` | Pause between titles; raise to tread lighter |
| `WARM_CACHE_INTERVAL_MIN` | `240` | How often to refresh the warmed set |

On a small or underpowered server, `WARM_CACHE=0` is a reasonable choice.

---

## Logging

Everything the server logs goes to `<data>/logs/theater-YYYY-MM-DD.log`.
Connected clients also ship their player events into the same file, so a stream
that died can be reconstructed after the container logs have rolled away.

**Plex and session tokens are redacted automatically.**

| Variable | Default | Meaning |
|---|---|---|
| `LOG_TO_FILE` | `1` | `0` for console only |
| `LOG_DIR` | `/app/data/logs` | Where files are written |
| `LOG_RETENTION_DAYS` | `7` | Days to keep |
| `LOG_MAX_FILE_MB` | `64` | Rotate at this size |
| `DEBUG` | unset | Verbose per-request logging |

Copy logs out of the container:

```bash
docker cp plex-discord-theater:/data/logs ./logs
```

> [!NOTE]
> `DEBUG=1` logs a line for every video segment, keep-alive ping and prefetch
> poll — roughly five times the volume, and one evening's viewing produced
> around 6,700 segment lines. Turn it on to investigate a specific problem, then
> turn it off.

---

## Server

### `PORT`

Port the server listens on inside the container. Default `3000`. Change the
published port in `docker-compose.yml` rather than this, in most cases.

---

## Next

→ [Optional Integrations](Optional-Integrations) · [Troubleshooting](Troubleshooting)
