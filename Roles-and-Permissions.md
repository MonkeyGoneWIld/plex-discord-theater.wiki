# Hosts, Co-hosts and Viewers

Who can do what, and how the roles move around.

---

## The three roles

| | Host | Co-host | Viewer |
|---|---|---|---|
| Play / pause the room | ✅ | ✅ | — |
| Seek | ✅ | ✅ | — |
| Skip intro / credits | ✅ | ✅ | — |
| Change episode | ✅ | ✅ | — |
| Start a different title | ✅ | — | — |
| Manage the queue | ✅ | — | — |
| Promote / demote co-hosts | ✅ | — | — |
| Hand over the host role | ✅ | — | — |
| End the session | ✅ | — | — |
| Pick own audio / subtitles | ✅ | ✅ | ✅ |
| Move everyone on their tracks to new audio / subtitles | ✅ | — | — |
| Own volume | ✅ | ✅ | ✅ |
| Own quality | ✅ | ✅ | ✅ |
| Stats for nerds | ✅ | ✅ | ✅ |
| Suggest a title | ✅ | ✅ | ✅ |
| Ask for a pause | ✅ | ✅ | ✅ |

The dividing line: **co-hosts drive the current title, the host chooses what the
title is.**

---

## Becoming the host

The **first person to launch** the Activity in a channel becomes the host.

After that, the role moves in one of three ways:

**Deliberately.** The host opens the people list and hands the role to someone
else.

**By promotion.** The host makes someone a co-host, which grants transport
control without giving up the room.

![The people list, with Co-host and Make host beside a viewer](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/people.png)

**Automatically, when the host leaves.** The room picks a successor rather than
collapsing — a co-host first, then whoever has been watching longest, and within
each group whoever joined earliest.

That ordering is deliberate: it avoids handing the room to somebody who joined
thirty seconds ago and is not watching.

---

## What a co-host is for

Two common cases:

- **Bathroom breaks.** Someone else can pause without hunting for you.
- **Long series nights.** Whoever is most awake advances episodes.

Co-hosts cannot start a *different* title, clear the queue, or change roles.
Those stay with the host, so the room cannot be hijacked by someone you gave
pause rights to.

---

## Asking for a pause

Viewers get a **raised-hand icon** in the control bar. Pressing it sends a small
card to the host and every co-host asking them to pause or resume.

- It does not pause anything by itself.
- Only people who can actually act on it see the card.
- There is a cooldown, so it cannot be used to spam the host.
- The card disappears on its own after a while if nobody acts.

![A request to resume, as the host sees it](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/pause-request.png)

---

## Streams versus roles

Worth understanding, because it explains some behaviour that otherwise looks
odd.

Being the **host** is a room role — who is allowed to press pause. Driving a
**stream** is separate. A room can have several streams at once, one for each
audio track, picture subtitle and quality somebody is watching, and each is
kept going by one of the people on it.

When that person leaves, someone else on the same stream takes it over, so
nobody's player restarts. A host who leaves hands the room to someone else in
the same way, preferring someone who is watching. A stream nobody is on any
more is stopped a few minutes later, so coming back out of the browser to it is
instant.

The practical consequence: **a host change no longer restarts anybody's
stream.** A player whose own connection was behind may still buffer briefly. If
it lasts much longer, see
[Troubleshooting](Troubleshooting#buffering-when-the-host-changes).

---

## Ending a session

The host can end the session explicitly, which stops the transcode on the Plex
server and returns everyone to the browser.

The host leaving the player can end it too. **Back** ends it when they have
finished the title, or are watching alone and have played less than a quarter
of it. With others watching, Back asks first: keep watching in
picture-in-picture, or end the stream for everyone. Closing picture-in-picture
ends it as well, asking first when others are watching and the title isn't
finished. See [Picture-in-picture](Using-the-Activity#picture-in-picture).

![The question a host gets when others are watching](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/end-stream.png)

If everyone simply closes the Activity, the session is cleaned up on its own
shortly afterwards.
