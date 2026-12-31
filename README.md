# Ranch logs and data

Written every hour by the ranch server's outage watch (outages/watch.py and outages/datasets.py in
jasper-automation): the ranch's off-site copy of everything the server records.

- **Something went down?** Read outages.md first: what's answering now, every outage of the last 90
  days with its likely cause, uptime, and the events (server starts and why it was off, address
  moves, services failing, power cuts, the Pis' notes).
- **Solar, weather, the Pis, fire watch, the PTZ, smoke, the UPS, the ranch board, trail cams?**
  Read data.md: what's in each folder and the days it covers. Each has a daily.csv (one row a day)
  for long-term trends, and every reading in per-day files.

The outage log:

| File | What's in it |
|---|---|
| outages.md | The log in words |
| now.json | Each thing checked: answering or not, since when, its address and round trip |
| YYYY-MM/spans.jsonl | Every stretch of up or down for each thing checked (start/end in UTC seconds and ISO) |
| YYYY-MM/events.jsonl | Every event |
| YYYY-MM/latency-DD.csv | Round trips per 15 minutes: checks, how many failed, min/avg/max ms |
| YYYY-MM/journal-DD.log | That day's warnings and errors from the jasper services, the network and UPS units and the kernel (ranch time), with keys, logins, emails and phone numbers taken out |

Things checked: the internet, the Archer router, the weather station's uploads, the DW to ST radios,
the Jasper B radios, the ST and Juniper Butte Cerbo GXs, the PTZ camera and the pond Pi, plus the
ranch server itself. Stretches marked "seed" were worked out afterwards from the solar dashboard's
readings, the weather uploads, the Pis' reports and the boot log, from before the watch started.

Everything else:

| Folder | What's in it |
|---|---|
| solar/ | daily.csv, and YYYY-MM/<station>-DD.csv: every reading (about one a minute) with every value the gear gave |
| weather/ | daily.csv, and YYYY-MM/DD.csv: every reading from the Double Wide station |
| pis/ | daily.csv, YYYY-MM/<pi>-DD.csv (every report), YYYY-MM/events.jsonl, latest.json |
| ups/ | YYYY-MM/events.jsonl: power out, back, shutdowns |
| firewatch/ | YYYY-MM/alerts.jsonl, events.jsonl, spread_runs.jsonl |
| ptz/ | YYYY-MM/looks.jsonl (where it looked and why), calibration.json |
| smoke/ | YYYY-MM/sightings.jsonl |
| board/ | the ranch board now: tasks, projects, comments, messages, people (the git history has every earlier version) |
| trailcams/ | daily.csv (photos a day by camera and animal), health/YYYY-MM/DD.csv (each camera that day), changes.jsonl |

Never here: photos, the photos' labels, Dane's own stars and tags, logins, keys, invite codes, push
tokens or calendar links. A day's file is finished once the day is over and isn't changed after, so
what the server prunes (it keeps 30 days of Pi reports, 400 of solar) stays here.
