# Ranch outage log

Written by the ranch server (outages/watch.py) at Tue Dec 15 2026, 11:21 AM PST. Times are ranch time (America/Los_Angeles). Outages shorter than 2 minutes are counted, not listed.

## Now

- Double Wide / Ranch server: answering, since Fri Dec 4, 5:03 PM, 192.168.0.121
- Double Wide / Internet: answering, since Sat Dec 12, 3:55 AM, 32 ms, answered by Cloudflare
- Double Wide / Archer router: answering, since Mon Dec 7, 8:20 PM, 1 ms, 192.168.0.1
- Double Wide / Weather station: answering, since Fri Dec 4, 5:06 PM, last upload 59 s ago
- Double Wide / DW to ST radio, Double Wide end: answering, since Mon Dec 7, 8:20 PM, 1 ms, 192.168.0.112, answering at 192.168.0.112, not its usual 192.168.0.111 (found by its MAC); reserve 192.168.0.111 for it in the Archer
- ST / DW to ST radio, ST end: DOWN, since Tue Dec 15, 8:54 AM, 192.168.0.175, no answer at 192.168.0.175; its MAC isn't on the network either
- ST / Jasper B radio, ST end: DOWN, since Tue Dec 15, 8:54 AM, 192.168.0.155, no answer at 192.168.0.155; its MAC isn't on the network either
- ST / ST Cerbo GX: DOWN, since Tue Dec 15, 8:25 AM, 192.168.0.101, another device (ac:a7:f1:bf:30:0e) has 192.168.0.101 now, and this one isn't on the network
- Juniper Butte / Jasper B radio, Juniper Butte end: DOWN, since Tue Dec 15, 8:37 AM, 192.168.0.101, another device (ac:a7:f1:bf:30:0e) has 192.168.0.101 now, and this one isn't on the network
- Juniper Butte / Juniper Butte Cerbo GX: DOWN, since Tue Dec 15, 8:54 AM, 192.168.0.125, no answer at 192.168.0.125; its MAC isn't on the network either
- Juniper Butte / PTZ camera: has never answered, 192.168.0.228, no answer at 192.168.0.228; its MAC isn't on the network either
- Pond Conex / Pond Pi: DOWN, since Fri Dec 4, 6:29 PM, 192.168.0.106, no answer at 192.168.0.106; its MAC isn't on the network either

## Outages, last 90 days

### Fri Dec 4, 6:29 PM until now (10 days 16 h, still going)

Down: Internet, DW to ST radio, ST end, Jasper B radio, ST end, ST Cerbo GX, Jasper B radio, Juniper Butte end, Juniper Butte Cerbo GX and Pond Pi

Likely: Everything at ST and past it (Juniper Butte, Pond Conex) stopped answering. So it was the DW to ST radio link, ST's PoE injector (it latched off once, on Nov 5, 2026) or ST's battery.

