# FAQ

---

### Do my friends need Plex accounts?

**No.** They watch through the server owner's Plex connection. A Plex account is
only needed if someone wants their *own* watch progress and Watchlist synced —
see [Personal Plex Sync](Personal-Plex-Sync).

### Do they need to be in my Discord server?

Yes, and they need to be in the **voice channel** to launch the Activity. While
your app is unverified they also need to be added as
[app testers](Discord-Application-Setup#adding-app-testers).

### Why is it limited to 25 people?

That is Discord's rule for unverified Activities, not this project's. It applies
to **server size**, not room size. Getting the app verified lifts it — see
[Verifying the app](Discord-Application-Setup#verifying-the-app).

### How many people can watch at once?

Technically no fixed limit. Practically, your **upload bandwidth** and your
**Plex transcoder** decide. Without a relay, budget the full per-viewer bitrate
for each person. Above four or five viewers, use the [VPS Relay](VPS-Relay).

### Can everyone have different subtitles?

Yes. Audio track, subtitle track, subtitle timing and look, quality and volume
are all per-viewer. Two people can watch the same film in different languages,
in sync.

The host's tracks are where everyone starts. When the host changes them, the
people still on the host's tracks move too, and anyone who picked their own
stays put. See
[Subtitles and audio, in more detail](Using-the-Activity#subtitles-and-audio-in-more-detail).

### Does one slow viewer lower everyone's picture?

No. A viewer who picks a lower quality, or whose player can't decode HEVC (such
as Discord in Firefox), gets a stream of their own, and everyone else keeps
theirs. That includes the host.

### Does one slow viewer hold everyone up?

No. The room only ever waits for the host's picture: when a stream starts,
after the host skips, and if the host's own picture stops. A viewer whose
picture stops buffers on their own screen while everyone else keeps watching,
then comes back where the room is, in one move and without replaying anything.
A viewer who is still loading when the room starts joins in where the room has
got to.

### Does it work on phones?

Yes, in the Discord mobile app, in both portrait and landscape. See
[phone gestures](Using-the-Activity#phone-gestures).

### Can I run this without Docker?

You can — Node 24, `npm install`, `npm run build`, `npm start`. Docker is
strongly recommended because the native SQLite module and Node version pinning
are handled for you.

### Does it need Plex Pass?

Not strictly. But **hardware transcoding** needs Plex Pass, and without hardware
transcoding a single 1080p stream can occupy several CPU cores. Intro and credit
markers also require Plex Pass, so Skip Intro will not appear without it, and so
does HEVC encoding (`HEVC_TRANSCODE`). Copying the video with Direct Stream
needs none of it.

### Why does it transcode instead of direct playing?

Browsers cannot play most of what sits in a Plex library as it is — the
container is wrong even when the codec is fine. Everything goes to the browser
as HLS, which Plex makes. With
[Direct Stream](Configuration-Reference#direct_stream), on by default, Plex only
repackages it: the video is copied as it is whenever the player can decode it
(H.264, and HEVC on most devices), and only the audio is converted. With
`DIRECT_STREAM=0`, or when a copy isn't possible, the video is re-encoded.

### Why is my stream re-encoded when it could be copied?

Open **Stats for nerds** (`I`): its **Playback** row says why. The usual reasons
are picture subtitles (PGS, VobSub), which have to be burned in, a file above
the server's copy limit or your own quality, and a player that can't decode
HEVC. The full list is under
[`DIRECT_STREAM`](Configuration-Reference#direct_stream).

### Can I use this over the internet without a domain?

You need *some* public HTTPS address. A free Cloudflare Tunnel gives you one
without a domain or port forwarding, though the temporary form changes on every
restart. See [Requirements](Requirements#the-https-requirement).

### Is my Plex token exposed to viewers?

No. The backend proxies every Plex API call and every video segment, so tokens
never reach a browser. Linked personal tokens are encrypted at rest, and the log
writer redacts tokens automatically.

### Can someone in the room take control?

Only if the host gives it to them. Control rights are enforced on the **server**,
not in the UI — a modified client cannot pause your room. See
[Hosts, Co-hosts and Viewers](Roles-and-Permissions).

### What happens if the host leaves?

The room picks a successor automatically: a co-host first, otherwise whoever has
been watching longest. Playback continues.

### Does popping the Activity out interrupt the room?

No. Discord reloads the Activity to pop it out and back, and the player comes
back where the room is, usually within a second or two, without anyone else
waiting. See [Popping the Activity out](Using-the-Activity#popping-the-activity-out).

### Why did someone buffer when the host changed?

A host change no longer restarts anybody's stream: someone else on it keeps it
going. A player whose own connection was behind can still buffer briefly. See
[Buffering when the host changes](Troubleshooting#buffering-when-the-host-changes).

### Can I restrict which Discord servers can use my backend?

Yes — `ALLOWED_GUILD_IDS`. Membership is verified against Discord rather than
taken on trust. See
[Access control](Configuration-Reference#access-control).

### Does this work with Jellyfin or Emby?

No. It is built specifically around Plex's API, transcoder and metadata.

### Can I watch something not in my library?

Not directly — but with [Seerr connected](Requesting-Titles) you can request it
from inside the Activity, and watch once it lands.

### Is this affiliated with Plex or Discord?

No. It is an independent, self-hosted project that uses their public APIs.

### Can I use the published container image?

Yes. The image is generic — the server injects your Discord Application ID into
the page at runtime, so the same image works for any deployment. Set
`DISCORD_CLIENT_ID` in your `.env` as usual. See
[Installation](Installation#running-the-published-image-instead).

---

## Still nothing?

→ [Troubleshooting](Troubleshooting), or open an issue on
[GitHub](https://github.com/MonkeyGoneWIld/plex-discord-theater/issues).
