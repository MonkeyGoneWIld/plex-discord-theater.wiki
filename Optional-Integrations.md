# Optional Integrations

Optional services the Activity can use. **All optional.** Anything you do
not configure simply hides its row, tab or button — nothing breaks.

Check what is currently on:

```bash
docker compose logs | grep Config
```

```text
[Config] ✓ TMDB   ✓ TVDB   ✓ Requests   ✓ Discover   · VPS relay (P2P mode)
```

`✓` on, `·` off.

---

## TMDB — collections and recommendations

**Variable:** `TMDB_API_KEY`
**Get one:** [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api) — free

Powers two rows on detail pages:

- **"Also in this collection"** — the whole franchise for a film, with entries
  you do not own marked **Not in library** and requestable if Seerr is set up.
  Without a key this row still appears, but lists only what you already own.
- **"More Like This"** — TMDB's suggestions, owned titles first.
  Hidden entirely without a key.

It also drives cast and crew filmographies on person pages.

**Getting a key:** register a free TMDB account, open API settings, request a
**v3 API key**. Approval is usually instant for personal use.

---

## TVDB — accurate missing-episode lists

**Variable:** `TVDB_API_KEY` (and `TVDB_PIN` for subscriber keys)
**Get one:** [thetvdb.com/api-information](https://thetvdb.com/api-information) — free

Used for exactly one thing: the list of episodes a season is *supposed* to
contain, which drives the missing and not-yet-aired rows on season pages.

**Why it matters.** TVDB is what Sonarr monitors, and TVDB and TMDB do not
always agree about which season an episode belongs to. With only a TMDB key the
list still shows, but on a show where the two disagree it can name episodes that
actually sit in a different season — and requesting those achieves nothing,
because Sonarr numbers them the other way.

If you run Sonarr, set this.

**About the PIN:** a free **project** key needs no PIN. A user-supported
subscriber key does, and it goes in `TVDB_PIN`.

---

## Plex ratings

IMDb, TMDB, Rotten Tomatoes critic and audience ratings come directly from Plex
metadata when available. Episodes show the IMDb and TMDB scores Plex keeps for
each episode. No separate ratings API key is required. Configure
`PLEX_ACCOUNT_TOKEN` for Plex Discover titles, including search results and
recommendations outside your library.

---

## Seerr — requests

**Variable:** `SEERR_URL`
**Needs:** a running [Overseerr](https://overseerr.dev/) or [Jellyseerr](https://github.com/fallenbagel/jellyseerr), plus `PLEX_ACCOUNT_TOKEN`

Adds **Request** buttons to titles not in your library. See
[Requesting Titles](Requesting-Titles) for the user-facing side.

```env
SEERR_URL=https://requests.example.com
PLEX_ACCOUNT_TOKEN=your_plex_account_token
```

Requests authenticate as **your** Seerr account by signing in with
`PLEX_ACCOUNT_TOKEN`. No Seerr admin API key is needed.

> [!NOTE]
> Because every request comes from the same account, Seerr cannot attribute
> requests to individual Discord users, and per-user quotas will not apply.

**Both variables are required.** With `SEERR_URL` but no `PLEX_ACCOUNT_TOKEN`,
the button appears and then fails.

---

## Plex Discover — details for titles you do not own

**Variable:** `PLEX_ACCOUNT_TOKEN`

Not a third-party service — a second Plex credential. Covered in
[Plex Setup](Plex-Setup#the-three-plex-credentials).

Without it, searching for something you do not own returns results whose detail
pages are **blank**. The Plex cloud rejects the server token in `PLEX_TOKEN`, so
an account token is required for those lookups.

This is the single most common "why is this page empty" cause.

---

## qBittorrent upload manager

The private manager API lets `plex-qbt-manager` account for every Theater viewer
and use Theater's real play/pause state even while Plex keeps a transcode alive.
Set `QBT_MANAGER_API_KEY` to enable it. See the complete
[qBittorrent Manager API guide](qBittorrent-Manager-API).

---

## Which should I actually set?

If you want a shortlist:

| Priority | Variable | Why |
|---|---|---|
| **1** | `PLEX_ACCOUNT_TOKEN` | Fixes blank Discover pages; needed by Seerr anyway |
| **2** | `TMDB_API_KEY` | Biggest visible improvement to detail pages |
| **3** | `SEERR_URL` | Only if you already run Seerr |
| **4** | `TVDB_API_KEY` | Only if you run Sonarr and care about season numbering |

---

## After changing any of these

```bash
docker compose up -d
docker compose logs | grep Config
```

All of these take effect on restart.
