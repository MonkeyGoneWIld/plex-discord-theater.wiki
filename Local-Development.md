# Local Development

Running from source, and what the thing is built out of.

Not needed to *use* this — see [Installation](Installation) for that.

---

## Getting started

```bash
git clone https://github.com/MonkeyGoneWIld/plex-discord-theater.git
cd plex-discord-theater
npm install
npm run dev
```

That starts the server on port **3000** and the Vite client on port **5173**,
with hot reload on the client.

### The client needs the Discord id at build time in dev

In production the server injects the Discord application id into the page at
request time, so one image works anywhere. In development Vite serves the page
itself and nothing injects anything, so the id has to come from the bundler:

```bash
# packages/client/.env
VITE_DISCORD_CLIENT_ID=your_discord_client_id
```

The client prefers the injected value and falls back to this one, which is why
both paths work without a flag.

### You still need HTTPS

Discord will not load an Activity from `http://localhost`, in development any
more than in production:

```bash
cloudflared tunnel --url http://localhost:5173
```

Point the Discord URL mapping at whatever address that prints. It changes on
every restart, so for anything sustained use a
[named tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-local-tunnel/).

---

## Commands

```bash
npm run dev      # server + client, hot reload
npm run build    # build both packages
npm test         # the test suite
npm start        # run the built server
```

Typechecking is separate from the build on the client, which uses `noEmit`:

```bash
npx tsc --noEmit -p packages/client
npx tsc --noEmit -p packages/server
```

---

## Layout

```
packages/
  client/          React app, served as the Activity
    src/
      components/  Player, Controls, library and detail pages
      hooks/       useDiscord, useSync
      lib/         API client, preview frames, audio boost, quality,
                   subtitles, segment fetching and keeping
  server/          Express + WebSocket backend
    src/
      routes/      Plex proxy, Discord OAuth, Seerr, ratings, history
      services/    sync (rooms), plex, direct stream, subtitles, prefetch,
                   P2P tracker, logging
      middleware/  session auth
docs/              Screenshots and the VPS relay guide
```

Two files carry most of the weight and are worth knowing about before you go
looking: `server/src/routes/plex.ts` (the Plex proxy and transcode session
lifecycle) and `client/src/components/Player.tsx` (the whole playback pipeline).

---

## How the pieces fit

**Rooms** are a WebSocket protocol in `services/sync.ts`. One host drives a
shared timeline; every control message is authorised server-side, so a modified
client cannot pause someone else's room.

**Playback** is Plex's HLS transcoder, proxied. The server holds the Plex token
and streams segments through itself, so it never reaches a browser. A room has
a stream for each audio track, picture subtitle and quality in use (and an
H.264 one for players that can't decode HEVC), shared by everyone on it, which
is what allows independent tracks. Text subtitles are drawn by each player.

**Direct Stream** (`services/direct-stream.ts`) is Plex copying the video
instead of re-encoding it. The server answers a copy's playlist and segments
itself, measured from the segments as they arrive, and keeps them in memory and
then on disk until the stream ends.

**Peer-to-peer** sharing (via `p2p-media-loader`, patched as it is bundled by
`client/p2pCorePatch.ts`) spreads segment delivery between viewers on the same
stream when no VPS relay is configured. Setting a relay disables it.

---

## Tech stack

| Layer | Technology |
|---|---|
| Client | React 19, hls.js, p2p-media-loader, Discord Embedded App SDK |
| Server | Express, ws, better-sqlite3, bittorrent-tracker |
| Streaming | Plex HLS transcoding and Direct Stream copies, server-side segment prefetch and stream cache, optional WebRTC sharing |
| Build | Vite, TypeScript (strict) |
| Infrastructure | Docker, Node.js 24, optional nginx relay |

---

## Tests

```bash
npm test
```

Plain `tsx` scripts rather than a framework — each file runs standalone and
prints its own results. They cover the sync state machine, variant handling
(per-viewer HEVC and quality streams included), Direct Stream, keyframe checks,
stream audio, the Plex proxy paths, the P2P tracker keep-alive and engine patch,
segments fetched in parts, the room and buffer rules, Plex account sync,
subtitle parsing and reading, preview-frame decoding and prefetch, track
preferences, player settings, Stats for nerds, the audio boost,
picture-in-picture motion, scrub-preview speed tiers, the watched rule,
multi-episode files, history settings, the detail cache, Plex timeline updates
and Seerr sessions. Server tests keep their databases in temporary directories,
so `npm test` leaves the `packages/server/data` that `npm run dev` uses alone.

Browser fixtures mount the real components and are run by hand rather than by
`npm test`. Start `npm run dev -w packages/client` and open one of
`/test/pip-interactions.html`, `/test/settings-panel.html`,
`/test/subtitle-panel.html`, `/test/breadcrumbs.html` or `/test/gop-trim.html`.
For `/test/media-errors.html`, also run
`node packages/client/test/media-errors-server.mjs`, which needs `ffmpeg` on
the PATH the first time. `/test/sync-room.html` plays a whole room of players
against the real sync server and P2P tracker; start it with
`npx tsx packages/client/test/sync-room-server.ts` first (the media-errors
fixture's stream has to have been made once).

Note that `tsconfig` includes `src` only, so test files are **not** covered by
`tsc --noEmit`. They typecheck when `tsx` runs them.

---

## Releases

Pushing a `v*` tag runs `.github/workflows/release.yml`, which tests and
typechecks, then builds the container and publishes it to GHCR as
`ghcr.io/monkeygonewild/plex-discord-theater`.

The workflow also accepts a manual dispatch with a tag, so a failed publish can
be retried without moving the tag.

---

## Contributing

This is a fork of
[ZubyWasTaken/plex-discord-theater](https://github.com/ZubyWasTaken/plex-discord-theater).
Changes that belong upstream are better sent there.

GPL-3.0, so anything you distribute built on this carries the same terms.