- Pond Pi: 6:29 PM to 8:20 PM (3 days 1 h)
- Juniper Butte Cerbo GX: 10:01 AM to 10:07 AM (6 min)
- ST Cerbo GX: 10:01 AM to 10:07 AM (6 min)
- Juniper Butte Cerbo GX: 10:09 AM to 10:14 AM (5 min)
- ST Cerbo GX: 10:09 AM to 10:14 AM (5 min)
- Juniper Butte Cerbo GX: 8:27 PM to 8:31 PM (4 min)
- ST Cerbo GX: 8:27 PM to 8:31 PM (4 min)
- Juniper Butte Cerbo GX: 7:17 AM to 7:20 AM (3 min)
- ST Cerbo GX: 7:17 AM to 7:20 AM (3 min)
- Juniper Butte Cerbo GX: 12:27 PM to 3:08 PM (2 h 41 min)
- ST Cerbo GX: 1:14 PM to 1:18 PM (4 min)
- Pond Pi: 8:20 PM still down (7 days 15 h)
- Jasper B radio, Juniper Butte end: 10:13 PM to 10:14 PM (1 min)
- Juniper Butte Cerbo GX: 10:13 PM to 10:14 PM (1 min)
- Jasper B radio, Juniper Butte end: 12:05 AM to 12:06 AM (1 min)
- Juniper Butte Cerbo GX: 12:05 AM to 12:06 AM (1 min)
- Jasper B radio, Juniper Butte end: 5:14 AM to 5:15 AM (1 min)
- Juniper Butte Cerbo GX: 5:14 AM to 5:15 AM (1 min)
- Jasper B radio, Juniper Butte end: 7:32 AM to 8:19 AM (47 min)
- Juniper Butte Cerbo GX: 7:32 AM to 8:12 AM (40 min)
- Jasper B radio, Juniper Butte end: 8:23 AM to 9:34 AM (1 h 11 min)
- Juniper Butte Cerbo GX: 8:23 AM to 9:22 AM (59 min)
- Jasper B radio, Juniper Butte end: 3:33 PM to 3:34 PM (1 min)
- Juniper Butte Cerbo GX: 3:33 PM to 3:34 PM (1 min)
- Jasper B radio, Juniper Butte end: 9:26 PM to 9:27 PM (1 min)
- Jasper B radio, ST end: 10:37 PM to 10:38 PM (1 min)
- Jasper B radio, Juniper Butte end: 3:27 AM to 3:28 AM (1 min)
- Juniper Butte Cerbo GX: 3:27 AM to 3:28 AM (1 min)
- Jasper B radio, Juniper Butte end: 1:02 PM to 1:03 PM (1 min)
- Juniper Butte Cerbo GX: 1:02 PM to 1:03 PM (1 min)
- Jasper B radio, Juniper Butte end: 2:12 PM to 2:13 PM (1 min)
- Jasper B radio, ST end: 2:15 PM to 2:16 PM (1 min)
- Jasper B radio, ST end: 3:16 PM to 3:17 PM (1 min)
- Jasper B radio, Juniper Butte end: 3:21 PM to 3:22 PM (1 min)
- Juniper Butte Cerbo GX: 4:28 PM to 4:29 PM (1 min)
- Jasper B radio, ST end: 6:22 PM to 6:23 PM (1 min)
- Jasper B radio, Juniper Butte end: 7:02 PM to 7:03 PM (1 min)
- Jasper B radio, ST end: 7:07 PM to 7:08 PM (1 min)
- Jasper B radio, ST end: 7:44 PM to 7:45 PM (1 min)
- Jasper B radio, Juniper Butte end: 9:31 PM to 9:32 PM (1 min)
- Juniper Butte Cerbo GX: 9:31 PM to 9:32 PM (1 min)
- Jasper B radio, Juniper Butte end: 12:09 AM to 12:10 AM (1 min)
- Jasper B radio, Juniper Butte end: 10:08 PM to 10:09 PM (1 min)
- Juniper Butte Cerbo GX: 10:08 PM to 10:09 PM (1 min)
- Jasper B radio, Juniper Butte end: 6:15 AM to 6:16 AM (1 min)
- Juniper Butte Cerbo GX: 6:15 AM to 6:16 AM (1 min)
- Jasper B radio, Juniper Butte end: 1:42 PM to 1:43 PM (1 min)
- Jasper B radio, Juniper Butte end: 1:45 PM to 1:46 PM (1 min)
- Jasper B radio, Juniper Butte end: 2:55 PM to 2:56 PM (1 min)
- Juniper Butte Cerbo GX: 2:55 PM to 2:56 PM (1 min)
- Jasper B radio, Juniper Butte end: 8:07 PM to 8:08 PM (1 min)
- Juniper Butte Cerbo GX: 8:07 PM to 8:08 PM (1 min)
- Jasper B radio, Juniper Butte end: 9:18 PM to 9:19 PM (1 min)
- Juniper Butte Cerbo GX: 9:18 PM to 9:19 PM (1 min)
- Jasper B radio, Juniper Butte end: 1:11 AM to 1:12 AM (1 min)
- Jasper B radio, Juniper Butte end: 2:48 AM to 2:49 AM (1 min)
- Jasper B radio, ST end: 3:42 AM to 3:43 AM (1 min)
- Internet: 3:54 AM to 3:55 AM (1 min)
- Jasper B radio, Juniper Butte end: 1:19 PM to 1:20 PM (1 min)
- Juniper Butte Cerbo GX: 1:19 PM to 1:20 PM (1 min)
- Jasper B radio, Juniper Butte end: 6:04 PM to 6:05 PM (1 min)
- Juniper Butte Cerbo GX: 6:04 PM to 6:05 PM (1 min)
- Jasper B radio, Juniper Butte end: 2:41 AM to 2:42 AM (1 min)
- Juniper Butte Cerbo GX: 2:41 AM to 2:42 AM (1 min)
- Jasper B radio, Juniper Butte end: 4:57 AM to 4:58 AM (1 min)
- Juniper Butte Cerbo GX: 4:57 AM to 4:58 AM (1 min)
- Jasper B radio, Juniper Butte end: 7:21 AM to 7:22 AM (1 min)
- Jasper B radio, Juniper Butte end: 5:33 PM to 5:34 PM (1 min)
- DW to ST radio, ST end: 6:11 PM to 7:48 AM (13 h 37 min)
- Jasper B radio, ST end: 6:11 PM to 7:43 AM (13 h 32 min)
- Jasper B radio, Juniper Butte end: 6:11 PM to 7:48 AM (13 h 37 min)
- Juniper Butte Cerbo GX: 6:11 PM to 7:42 AM (13 h 31 min)
- ST Cerbo GX: 6:11 PM to 7:42 AM (13 h 31 min)
- Jasper B radio, Juniper Butte end: 3:44 PM to 3:45 PM (1 min)
- Juniper Butte Cerbo GX: 3:44 PM to 3:45 PM (1 min)
- DW to ST radio, ST end: 4:45 PM to 8:20 AM (15 h 35 min)
- Jasper B radio, ST end: 4:45 PM to 8:19 AM (15 h 34 min)
- Jasper B radio, Juniper Butte end: 4:45 PM to 8:35 AM (15 h 50 min)
- Juniper Butte Cerbo GX: 4:45 PM to 8:19 AM (15 h 34 min)
- ST Cerbo GX: 4:45 PM to 8:20 AM (15 h 35 min)
- DW to ST radio, ST end: 8:25 AM to 8:36 AM (11 min)
- Jasper B radio, ST end: 8:25 AM to 8:36 AM (11 min)
- Juniper Butte Cerbo GX: 8:25 AM to 8:35 AM (10 min)
- ST Cerbo GX: 8:25 AM still down (2 h 56 min)
- DW to ST radio, ST end: 8:37 AM to 8:52 AM (15 min)
- Jasper B radio, ST end: 8:37 AM to 8:52 AM (15 min)
- Jasper B radio, Juniper Butte end: 8:37 AM still down (2 h 44 min)
- Juniper Butte Cerbo GX: 8:37 AM to 8:52 AM (15 min)
- DW to ST radio, ST end: 8:54 AM still down (2 h 27 min)
- Jasper B radio, ST end: 8:54 AM still down (2 h 27 min)
- Juniper Butte Cerbo GX: 8:54 AM still down (2 h 27 min)

