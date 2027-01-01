# Ranch data

Written by the ranch server at Thu Dec 31 2026, 11:15 PM PST, every hour. Times in file names are ranch days; inside files `time_utc` is UTC and `time_local` ranch time. The outage log is `outages.md` and the `YYYY-MM/` folders at the top.

## solar

Every reading from each solar station, about one a minute: `solar/YYYY-MM/<station>-DD.csv` (every value the gear gave). `solar/daily.csv`: a row a station a day (battery low/avg/high, solar and load kWh, kWh into and out of the battery, alarms).

Covers: 2026-11-04 to 2026-12-31 (juniper-butte, pond, st).

## weather

Every reading from the Double Wide weather station: `weather/YYYY-MM/DD.csv`. `weather/daily.csv`: high, low, humidity, wind, gusts, rain, pressure and how many readings were fire weather.

Covers: 2026-11-05 to 2026-12-31.

## pis

Every report from each Pi (about one a minute): `pis/YYYY-MM/<pi>-DD.csv`; `pis/daily.csv` (restarts, quiet gaps, heat, ping, bridge); `pis/YYYY-MM/events.jsonl`; `pis/latest.json`. The server keeps only 30 days of these, so older ones are only here.

Covers: 2026-12-04 to 2026-12-31 (jasper-pond).

## ups

The UPS watch's power events: `ups/YYYY-MM/events.jsonl`.

Covers: 2026-11 to 2026-12.

## firewatch

Fire watch: `firewatch/YYYY-MM/alerts.jsonl` (what was sent), `events.jsonl` (everything it saw: hotspots, dispatch calls, NWS alerts, strikes, evacuation levels), `spread_runs.jsonl`.

Covers: alerts 2026-10 to 2026-12, events 2026-10 to 2026-12, spread_runs 2026-10 to 2026-12.

## ptz

Where the PTZ camera looked and why: `ptz/YYYY-MM/looks.jsonl` (the photos stay on the server); `ptz/calibration.json`.

Covers: 2026-11 to 2026-11.

## smoke

The smoke check's sightings: `smoke/YYYY-MM/sightings.jsonl`.

Covers: nothing (no /srv/ranch/firewatch/smoke/sightings.jsonl on the server).

## board

The ranch board as it is now: `board/tasks.csv`, `projects.csv`, `comments.csv`, `messages.csv`, `people.csv` (git history has every earlier version).

Covers: 1 tasks, 0 projects, 0 comments, 55 messages, 2 users.

## trailcams

`trailcams/daily.csv`: photos a day by camera and animal, Dane's own cameras. `trailcams/health/YYYY-MM/DD.csv`: each camera's status, battery and signal that day; `changes.jsonl`: cameras going dark, coming back, batteries turning critical.

Covers: photos 2024-04-13 to 2026-12-31, health to 2026-12-31.

Never here: photos, the photos' labels, Dane's own stars and tags, logins, keys, invite codes, push tokens or calendar links. Keys, logins, emails and phone numbers are taken out of everything.
