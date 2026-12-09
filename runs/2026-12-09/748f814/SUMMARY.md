# Proof-of-Change go/no-go: 2026-12-09 on 748f814

3 report(s) in this folder: 0 need attention, 2 could not be verified, 1 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **COULD NOT VERIFY**: pyinvoke/invoke#1108: Load subcollection configuration for implicit default tasks. Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 1 test(s) fail on main and pass on the PR; 159 test(s) ran on main, 159 on the PR; 0 new test(s) pass, 160 unchanged (2 of them skipped on both sides)
- **COULD NOT VERIFY**: PyCQA/isort#2859: Keep blank-only chunks intact when floating imports to top. Could not verify: probe line coverage after the setup rerun does not show a changed line ran

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| COULD NOT VERIFY | pyinvoke/invoke#1108: Load subcollection configuration for implicit default tasks | Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 1 test(s) fail on main and pass on the PR; 159 test(s) ran on main, 159 on the PR; 0 new test(s) pass, 160 unchanged (2 of them skipped on both sides) | [PDF](invoke-1108/REPORT.pdf) |
| COULD NOT VERIFY | PyCQA/isort#2859: Keep blank-only chunks intact when floating imports to top | Could not verify: probe line coverage after the setup rerun does not show a changed line ran | [PDF](isort-2859/REPORT.pdf) |
| VERIFIED | encode/httpx#3906: Percent-encode '|' in URL paths | 4 test(s) fail on main and pass on the PR; 654 test(s) ran on main, 654 on the PR; 0 new test(s) pass, 650 unchanged; probe: 3 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c2.path_6 (C2); c2.path_7 (C2); c2.path_8 (C2); probe: claim(s) C2 proven | [PDF](httpx-3906/REPORT.pdf) |
