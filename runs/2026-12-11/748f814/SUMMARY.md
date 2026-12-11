# Proof-of-Change go/no-go: 2026-12-11 on 748f814

3 report(s) in this folder: 0 need attention, 0 could not be verified, 3 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

Nothing needs attention: every report is VERIFIED.

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| VERIFIED | python-attrs/attrs#1624: Match asdict/astuple Attribute filters by identity (#864) | 1 test(s) fail on main and pass on the PR; 238 test(s) ran on main, 238 on the PR; 0 new test(s) pass, 237 unchanged; probe: 2 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.exclude_cop (C1); c1.include_cop (C1); probe: claim(s) C1 proven | [PDF](attrs-1624/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#873: Read hour-only ISO 8601 offsets in isoparse | 1 test(s) fail on main and pass on the PR; 18 test(s) ran on main, 18 on the PR; 0 new test(s) pass, 17 unchanged; probe: claim(s) C3, C4, C5 proven; probe: 10 other observation(s) identical on both sides; probe: 1 probe(s) could not run on either side | [PDF](boltons-873/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#874: fix: `parse_timedelta` silently drops every unit after the first in compact strings like "1h30m" | 1 test(s) fail on main and pass on the PR; 18 test(s) ran on main, 18 on the PR; 0 new test(s) pass, 17 unchanged; probe: claim(s) C2 proven | [PDF](boltons-874/REPORT.pdf) |
