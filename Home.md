# Plex Discord Theater

A Discord Activity for synchronized watch parties from your own Plex Media
Server. One person hosts, playback stays in lockstep for everyone in the voice
channel, and each viewer picks their own audio track and subtitles.

![A synchronized Plex watch party running inside Discord](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/player.jpg)

---

## I want to…

| | |
|---|---|
| **…set this up for the first time** | Start at [Requirements](Requirements), then [Installation](Installation). Budget about an hour, most of it waiting on DNS and Plex. |
| **…understand the Discord side** | [Discord Application Setup](Discord-Application-Setup) covers creating the app, keeping it private, and the 25-member limit on unverified Activities. |
| **…just use it** | [Using the Activity](Using-the-Activity) is the end-user guide — controls, subtitles, keyboard shortcuts, phone gestures. |
| **…fix something** | [Troubleshooting](Troubleshooting), then [FAQ](FAQ). |
| **…know what a setting does** | [Configuration Reference](Configuration-Reference) documents every environment variable. |

---

## What it does

**Synchronized playback.** The host controls one shared timeline. Pause, seek,
skip intro and next-episode apply to the whole room. The host can grant control
to co-hosts or hand over the host role entirely, and any viewer can politely ask
the host to pause or resume.

**A full Plex browser.** The Plex home screen, your movie and TV libraries,
unified search across both your library and Plex Discover, and title pages with
summaries, ratings, cast, versions and track listings.

**Per-viewer audio, subtitles and quality.** Everyone chooses their own audio
track, subtitles and quality without disturbing anyone else's stream; the
host's tracks are only where the room starts. Two people
can watch the same film in different languages, in sync, and one viewer on a
slow connection or a device that can't decode HEVC gets a stream of their own
rather than lowering everyone's picture.

**The original picture.** Plex copies the video, HEVC included for the players
that can decode it, instead of re-encoding it. Direct Stream is on by default.

**Playback quality-of-life.** Skip intro and skip credits, next episode,
picture-in-picture while you browse, scrub-bar preview thumbnails, volume boost
to 200% for quiet mixes, and a shared queue.

**Personal Plex sync.** Optionally, each viewer links their own Plex account so
their watch progress, watched status and Universal Watchlist stay in sync — while
still streaming from the host's server.

**Requests.** With Seerr connected, request films and seasons you don't own
without leaving Discord.

**Mobile.** Portrait and landscape layouts, with touch gestures for scrubbing and
double-tap to skip.

---

## Before you get excited

> [!WARNING]
> This is an experimental, self-hosted project built primarily with AI-assisted
> tooling. It has not had an external security review. Run it on infrastructure
> you control, for people you know. Do not expose it as a public service.

Two limits are worth knowing before you invest an evening in setup:

1. **Discord requires HTTPS.** Activities load in an iframe, so a bare
   `localhost` address will not work. You need a public HTTPS endpoint — a
   reverse proxy or a Cloudflare Tunnel is fine.
2. **An unverified Discord app only works in servers with fewer than 25
   members.** This is Discord's rule, not this project's. See
   [Discord Application Setup](Discord-Application-Setup#the-25-member-limit) for
   what it means and how to lift it.

---

## Credit and licence

A fork of [ZubyWasTaken/plex-discord-theater](https://github.com/ZubyWasTaken/plex-discord-theater),
where the project and the bulk of its history come from. Licensed
[GPL-3.0](https://github.com/MonkeyGoneWIld/plex-discord-theater/blob/main/LICENSE),
same as upstream.
