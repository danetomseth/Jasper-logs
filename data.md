# Ranch data

Written by the ranch server at Sat Jan 2 2027, 11:16 AM PST, every hour. Times in file names are ranch days; inside files `time_utc` is UTC and `time_local` ranch time. The outage log is `outages.md` and the `YYYY-MM/` folders at the top.

## solar

Every reading from each solar station, about one a minute: `solar/YYYY-MM/<station>-DD.csv` (every value the gear gave). `solar/daily.csv`: a row a station a day (battery low/avg/high, solar and load kWh, kWh into and out of the battery, alarms). `solar/settings.csv`: what each station was set to and every change seen since (the page's own settings, and the pond inverter's settings registers).

Covers: 2026-11-04 to 2027-01-02 (juniper-butte, pond, st).

## weather

Every reading from the Double Wide weather station: `weather/YYYY-MM/DD.csv`. `weather/daily.csv`: high, low, humidity, wind, gusts, rain, pressure and how many readings were fire weather.

Covers: 2026-11-05 to 2027-01-02.

## pis

Every report from each Pi (about one a minute): `pis/YYYY-MM/<pi>-DD.csv`; `pis/daily.csv` (restarts, quiet gaps, heat, ping, bridge); `pis/YYYY-MM/events.jsonl`; `pis/latest.json`. The server keeps only 30 days of these, so older ones are only here. A row with `sent_late` = yes is a reading the Pi kept while it couldn't reach the server (one every five minutes) and sent afterwards; `reports` and the quiet gaps count only what arrived at the time, `kept_readings` the ones sent late.

Covers: 2026-12-04 to 2027-01-02 (jasper-pond).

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

Covers: 1 tasks, 0 projects, 0 comments, 57 messages, 2 users.

## incidents

What went wrong and how it ended: `incidents/incidents.csv` (site, what, when it began and cleared, who acknowledged and closed it, whether a phone alert went out), `notes.csv`, `maintenance.csv` (planned-work windows). The server keeps 400 days; git history has the rest.

Covers: 3 incidents, 0 notes, 0 maintenance windows.

## equipment

The equipment and site list as it is now: `equipment/equipment.csv`, `sites.csv`, and `changes.csv` (every field changed on the server, when and by whom). No passwords or keys are kept in it.

Covers: 4 sites, 25 equipment, 25 changes.

## automation

The automation rules, which only practise: `automation/events.csv` (each time a rule would have switched something or switched it back, was held back by its limits, lost its reading or was paused) and `rules.csv` (where each rule stands). Nothing was switched by any of it.

Covers: 0 lines, 2 rules.

## upkeep

Equipment upkeep as it is now: `upkeep/plans.csv` (each machine's service plans and how often), `services.csv` (every service recorded: date, meter, who, what, parts, cost; `void` = 1 is one crossed out as a mistake), `meters.csv` (hour and mile readings) and `changes.csv`.

Covers: 0 plans, 0 services, 0 meter readings, 0 changes.

## reports

Problem reports from the field as they are now: `reports/reports.csv` (what, where, who, when, done or open, what fixed it, how many photos) and `notes.csv`. The photos stay on the ranch server.

Covers: 0 reports, 0 notes.

## fires

What people added to the fire record: `fires/notes.csv` (a note on a fire, who, when, and what it turned out to be: `wildfire`, `burn`, `false` or `unknown`; `fire_keys` are the record's keys for that fire) and `smoke-reviews.csv` (what a person said a smoke sighting was: `smoke`, `not` with what it was, or `unsure`; `sighting_time` matches `time` in `smoke/`). Every answer is kept, the newest stands. The photos kept as evidence stay on the ranch server.

Covers: 0 notes, 0 smoke reviews.

## trailcams

`trailcams/daily.csv`: photos a day by camera and animal, Dane's own cameras (the models' labels, with a person's correction where someone checked the photo). `trailcams/health/YYYY-MM/DD.csv`: each camera's status, battery and signal that day; `changes.jsonl`: cameras going dark, coming back, batteries turning critical.

Covers: photos 2024-04-13 to 2027-01-01, health to 2027-01-02.

Never here: photos, the photos' labels, Dane's own stars and tags, logins, keys, invite codes, push tokens or calendar links. Keys, logins, emails and phone numbers are taken out of everything.