### Fri Dec 4, 4:21 PM to 5:12 PM (51 min)

Down: Ranch server, Weather station, ST Cerbo GX, Juniper Butte Cerbo GX and Pond Pi (worked out afterwards from other records)

Likely: Everything at ST and past it (Juniper Butte, Pond Conex) stopped answering. So it was the DW to ST radio link, ST's PoE injector (it latched off once, on Nov 5, 2026) or ST's battery.

- Weather station: 4:21 PM to 4:45 PM (25 min)
- Ranch server: 4:46 PM to 5:03 PM (17 min)
- Juniper Butte Cerbo GX: 5:03 PM to 5:12 PM (9 min)
- Pond Pi: 5:03 PM to 5:11 PM (8 min)
- ST Cerbo GX: 5:03 PM to 5:12 PM (9 min)

### Sun Nov 8, 2:19 PM to Fri Dec 4, 3:43 PM (26 days 1 h)

Down: Ranch server, Juniper Butte Cerbo GX and Pond Pi (worked out afterwards from other records)

Likely: The ranch server was off: it was shut down. Nothing was checked while it was off.

- Pond Pi: 2:19 PM to 7:03 PM (5 days 4 h)
- Ranch server: 7:02 PM to 5:51 PM (22 h 49 min)
- Pond Pi: 5:51 PM to 3:43 PM (19 days 21 h)
- Juniper Butte Cerbo GX: 9:07 PM to 7:31 AM (3 days 10 h)
- Juniper Butte Cerbo GX: 7:33 AM to 7:57 AM (24 min)
- Juniper Butte Cerbo GX: 8:00 AM to 8:21 AM (21 min)
- Juniper Butte Cerbo GX: 8:22 AM to 8:26 AM (4 min)
- Juniper Butte Cerbo GX: 3:10 PM to 11:50 AM (8 days 20 h)
- Juniper Butte Cerbo GX: 11:51 AM to 11:56 AM (5 min)

