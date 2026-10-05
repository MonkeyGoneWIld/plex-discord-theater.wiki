# Using the Activity

The end-user guide. Nothing here needs admin access — if someone invited you to
a watch party, this is the page you want.

---

## Joining

1. Join the **voice channel** where the party is happening.
2. Click the **rocket icon** in the channel controls.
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

---

## Playback controls

### Everyone

| Control | What it does |
|---|---|
| **Audio track** | Your own choice; nobody else's stream changes |
| **Subtitle track** | Same — your own |
| **Subtitle offset** | Nudge out-of-sync subtitles forward or back |
| **Volume** | Yours alone, and it goes to **200%** for quiet mixes |
| **Stats for nerds** | Codec, bitrate, resolution, buffer health, peers |
| **Ask to pause / resume** | Politely asks whoever is in control |

### Host and co-hosts only

| Control | What it does |
|---|---|
| **Play / pause** | For the whole room |
| **Seek** | Everyone follows |
| **Skip intro / credits** | Everyone follows |
| **Next / previous episode** | Everyone follows |
| **Play version** | Pick between multiple versions of a title |

If you are a viewer, the transport controls are visible but inert. That is
deliberate — you can see what is happening without being able to disrupt it.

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

---

## Picture-in-picture

Press **Back** in the player to keep watching in a small window while you
browse the library.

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

"Watched" here is time spent actually playing the title: paused time and
skipping ahead don't count.

---

## Video zoom

Open **Settings → Zoom** to choose **Original**, **Fill Screen**, **Match Width**,
**Match Height**, **Widescreen (16:9)**, **Ultrawide (21:9)**, or **Custom Zoom**.
Each viewer adjusts only their own picture. Preferences are saved on that device
per movie or TV show and carry across episodes.

Custom Zoom ranges from **50% to 200%**, in **5% steps**, and starts at **100%**
when selected. On desktop, use the zoom control beside Settings or hold **Ctrl**
while scrolling over the video. On mobile, pinch to adjust Custom Zoom; in other
modes, pinch outward for Fill Screen or inward for Original.

---

## Asking the host to pause

If you need a break, use the **raised-hand icon** in the control bar, between
the people list and the stats button.

The host and any co-hosts get a small card asking them to pause or resume. They
can act on it or ignore it. There is a short cooldown, so it cannot be spammed.

This never pauses anything by itself — it is a request, not a control.

---

## Subtitles and audio, in more detail

Every viewer gets their own stream, which is what makes independent track
selection possible. Two people can watch the same film in different languages,
in sync, without either of them affecting the other.

Your choices **carry into the next episode** when the same tracks exist there,
so you set them once at the start of a series rather than every episode.

If subtitles drift, use the **subtitle offset** control in the player bar rather
than re-encoding anything — it shifts them in real time.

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
**History settings** on the History tab (the Watchlist tab, once you have
linked Plex) and choose **Only when I host**.

Linked users also get a **Watchlist** tab backed by their Plex Universal
Watchlist, and can add or remove titles from any detail page.

---

## Suggesting something

Any viewer can queue a title for the host — open a title and use the suggest
control. The host sees it in a banner at the top of the page: clicking it
opens the title, and **Dismiss** clears it.

It is a suggestion, not a command. Only the host decides what plays.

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
| **Buffering** during a host change | Normal briefly — the new host's stream is filling up. |

Anything more stubborn: [Troubleshooting](Troubleshooting).
