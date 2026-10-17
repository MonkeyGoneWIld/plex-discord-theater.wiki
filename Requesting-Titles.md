# Requesting Titles

If the server has Seerr connected, you can request films and shows that are not
in the library without leaving Discord.

Nothing here works unless the administrator has set `SEERR_URL` — see
[Optional Integrations](Optional-Integrations#seerr-requests).

---

## Finding something you do not own

Search covers both the local library and **Plex Discover**. Anything the server
does not have is labelled **Not in library**.

Out-of-library titles also turn up in:

- **Collection rows** on a film's page, showing the rest of its franchise
- **More Like This** suggestions
- **Cast and crew pages**, in the wider filmography
- **Season pages**, as missing or unaired episodes

## Requesting a film

Open the title and press **Request**. That is the whole flow.

![Requesting a film from its title page](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/request-movie.jpg)

## Requesting a show

Shows ask which seasons you want, because you rarely want all of them:

1. Open the show.
2. Press **Request**.
3. Tick the seasons you want.

The grid shows you what is already available and what is already pending, so you
are not requesting something twice.

![Choosing the missing seasons to request](https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/request-seasons.jpg)

## What happens next

The request goes to the administrator's Seerr instance and follows whatever
rules they have configured — it may be approved automatically, or wait for
approval.

Requests are made **as the administrator's Seerr account**, authenticated with
their Plex account token. No Seerr API key is involved, and you do not need a
Seerr login yourself.

> [!NOTE]
> Because every request comes from the same Seerr account, Seerr cannot tell who
> asked. If you need per-user attribution and quotas, this integration is not
> the right tool.

## Missing episodes

Season pages list episodes the server does not have, with air dates for ones
that have not aired yet.

<img src="https://raw.githubusercontent.com/MonkeyGoneWIld/plex-discord-theater/main/docs/screenshots/season-unaired.jpg" alt="A season's unaired episodes, with their air dates" width="560">

If the administrator has set a TVDB key, that list uses the same numbering
Sonarr uses — which matters, because TVDB and TMDB sometimes disagree about
which season an episode belongs to, and requesting the wrong one achieves
nothing.

## Troubleshooting

| Problem | Cause |
|---|---|
| No **Request** button anywhere | `SEERR_URL` not set |
| Request button errors | `PLEX_ACCOUNT_TOKEN` missing or expired |
| Detail pages blank for titles you do not own | `PLEX_ACCOUNT_TOKEN` not set |
| Missing episodes numbered oddly | `TVDB_API_KEY` not set |