### Sun Nov 8, 11:40 AM to 12:03 PM (23 min)

Down: Ranch server, Weather station, Juniper Butte Cerbo GX and Pond Pi (worked out afterwards from other records)

Likely: Everything at Juniper Butte and past it (Pond Conex) stopped answering. So it was somewhere between the Double Wide and Juniper Butte: the DW to ST radio link, ST's PoE injector (it latched off once, on Nov 5, 2026) or ST's battery, or the Jasper B radio link (ST to Juniper Butte) or Juniper Butte's power. The weather station stopped uploading to the server (the console, its Wi-Fi or its power).

- Ranch server: 11:40 AM to 11:47 AM (7 min)
- Juniper Butte Cerbo GX: 11:47 AM to 11:49 AM (2 min)
- Ranch server: 11:48 AM to 11:52 AM (3 min)
- Juniper Butte Cerbo GX: 11:52 AM to 11:56 AM (4 min)
- Pond Pi: 11:52 AM to 11:55 AM (3 min)
- Weather station: 11:52 AM to 12:03 PM (12 min)

### Fri Nov 6, 9:00 AM to 6:13 PM (9 h 13 min)

Down: Ranch server, Weather station, Juniper Butte Cerbo GX and Pond Pi (worked out afterwards from other records)

Likely: The ranch server was off: it lost power or froze (its log just stops, with no shutdown). Nothing was checked while it was off.

- Ranch server: 9:00 AM to 12:29 PM (3 h 29 min)
- Juniper Butte Cerbo GX: 12:29 PM to 6:13 PM (5 h 44 min)
- Pond Pi: 12:29 PM to 6:13 PM (5 h 44 min)
- Weather station: 12:29 PM to 6:12 PM (5 h 43 min)
- Ranch server: 6:12 PM to 6:12 PM (14 s)

## Uptime

| | 24 h | 7 days | 30 days |
|---|---|---|---|
| Ranch server | 100.00% | 100.00% | 99.96% |
| Internet | 100.00% | 99.99% | 99.99% |
| Archer router | 100.00% | 100.00% | 100.00% |
| Weather station | 100.00% | 100.00% | 99.94% |
| DW to ST radio, Double Wide end | 100.00% | 100.00% | 100.00% |
| DW to ST radio, ST end | 23.06% | 80.90% | 82.47% |
| Jasper B radio, ST end | 23.12% | 80.89% | 82.46% |
| ST Cerbo GX | 22.85% | 80.93% | 88.54% |
| Jasper B radio, Juniper Butte end | 22.57% | 80.60% | 81.08% |
| Juniper Butte Cerbo GX | 23.12% | 80.83% | 53.73% |
| PTZ camera | – | – | – |
| Pond Pi | 0.00% | 0.00% | 0.33% |

## Events, newest first

