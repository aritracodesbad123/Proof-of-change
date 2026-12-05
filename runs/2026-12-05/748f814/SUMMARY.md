# Proof-of-Change go/no-go: 2026-12-05 on 748f814

3 report(s) in this folder: 0 need attention, 2 could not be verified, 1 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **COULD NOT VERIFY**: python-attrs/attrs#1667: perf: optimize asdict, astuple, and fields fast paths. Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 341 test(s) ran on main, 342 on the PR; 1 new test(s) pass, 341 unchanged; probe model-p2 is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count
- **COULD NOT VERIFY**: pyinvoke/invoke#1107: Use registered task names in JSON listings. Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 1 test(s) fail on main and pass on the PR; 251 test(s) ran on main, 251 on the PR; 0 new test(s) pass, 250 unchanged

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| COULD NOT VERIFY | python-attrs/attrs#1667: perf: optimize asdict, astuple, and fields fast paths | Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 341 test(s) ran on main, 342 on the PR; 1 new test(s) pass, 341 unchanged; probe model-p2 is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count | [PDF](attrs-1667/REPORT.pdf) |
| COULD NOT VERIFY | pyinvoke/invoke#1107: Use registered task names in JSON listings | Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 1 test(s) fail on main and pass on the PR; 251 test(s) ran on main, 251 on the PR; 0 new test(s) pass, 250 unchanged | [PDF](invoke-1107/REPORT.pdf) |
| VERIFIED | encode/httpx#3890: Fix _parse_header_links() when parameter value contains '=' | 1 test(s) fail on main and pass on the PR; 591 test(s) ran on main, 591 on the PR; 0 new test(s) pass, 590 unchanged; probe: claim(s) C2, C3 proven | [PDF](httpx-3890/REPORT.pdf) |
