# Proof-of-Change go/no-go: 2026-12-12 on 748f814

3 report(s) in this folder: 0 need attention, 1 could not be verified, 2 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **COULD NOT VERIFY**: mahmoud/boltons#884: fix(urlutils): reject ports outside 0-65535. Unverified behaviour claim: "`0` and `65535` still parse, `None` (no port) is untouched, and an empty port is still accepted per RFC 3986 6.2.3."; needs a probe (1 test(s) fail on main and pass on the PR; 173 test(s) ran on main, 173 on the PR; 0 new test(s) pass, 172 unchanged)

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| COULD NOT VERIFY | mahmoud/boltons#884: fix(urlutils): reject ports outside 0-65535 | Unverified behaviour claim: "`0` and `65535` still parse, `None` (no port) is untouched, and an empty port is still accepted per RFC 3986 6.2.3."; needs a probe (1 test(s) fail on main and pass on the PR; 173 test(s) ran on main, 173 on the PR; 0 new test(s) pass, 172 unchanged) | [PDF](boltons-884/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#882: cacheutils: count successful on_miss as a soft miss | 2 test(s) fail on main and pass on the PR; 35 test(s) ran on main, 35 on the PR; 0 new test(s) pass, 33 unchanged; probe: 6 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.lri.fail.miss_count (C4); c1.lri.fail.soft_miss_count (C4); c1.lri.success.miss_count (C4); c1.lru.fail.miss_count (C4) (+2 more); probe: claim(s) C4 proven | [PDF](boltons-882/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#883: fix(strutils): strip the whole -es from sibilant plurals in singularize | 1 test(s) fail on main and pass on the PR; 47 test(s) ran on main, 47 on the PR; 0 new test(s) pass, 46 unchanged; probe: 21 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1. (C1); c1.Buses (C1); c1.Chances (C1); c1.Children (C1) (+17 more); probe: claim(s) C1 proven | [PDF](boltons-883/REPORT.pdf) |
