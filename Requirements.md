# Requirements

Check these before starting. Most failed installs come down to one of the first
three.

## You need

| | Why | Notes |
|---|---|---|
| **A Plex Media Server** | The source of everything | Transcoding must work. Direct-play-only setups will not stream to browsers reliably. |
| **Docker** | How this runs | Docker Compose v2 (`docker compose`, not `docker-compose`). |
| **A public HTTPS endpoint** | Discord requirement | See [below](#the-https-requirement). |
| **A Discord account you can make an app with** | The Activity itself | Free. See [Discord Application Setup](Discord-Application-Setup). |
| **A Plex account token** | Library access | The server owner's token. See [Plex Setup](Plex-Setup). |

Building from source instead of using the container also needs **Node.js 24**.

## Hardware, honestly

The Activity itself is light. **Plex's transcoder is not.**

Every watch party is at minimum one transcode. What that costs depends entirely
on your Plex hardware:

- **With hardware transcoding** (Intel Quick Sync, NVENC, or a Plex Pass on
  supported hardware) a 1080p transcode is comfortable on modest kit.
- **Without it**, a single 1080p transcode can saturate several CPU cores. 4K
  source material will likely not keep up at all.

Check Plex's own dashboard while a stream runs. If it says "Transcode (throttled)"
or your CPU pins at 100%, that is your bottleneck, not this project.

## Bandwidth

This is the constraint people underestimate.

By default the server sends **each viewer their own copy** of the stream. At the
default ~12 Mbps target:

| Viewers | Upload needed |
|---|---|
| 1 | ~12 Mbps |
| 4 | ~48 Mbps |
| 8 | ~96 Mbps |

Most home connections do not have that upload headroom. Three options:

1. **Lower the bitrate.** `VIDEO_BITRATE_KBPS=6000` roughly halves it. See
   [Configuration Reference](Configuration-Reference#video-quality).
2. **Use the [VPS Relay](VPS-Relay).** Your server uploads *one* stream to a VPS,
   which fans it out to the room. This is the right answer for rooms above three
   or four people.
3. **Keep the room small.**

## The HTTPS requirement

Discord loads Activities inside an iframe and will not load an insecure origin.
You need a real HTTPS URL pointing at the container.

Any of these work:

- **Cloudflare Tunnel** — easiest, free, no port forwarding, no static IP.
  A [named tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-local-tunnel/)
  gives you a stable address.
- **A reverse proxy** you already run — nginx, Caddy, Traefik — with a
  certificate from Let's Encrypt.
- **Any other public HTTPS endpoint** that can reach the container.

Whatever you choose, the address must be stable. If it changes you have to update
the URL mapping in the Discord Developer Portal every time, which gets old fast.

## Next

→ [Installation](Installation)