- Tue Dec 15, 11:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 15, 10:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 15, 9:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 15, 8:52 AM: 192.168.0.101 answers, but it's another device (ac:a7:f1:bf:30:0e), not the Jasper B radio, Juniper Butte end: something else took its address
- Tue Dec 15, 8:52 AM: 192.168.0.101 answers, but it's another device (ac:a7:f1:bf:30:0e), not the ST Cerbo GX: something else took its address
- Tue Dec 15, 8:35 AM: Jasper B radio, Juniper Butte end moved from 192.168.0.210 to 192.168.0.101 (found by its MAC)
- Tue Dec 15, 8:35 AM: 192.168.0.101 answers, but it's another device (58:04:4f:f8:9f:82), not the ST Cerbo GX: something else took its address
- Tue Dec 15, 8:33 AM: Tailscale on the server: Running (was Running, offline)
- Tue Dec 15, 8:31 AM: Tailscale on the server: Running, offline (was Running)
- Tue Dec 15, 8:19 AM: 192.168.0.101 answers, but it's another device (ac:a7:f1:bf:30:0e), not the ST Cerbo GX: something else took its address
- Tue Dec 15, 7:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 15, 6:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 15, 5:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 15, 4:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 15, 3:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 15, 2:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 15, 1:30 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 15, 12:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 11:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 10:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 9:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 7:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 6:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 5:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 4:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 3:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 2:47 PM: Tailscale on the server: Running (was Running, offline)
- Mon Dec 14, 2:45 PM: Tailscale on the server: Running, offline (was Running)
- Mon Dec 14, 2:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 1:45 PM: Tailscale on the server: Running (was Running, offline)
- Mon Dec 14, 1:43 PM: Tailscale on the server: Running, offline (was Running)
- Mon Dec 14, 1:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 12:48 PM: Tailscale on the server: Running (was Running, offline)
- Mon Dec 14, 12:46 PM: Tailscale on the server: Running, offline (was Running)
- Mon Dec 14, 12:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 11:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 10:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 9:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 8:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 7:48 AM: Jasper B radio, Juniper Butte end moved from 192.168.0.102 to 192.168.0.210 (found by its MAC)
- Mon Dec 14, 7:48 AM: DW to ST radio, ST end moved from 192.168.0.128 to 192.168.0.175 (found by its MAC)
- Mon Dec 14, 7:42 AM: 192.168.0.102 answers, but it's another device (ac:a7:f1:bf:35:c6), not the Jasper B radio, Juniper Butte end: something else took its address
- Mon Dec 14, 7:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 6:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 6:12 AM: Tailscale on the server: Running (was Running, offline)
- Mon Dec 14, 6:10 AM: Tailscale on the server: Running, offline (was Running)
- Mon Dec 14, 5:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 4:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 2:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 1:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 14, 12:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 11:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 10:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 9:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 8:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 7:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 6:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 5:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 4:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 3:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 2:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 1:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 12:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 11:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 10:30 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 9:30 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 7:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 6:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 5:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 4:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 3:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 2:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 1:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sun Dec 13, 12:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 11:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 10:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 9:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 8:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 7:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 6:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 5:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 4:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 3:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 2:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 1:31 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 12:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 11:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 10:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 9:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 8:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 7:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 6:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 5:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 4:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 3:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 2:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 1:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Sat Dec 12, 12:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 11:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 10:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 9:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 8:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 7:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 6:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 5:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 4:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 3:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 2:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 1:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 12:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 11:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 10:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 9:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 8:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 7:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 6:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 5:30 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 4:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 3:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 2:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 1:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Fri Dec 11, 12:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 11:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 10:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 9:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 8:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 7:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 6:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 5:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 4:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 3:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 2:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 1:58 PM: Tailscale on the server: Running (was Running, offline)
- Thu Dec 10, 1:56 PM: Tailscale on the server: Running, offline (was Running)
- Thu Dec 10, 1:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 12:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 11:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 10:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 9:30 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 8:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 7:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 6:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 5:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 4:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 3:30 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 1:30 AM: Trail cam sync's run failed (exit-code, exit 1)
- Thu Dec 10, 12:31 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 11:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 10:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 9:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 8:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 7:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 6:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 5:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 4:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 3:31 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 2:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 1:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 1:20 PM: Tailscale on the server: Running (was Running, offline)
- Wed Dec 9, 1:19 PM: Tailscale on the server: Running, offline (was Running)
- Wed Dec 9, 12:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 11:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 10:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 9:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 8:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 7:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 6:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 5:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 4:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 3:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 2:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 1:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Wed Dec 9, 12:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 11:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 10:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 9:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 8:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 7:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 6:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 5:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 4:39 PM: Tailscale on the server: Running (was Running, offline)
- Tue Dec 8, 4:37 PM: Tailscale on the server: Running, offline (was Running)
- Tue Dec 8, 4:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 3:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 2:52 PM: Tailscale on the server: Running (was Running, offline)
- Tue Dec 8, 2:50 PM: Tailscale on the server: Running, offline (was Running)
- Tue Dec 8, 2:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 1:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 12:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 11:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 10:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 9:34 AM: Jasper B radio, Juniper Butte end moved from 192.168.0.210 to 192.168.0.102 (found by its MAC)
- Tue Dec 8, 9:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 8:56 AM: Tailscale on the server: Running (was Running, offline)
- Tue Dec 8, 8:54 AM: Tailscale on the server: Running, offline (was Running)
- Tue Dec 8, 8:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 8:19 AM: Jasper B radio, Juniper Butte end moved from 192.168.0.208 to 192.168.0.210 (found by its MAC)
- Tue Dec 8, 7:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 6:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 5:30 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 4:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 3:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 2:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 1:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Tue Dec 8, 12:21 AM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 7, 11:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 7, 10:21 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 7, 9:30 PM: Trail cam sync's run failed (exit-code, exit 1)
- Mon Dec 7, 8:20 PM: The server's ranch address is 192.168.0.121
- Mon Dec 7, 8:20 PM: Jasper B radio, Juniper Butte end moved from 192.168.0.142 to 192.168.0.208 (found by its MAC)
- Mon Dec 7, 8:20 PM: DW to ST radio, ST end moved from 192.168.0.172 to 192.168.0.128 (found by its MAC)
- Mon Dec 7, 8:20 PM: DW to ST radio, Double Wide end moved from 192.168.0.111 to 192.168.0.112 (found by its MAC)
- Mon Dec 7, 8:20 PM: 192.168.0.111 answers, but it's another device (74:ca:60:de:01:18), not the DW to ST radio, Double Wide end: something else took its address
- Mon Dec 7, 8:20 PM: History before the outage watch filled in from jasper-pond's reports, the solar dashboard's readings, the station's uploads, the server's boot log
- Mon Dec 7, 8:20 PM: The outage watch started
- Fri Dec 4, 5:03 PM: Server started at Fri Dec 4, 5:03 PM after being off 17 min: the power went out and it lost power before it could shut down
- Fri Dec 4, 4:46 PM: jasper-pond: Couldn't reach the server for 24 min while it stayed on (the radio link or the server was down)
- Fri Dec 4, 4:21 PM: Power back after 2 min
- Fri Dec 4, 4:19 PM: Power out: the server went on the UPS battery
- Fri Dec 4, 3:43 PM: jasper-pond: Inverter stopped answering: no reply on the RS-485 wires
- Fri Dec 4, 2:43 PM: jasper-pond: Started up after being off about 26 days (power cut or unplugged)
- Tue Nov 17, 4:47 PM: Power back after 2 s
- Tue Nov 17, 4:47 PM: Power out: the server went on the UPS battery
- Sat Nov 14, 5:51 PM: Server started at Sat Nov 14, 5:51 PM after being off 22 h 49 min: it was shut down
- Sun Nov 8, 2:17 PM: jasper-pond: Couldn't reach the server for 26 days while it stayed on (the radio link or the server was down)
- Sun Nov 8, 11:52 AM: Server started at Sun Nov 8, 11:52 AM after being off 3 min: it lost power or froze (its log just stops, with no shutdown)
- Sun Nov 8, 11:47 AM: Server started at Sun Nov 8, 11:47 AM after being off 7 min: it was shut down
- Sun Nov 8, 11:41 AM: jasper-pond: Couldn't reach the server for 13 min while it stayed on (the radio link or the server was down)
- Fri Nov 6, 6:12 PM: Server started at Fri Nov 6, 6:12 PM after being off 14 s: it was shut down
- Fri Nov 6, 12:29 PM: Server started at Fri Nov 6, 12:29 PM after being off 3 h 29 min: it lost power or froze (its log just stops, with no shutdown)
- Fri Nov 6, 9:01 AM: jasper-pond: Couldn't reach the server for 9 h while it stayed on (the radio link or the server was down)
