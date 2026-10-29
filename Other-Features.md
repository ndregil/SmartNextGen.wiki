# Other Features

## RSS (`cmd_rss.py`)

Supports RSS 2.0/1.0/0.9x, Atom, and JSON Feed. URLs may be scheme-less, `feed://`, or a regular site address (the feed is discovered automatically).

```
addrss https://example.com/feed         # broadcasts only NEW items
addrss 30m https://example.com/feed     # post the 3 latest items every 30 minutes
delrss 2                                # remove by number or URL
listrss
rss [url/number]
```

- Custom interval: 5 minutes – 7 days (`10m`, `1h`, `1d`).
- Maximum 10 feeds per room. Safe downloads (anti-SSRF, 2 MB limit).
- Items are translated automatically to the room language by the AI. Turn off: setting `rss_translate=0` (global) or `rss_tr_<room>=0`.
- Snippet length: setting `rss_snippet` (0–400, default 150). Default interval without schedule: `rss_interval` (default 1800 s).

## Weather (`cmd_weather.py`)

Requires `WEATHER_API_KEY` (OpenWeatherMap). `weather Bandung, Surabaya`. Automatic broadcast every 4 hours for cities added with `addweather` (the default city "Jakarta" is not broadcast).

## World holidays (`cmd_worldholiday.py`)

Source: Nager.Date (free, no key).

```
worldholiday                 # next 5 holidays of the default country (ID)
worldholiday japan           # name or ISO code
worldholiday jp 5            # holidays in May
worldholiday jp year         # all holidays this year
worldholiday today           # countries on holiday today
worldholiday world           # next 7 days
worldholiday countries
holidayalert add|del|list <country>   # automatic morning announcement (max 5 countries/room)
```

Settings: `holiday_country` (default country), `holiday_alert_hour` (announcement hour, default 7).

## Info (`cmd_info.py`)

- `earthquake` / `gempa`: BMKG; `earthquake us` for USGS.
- Automatic broadcast for earthquakes M ≥ 5.0 (checked every 10 minutes), plus Sunday and national holiday announcements at 07:00.

## Seen and Tell

- `seen <nick>`: when last seen (message/join/leave/nick change). Setting `seen_store_msg=0` stops message content from being stored. Data kept for 180 days.
- `tell <nick> <message>`: delivered when the nick speaks or rejoins the room (max 300 characters, 10 messages per target, expires after 30 days). `untell <nick>` cancels.

## Custom aliases (`cmd_alias.py`)

```
galias add pg=ping        # owner, all rooms
alias add t=test          # admin, this room only
alias del t
alias list
```

A trigger must not equal an existing command name, does not appear in `help`, and does not raise permissions.

## Account management (`cmd_admin.py`)

`restart jid2`, `shutdown jid3`, `startup jid3`, `join jid2 room@conference.server`. `restart all` restarts the whole process (reloading code).

## Plugin reload (`cmd_reload.py`)

```
reload rss        # or reload cmd_rss
reload all
reload list
```

The code is checked first (syntax and import); if it fails, the old plugin keeps running. Cannot be reloaded: `cmd_users`, `zz_aliases`, `cmd_reload` (use `restart all`).

## Games and study

`trivia`/`ans`, `guess`, `roll`, `toss`, `wordchain`, `pet`, `feed`, `study`. `study` questions with text are forwarded to the AI.
