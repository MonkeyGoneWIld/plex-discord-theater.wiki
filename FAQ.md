# FAQ

---

### Do my friends need Plex accounts?

**No.** They watch through the server owner's Plex connection. A Plex account is
only needed if someone wants their *own* watch progress and Watchlist synced —
see [Personal Plex Sync](Personal-Plex-Sync).

### Where can the Activity be started?

From any **voice or text channel** of a server the app is added to, through
Discord's App Launcher. Nobody has to be in a voice call. Everyone who launches
it in the same channel lands in the same room, and two channels can run two
different watch parties at once. It also runs in DMs and group DMs.

### Do they need to be in my Discord server?

Yes, to watch in it, or in the DM or group DM it was started in. While your app
is unverified they also need to be added as
[app testers](Discord-Application-Setup#adding-app-testers).

### Why is it limited to 25 people?

That is Discord's rule for unverified Activities, not this project's. It applies
to **server size**, not room size. Getting the app verified lifts it — see
[Verifying the app](Discord-Application-Setup#verifying-the-app).

### How many people can watch at once?

No fixed limit. Your **upload bandwidth** decides. Everyone on the same stream
shares one encode, so the server's work grows with the number of different
streams, not of viewers: a viewer only adds one by needing something different,
such as a lower quality or another codec. Each viewer downloads the stream from
your server; players on the same stream also share segments with each other,
peer to peer, which helps but shouldn't be counted on. Budget the full bitrate
for each person, and above four or five viewers, use the [VPS Relay](VPS-Relay).

### Can everyone have different subtitles?

Yes. Audio track, subtitle track, subtitle timing and look, quality and volume
are all per-viewer. Two people can watch the same film in different languages,
in sync.

The host's tracks are where everyone starts. When the host changes them, the
people still on the host's tracks move too, and anyone who picked their own
stays put. See
[Subtitles and audio, in more detail](Using-the-Activity#subtitles-and-audio-in-more-detail).

### Does one slow viewer lower everyone's picture?

No. A viewer who picks a lower quality, whose player can't decode HEVC or AV1
(such as Discord in Firefox), or whose device keeps dropping frames gets a
stream of their own, and everyone else keeps theirs. That includes the host. A
screen that isn't in HDR is shown the film in SDR without changing anyone
else's picture.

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
strongly recommended: it pins the Node version and the native SQLite module,
and for the [FFmpeg engine](FFmpeg-Engine) it ships Jellyfin's ffmpeg with the
GPU drivers and subtitle fonts. From source, the engine uses the ffmpeg on your
`PATH`, or [`FFMPEG_PATH`](FFmpeg-Engine#ffmpeg_path--ffprobe_path).

### Does it need Plex Pass?

**No.** Without it:

- **Plex re-encodes on the CPU, in H.264 only.** Hardware transcoding and HEVC
  encoding ([`HEVC_TRANSCODE`](Configuration-Reference#hevc_transcode)) are
  Plex Pass features, and a 1080p re-encode on the CPU can take several cores.
- **The [FFmpeg engine](FFmpeg-Engine) doesn't need it.** It re-encodes on the
  container's own GPU (Intel Quick Sync, VAAPI or NVIDIA NVENC), in HEVC with
  HDR kept, whether or not you have Plex Pass.
- **Copies need neither.** [Direct Stream](Configuration-Reference#direct_stream)
  sends the original video, with no re-encode at all.
- **Skip Intro and Skip Credits** need Plex's intro and credit markers, which
  Plex only detects with Plex Pass.

### Why does it transcode instead of direct playing?

Browsers cannot play most of what sits in a Plex library as it is — the
container is wrong even when the codec is fine. Everything goes to the browser
as HLS, made by Plex, or by the container's own ffmpeg with the
[FFmpeg engine](FFmpeg-Engine). With
[Direct Stream](Configuration-Reference#direct_stream), on by default, that is
only a repackage: the video is copied as it is whenever the player can decode
it (H.264, HEVC on most devices, and AV1 on the FFmpeg engine), and only the
sound is converted where it has to be. With `DIRECT_STREAM=0`, or when a copy
isn't possible, the video is re-encoded.

### Why is my stream re-encoded when it could be copied?

Open **Stats for nerds** (`I`): its **Playback** row says why. The usual reasons
are:

- **A subtitle that has to be burned into the picture.** VobSub always has to
  be. PGS does on Plex, but the FFmpeg engine has each player draw it instead.
- **A file above the server's copy limit**, or above your own quality.
- **A player that can't decode the codec.**

The full list is under
[`DIRECT_STREAM`](Configuration-Reference#direct_stream), and for the ffmpeg
engine under [When a stream goes to Plex](FFmpeg-Engine#when-a-stream-goes-to-plex).

### Can I use this over the internet without a domain?

You need *some* public HTTPS address. A free Cloudflare Tunnel gives you one
without a domain or port forwarding, though the temporary form changes on every
restart. See [Requirements](Requirements#the-https-requirement).

### Is my Plex token exposed to viewers?

No. The server makes every Plex call itself and serves every video segment, so
tokens never reach a browser. Linked personal tokens are encrypted at rest, and
the log writer redacts tokens automatically.

### Can someone in the room take control?

Only if the host gives it to them. Control rights are enforced on the **server**,
not in the UI — a modified client cannot pause your room. See
[Hosts, Co-hosts and Viewers](Roles-and-Permissions).

### What happens if the host leaves?

The room picks a successor automatically, and playback continues. It prefers,
in order:

1. someone on the host's own stream, so the room keeps its picture and tracks;
2. a co-host;
3. someone watching rather than browsing the library.

Among equals, whoever joined first takes over.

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
taken on trust. A DM or group DM belongs to no server, so it is refused while
the allowlist is set. See
[Access control](Configuration-Reference#access-control).

### Does this work with Jellyfin or Emby?

No. It is built specifically around Plex's API, library, metadata and watch
history. The [FFmpeg engine](FFmpeg-Engine) only takes over making the streams.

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
