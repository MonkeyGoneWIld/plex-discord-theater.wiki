# VPS Relay

Optional. Lets your home server upload **one** copy of the stream while a VPS
fans it out to everyone watching.

> [!NOTE]
> The full step-by-step — VPS provisioning, DNS, SSL, the complete nginx
> configuration and Cloudflare rules — lives in
> [`docs/vps-relay-setup.md`](https://github.com/MonkeyGoneWIld/plex-discord-theater/blob/main/docs/vps-relay-setup.md)
> in the repository, and is kept alongside the code it configures. This page
> covers what it is, whether you need it, and how to decide.

---

## The problem it solves

By default every viewer downloads the stream from your home server. Players on
the same stream share some segments peer-to-peer once their buffers are full,
but that depends on their connections, so upload still scales with the room:

| Viewers | At 8 Mbps each |
|---|---|
| 1 | 8 Mbps |
| 5 | 40 Mbps |
| 10 | **80 Mbps** |

Most home connections cannot do that, and even if yours can, it leaves nothing
for anyone else using Plex. With [Direct Stream](Configuration-Reference#direct_stream)
on, a copied film is the file's own bitrate, often 20 to 30 Mbps for a
Blu-ray, which makes the relay worth more.

With the relay, your home server uploads **one** stream to the VPS. The VPS
serves everyone from its own connection.

```
Without relay:
  Plex (home) ──► Activity (home) ──► Viewer 1
                                 ──► Viewer 2
                                 ──► Viewer 3
  Home upload: N × bitrate

With relay:
  Plex (home) ──► Activity (home) ──► VPS (nginx cache) ──► Viewer 1
                                                       ──► Viewer 2
                                                       ──► Viewer 3
  Home upload: 1 stream
```

Manifests still come from your server directly — they are about 2 KB each, so
they cost nothing.

---

## Do you need it?

| Your situation | Recommendation |
|---|---|
| One or two viewers | No. Not worth the complexity. |
| Three or four viewers, decent upload | Probably not. Try lowering `VIDEO_BITRATE_KBPS` first. |
| Five or more viewers | Yes. |
| Tight home upload at any size | Yes, or accept lower quality. |
| Other people rely on your Plex during parties | Yes. |

The cheaper thing to try first is always
[`VIDEO_BITRATE_KBPS`](Configuration-Reference#video-quality), with
[`DIRECT_STREAM_MAX_KBPS`](Configuration-Reference#direct_stream_max_kbps) for
copies. Halving the bitrate halves the problem, and for many rooms that is
enough.

---

## What you need

- A **VPS** with good bandwidth. The reference guide uses Hetzner; anything with
  a 1 Gbps port is fine. This does not need to be powerful — it caches and
  serves, it does not transcode.
- A **subdomain** pointing at it, e.g. `theater.example.com`
- **nginx** on the VPS
- **SSL**, via Let's Encrypt

---

## Configuration on this side

Once the VPS is set up, two variables:

```env
VPS_RELAY_URL=https://theater.example.com
VPS_RELAY_KEY=a_long_random_shared_secret
```

Generate the key with:

```bash
openssl rand -hex 32
```

The same value goes in the nginx configuration on the VPS. It authenticates the
relay to your backend so the segment endpoint is not open to the world.

Setting these also **disables peer-to-peer sharing**, which the relay makes
unnecessary.

---

## The Discord bit people forget

Add a **second URL mapping** in the Discord Developer Portal:

| Prefix | Target |
|---|---|
| `/theater` | `theater.example.com` |

Without it, Discord's proxy blocks the relay's segments and playback fails with
no clear error. This is the most common relay setup mistake.

---

## Verifying it works

Start a stream and check that segments are being served by the VPS rather than
your home connection — the **stats for nerds** panel (`I` during playback) shows
where segments are coming from.

On the VPS, nginx access logs should show segment requests with cache hits after
the first viewer.

---

## Troubleshooting

| Symptom | Cause |
|---|---|
| Segments return **403** | Key mismatch, or Cloudflare blocking the VPS IP |
| Segments return **502** | VPS cannot reach your backend — DNS, firewall, proxy |
| Playback stutters | nginx is proxying to Plex directly instead of through the Activity backend |
| Discord blocks segments | Missing `/theater` URL mapping |

More in [Troubleshooting](Troubleshooting#vps-relay).

---

## Full setup guide

→ [`docs/vps-relay-setup.md`](https://github.com/MonkeyGoneWIld/plex-discord-theater/blob/main/docs/vps-relay-setup.md)
