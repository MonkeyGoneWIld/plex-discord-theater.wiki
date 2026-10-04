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
| Own volume | ✅ | ✅ | ✅ |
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

---

## Streams versus roles

Worth understanding, because it explains some behaviour that otherwise looks
odd.

Being the **host** is a room role — who is allowed to press pause. Owning the
**stream** is separate: it is whose transcode the room is currently following.

Usually the same person holds both. They can come apart — for example when the
host leaves and someone else inherits the room while the original stream is
still running.

The practical consequence: **when stream ownership changes, some viewers may
buffer briefly** while the new owner's stream fills. A few seconds is normal. If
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

If everyone simply closes the Activity, the session is cleaned up on its own
shortly afterwards.
