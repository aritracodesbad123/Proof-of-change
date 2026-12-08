# Proof-of-Change go/no-go: 2026-12-08 on 748f814

3 report(s) in this folder: 0 need attention, 1 could not be verified, 2 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **COULD NOT VERIFY**: python-attrs/attrs#1641: Preserve astuple filters for dictionary keys and values. Could not verify: claim(s) C1, C3 expect a difference but no observation matches (4 test(s) fail on main and pass on the PR; 57 test(s) ran on main, 57 on the PR; 0 new test(s) pass, 53 unchanged; probe model-probe-c1-c3 is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count)

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| COULD NOT VERIFY | python-attrs/attrs#1641: Preserve astuple filters for dictionary keys and values | Could not verify: claim(s) C1, C3 expect a difference but no observation matches (4 test(s) fail on main and pass on the PR; 57 test(s) ran on main, 57 on the PR; 0 new test(s) pass, 53 unchanged; probe model-probe-c1-c3 is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count) | [PDF](attrs-1641/REPORT.pdf) |
| VERIFIED | python-attrs/attrs#1639: Improve error message for mandatory attributes after defaults | 2 test(s) fail on main and pass on the PR; 447 test(s) ran on main, 447 on the PR; 0 new test(s) pass, 447 unchanged (2 of them skipped on both sides); probe: claim(s) C1, C2 proven | [PDF](attrs-1639/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#810: Preserve text spool position after invalid seek offsets | 2 test(s) fail on main and pass on the PR; 98 test(s) ran on main, 98 on the PR; 0 new test(s) pass, 96 unchanged; probe: 11 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.seek_result (C1); c1.tell_after (C1); c1.tell_initial (C1); c3.bool_true_tb (C3) (+7 more); probe: claim(s) C1, C3, C4 proven | [PDF](boltons-810/REPORT.pdf) |
