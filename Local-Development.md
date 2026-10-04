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
      lib/         API client, preview frames, audio boost
  server/          Express + WebSocket backend
    src/
      routes/      Plex proxy, Discord OAuth, Seerr, ratings, history
      services/    sync (rooms), plex, subtitles, prefetch, logging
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
and streams segments through itself, so it never reaches a browser. Each viewer
gets their own stream, which is what allows independent audio and subtitle
tracks.

**Peer-to-peer** sharing (via `p2p-media-loader`) spreads segment delivery
between viewers when no VPS relay is configured. Setting a relay disables it.

---

## Tech stack

| Layer | Technology |
|---|---|
| Client | React 19, hls.js, p2p-media-loader, Discord Embedded App SDK |
| Server | Express, ws, better-sqlite3, bittorrent-tracker |
| Streaming | Plex HLS transcoding, server-side segment prefetch, optional WebRTC sharing |
| Build | Vite, TypeScript (strict) |
| Infrastructure | Docker, Node.js 24, optional nginx relay |

---

## Tests

```bash
npm test
```

Plain `tsx` scripts rather than a framework — each file runs standalone and
prints its own results. They cover the sync state machine, variant handling,
Plex account sync, subtitle parsing, preview-frame decoding, track preferences,
the audio boost, picture-in-picture motion, scrub-preview speed tiers, the
watched rule, multi-episode files, history settings, the detail cache, Plex
timeline updates and Seerr sessions. Server tests keep their databases in
temporary directories, so `npm test` leaves the `packages/server/data` that
`npm run dev` uses alone.

Two browser fixtures mount the real player and are run by hand rather than by
`npm test`. Start `npm run dev -w packages/client` and open
`/test/pip-interactions.html`; for `/test/media-errors.html`, also run
`node packages/client/test/media-errors-server.mjs`, which needs `ffmpeg` on
the PATH the first time.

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
