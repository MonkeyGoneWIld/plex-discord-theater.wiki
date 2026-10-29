# Using the Activity

The end-user guide. Nothing here needs admin access — if someone invited you to
a watch party, this is the page you want.

---

## Joining

1. Go to the channel where the party is happening, voice or text. Nobody has
   to be in a voice call.
2. Open the **App Launcher** (the rocket icon in a voice channel's controls,
   or beside the message box in a text channel), or click **Join** on the
   Activity in the channel.
3. Pick the Activity.

Everyone in the channel who launches it lands in the **same room**
automatically. There is nothing to type and no code to share.

If someone is already watching something, you join them mid-film at the right
position.

> **Not seeing the Activity?** You probably need to be added as an app tester —
> ask whoever runs the server, and point them at
> [Adding app testers](Discord-Application-Setup#adding-app-testers).

---

## Finding something to watch

**Home** shows the same rows Plex generates — Continue Watching, recently added,
and its recommendation hubs.

![The home screen](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/home.jpg)

**Search** covers both the local library and Plex Discover. Anything not on the
server is labelled **Not in library**, and can be
[requested](Requesting-Titles) if the server has that set up.

**Title pages** show the description, ratings, cast and crew, collections,
similar titles, the available versions, and the audio and subtitle tracks.

**Episode pages** show the episode's still beside its show, season and
episode number, the date it aired, and its own IMDb and TMDB ratings, with the
synopsis, tracks and buttons below.

**Cast pages** list what the server has for that person first, then the rest of
their filmography.

**Season pages** for TV shows list missing and unaired episodes with their air
dates, and you can play any available episode straight from there.

![A season page](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/season.jpg)

---

## Playback controls

### Everyone

| Control | What it does |
|---|---|
| **Audio track** | Yours alone if you are a viewer or co-host. The host's change also moves everyone still watching the host's tracks |
| **Subtitle track** | The same as audio |
| **Subtitle settings** | Nudge out-of-sync subtitles earlier or later, and change their size, position, colour, background and font |
| **Quality** | **Original**, or **20**, **12**, **10**, **8** or **4 Mbps** (720p) for a slow connection; a lower one is a stream of your own |
| **Volume** | Yours alone, and it goes to **200%** for quiet mixes |
| **Stats for nerds** | Whether the video is copied or re-encoded and why, codec, bitrate, frames, audio, subtitles, sync, buffer, connection and peers, with live graphs coloured by health |
| **Ask to pause / resume** | Politely asks whoever is in control |

Audio, subtitles, quality and zoom are under the settings button in the player
bar; the subtitle timing and look have a button of their own.

| <img src="https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/player-menu-audio.png" alt="The Audio tab" width="200"> | <img src="https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/player-menu-subtitles.png" alt="The Subtitles tab" width="200"> | <img src="https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/player-menu-quality.png" alt="The Quality tab" width="200"> | <img src="https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/player-menu-zoom.png" alt="The Zoom tab" width="200"> |
| :-- | :-- | :-- | :-- |
| Audio | Subtitles | Quality | Zoom |

### Host and co-hosts only

| Control | What it does |
|---|---|
| **Play / pause** | For the whole room |
| **Seek** | Everyone follows |
| **Skip intro / credits** | Everyone follows |
| **Next / previous episode** | Everyone follows |
| **Play version** | Pick between multiple versions of a title |

If you are a viewer, there are no play or skip buttons, and the seek bar can't
be dragged. That is deliberate — you can see where the room is without being
able to move it. The raised hand asks for a pause instead.

![A viewer's player, with a note that the host paused](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/viewer-player.jpg)

### Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `←` / `→` | Skip back / forward 10 seconds |
| `↑` / `↓` | Volume up / down |
| `M` | Mute / unmute |
| `I` | Stats for nerds |

Holding an arrow key stacks the skips into a single seek and shows a running
total, rather than firing dozens of separate ones.

`Space`, `←` and `→` only do anything if you are the host or a co-host. `↑`,
`↓`, `M` and `I` are yours regardless.

### Phone gestures

| Gesture | Action |
|---|---|
| **Single tap** | Show or hide the control bar |
| **Double-tap left third** | Back 10 seconds |
| **Double-tap right third** | Forward 10 seconds |
| **Drag the scrub bar** | Seek, with preview frames |

Play, pause and episode navigation are the three buttons in the middle of the
picture on a phone, rather than in the bottom bar.

![The player on a phone, turned sideways](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/phone-player.jpg)

---

## Picture-in-picture

Press **Back** in the player to keep watching in a small window while you
browse the library.

![Picture-in-picture over a title page](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/pip-title.jpg)

| Action | Desktop | Phone |
|---|---|---|
| **Move it** | Drag it to any edge | Drag it to any edge |
| **Resize it** | Drag a corner | Pinch |
| **Back to full player** | Double-click, or the expand button | Tap |
| **Close it** | The **X** | The **X** |

Starting another title from a title page opens it in the full player. The
next episode, or the host moving the room to another title, stays in the small
window.

What **Back** does depends on who you are:

| You are | Back |
|---|---|
| A viewer | Goes to picture-in-picture |
| The host, watching alone | Goes to picture-in-picture once you have watched a quarter of the title; before that, ends the stream |
| The host, with others watching | Asks: keep watching in picture-in-picture, or end the stream for everyone |
| The host, title finished | Ends the stream; there's nothing left to watch |

![The question a host gets when others are watching](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/end-stream.png)

"Watched" here is time spent actually playing the title: paused time and
skipping ahead don't count.

---

## Popping the Activity out

Discord reloads the Activity when you pop it out into a window of its own, and
again when you bring it back. The player comes back where the room is: what it
had downloaded is kept on your device for the page that replaces it, so it is
usually playing again within a second or two.

Nobody waits for you, the host included; the room plays on. A host alone in the
room has 30 seconds to come back to the same place before the stream ends.

Discord in Firefox doesn't let the Activity keep anything, so there the player
loads again from the server, which takes a few seconds.

---

## Video zoom

Open the player's **Settings → Zoom** to choose **Original**, **Fill Screen**, **Match Width**,
**Match Height**, **Widescreen (16:9)**, **Ultrawide (21:9)**, or **Custom Zoom**.
Each viewer adjusts only their own picture. Preferences are saved on that device
per movie or TV show and carry across episodes.

Custom Zoom ranges from **50% to 200%**, in **5% steps**, and starts at **100%**
when selected. On desktop, use the zoom control beside Settings or hold **Ctrl**
while scrolling over the video. On mobile, pinch to adjust Custom Zoom; in other
modes, pinch outward for Fill Screen or inward for Original.

![The Custom Zoom control](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/player-menu-custom-zoom.png)

---

## Asking the host to pause

If you need a break, use the **raised-hand icon** in the control bar, between
the people list and the stats button.

The host and any co-hosts get a small card asking them to pause or resume. They
can act on it or ignore it. There is a short cooldown, so it cannot be spammed.

![A request to resume, as the host sees it](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/pause-request.png)

This never pauses anything by itself — it is a request, not a control.

---

## Settings

The **Settings** button in the header (the sliders, beside the people list) sets
what every title starts with for you, on this device:

<img src="https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/settings.png" alt="The Settings panel" width="360">

| Section | What it sets |
|---|---|
| **Default quality** | Where every stream starts. Original is the file itself whenever it can be. A quality changed while watching lasts until you close the player |
| **Volume** | Where the next stream starts, up to 200% |
| **Subtitles and audio** | A subtitle language (or off, or whatever you last picked), whether to show subtitles **always** or **only when the audio is in another language**, and an audio language or each title's **original language** |
| **Subtitle look** | Size, position, colour, background, font, bold and italic, with a sample line |
| **Watch history** | **All watch parties**, or **Only when I host** |
| **Saved settings** | Reset everything to the defaults |

A language chosen here stays until you change it here; "last picked" follows
whatever you choose while watching.

---

## Subtitles and audio, in more detail

Everyone watching with the same audio track shares one stream, and anyone who
picks another audio track gets a stream of their own. That is what makes
independent track selection possible. Two people can watch the same film in
different languages, in sync, without either of them affecting the other.

Who a change reaches depends on who makes it:

| You are | Changing audio or subtitles |
|---|---|
| A viewer or co-host | Moves only you. The player says **Changes apply to you only** |
| The host | Moves everyone watching exactly what you are (the same audio and subtitles), each at their own quality; they see **Host is switching audio…** or **…subtitles…**. Anyone who picked their own tracks stays where they are. The player says **Changes apply to everyone watching your stream** |

Quality is always yours alone, the host's included.

Text subtitles are drawn by each player, styled the way Plex draws them, so
picking one doesn't change anybody's stream. Picture subtitles (PGS, VobSub)
have to be burned into the picture, which means a stream for whoever picks them.

![Subtitles drawn by the player, with their timing and look being adjusted](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/subtitle-look.jpg)

Your choices **carry into the next episode** when the same tracks exist there,
so you set them once at the start of a series rather than every episode. A
commentary track you pick stays with that title only.

If subtitles drift, use the **subtitle settings** in the player bar rather than
re-encoding anything: they shift them in real time.

![Subtitle timing and look](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/subtitle-timing.png)

### Quality and HEVC

Most of the time everyone gets the same picture: the original when the server
copies it, or the server's re-encode. Two things give one viewer a stream of
their own without lowering anyone else's:

- **A lower quality**, picked in the player for a slow connection. After a lot
  of buffering the player offers one by itself.
- **A player that can't decode HEVC**, such as Discord in Firefox. It gets an
  H.264 stream, and everyone else keeps HEVC. Moving to a device that can (the
  Discord app, say) puts you back on the HEVC stream.

---

## Watched status and the watchlist

**Mark watched** is on every title page. On a show you can apply it to a single
episode, a whole season, or the entire series.

If you have [linked your Plex account](Personal-Plex-Sync), this writes through
to *your* Plex account. If you have not, it is tracked locally for you.

A title counts as watched once the credits start, or, for titles Plex has no
credits marker for, once you pass the server's watched percentage (90% by
default).

A file that holds two episodes (S02E18-E19) plays as one: both are marked
watched, **Next** skips past both, and the player shows both titles.

To keep watch parties you join as a viewer out of your history, open
**Settings → Watch history** (or **History settings** on the History tab) and
choose **Only when I host**.

![The History tab, with History settings](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/history.jpg)

Linked users also get a **Watchlist** tab backed by their Plex Universal
Watchlist, and can add or remove titles from any detail page.

---

## Suggesting something

Any viewer can queue a title for the host — open a title and use the suggest
control. The host sees it in a banner at the top of the page: clicking it
opens the title, and **Dismiss** clears it.

It is a suggestion, not a command. Only the host decides what plays.

---

## What Discord shows

While the room plays, your Discord profile shows **Watching** with the title,
its artwork and how far through it the room is:

![The Watching card on a Discord profile](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/presence-profile.png)

The invitation in the channel shows the title and the time too:

![The invitation in the channel, with the title and time](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/presence-invite.png)

To show a plain watching status instead, open **People** and turn off **Show
media details on Discord**. It is saved on this device and changes only your
own status; artwork Discord already fetched may stay in its cache for a while.

![The Show media details on Discord setting in People](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/presence-toggle.png)

---

## Roles

Briefly, since it comes up:

- The **host** controls the timeline.
- **Co-hosts** can also pause, resume, seek and change episode.
- **Viewers** watch, pick their own tracks, suggest titles, and can ask for a
  pause.

The host can promote someone to co-host, or hand over the host role entirely. If
the host leaves, the role passes automatically — a co-host first, then whoever
has been in the room longest.

Full detail: [Hosts, Co-hosts and Viewers](Roles-and-Permissions).

---

## When something goes wrong

| You see | What it means |
|---|---|
| **Reconnecting…** | The room connection dropped. Your video keeps playing while it retries. |
| **Session expired** | The server restarted. Close and reopen the Activity. |
| **Unknown instance** | Discord's registration went stale. Close and reopen the Activity. |
| **Host is seeking…** | The host skipped, and your player is loading the new place. |
| **Host is switching audio…** | The host changed tracks, and your player is moving onto their new stream. |
| **Buffering…** | Your connection fell behind the stream. Everyone else keeps watching, and your picture comes back where the room is. If it keeps happening, the player offers a lower quality. |
| An **amber** or **red** connection in Stats for nerds | Amber: the buffer is filling slowly or running down. Red: playback is about to stop for it. |

![Host is seeking…, with the seek bar on where the host is going](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/loading.jpg)

Anything more stubborn: [Troubleshooting](Troubleshooting).
