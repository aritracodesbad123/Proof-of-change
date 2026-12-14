# Proof-of-Change go/no-go: 2026-12-14 on 748f814

5 report(s) in this folder: 1 need attention, 2 could not be verified, 2 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: PyCQA/isort#2866: Resolve src_paths from each config's folder with --resolve-all-configs. Probe: 1 observation(s) need attention: c5.returncode does not differ although the claim says it does (C5); probe model-p1 has no measured line coverage (no coverage data); it does not count as covering the change; probe model-p2 has no measured line coverage (no coverage data); it does not count as covering the change; tests: 101 test(s) ran on main, 102 on the PR; 1 new test(s) pass, 102 unchanged (1 of them skipped on both sides)
- **COULD NOT VERIFY**: pyinvoke/invoke#1114: Clarify how Invoke finds Bash on Unix. Could not verify: probe line coverage after the setup rerun does not show a changed line ran
- **COULD NOT VERIFY**: urllib3/urllib3#5426: Skip loading default certs when cert_reqs is CERT_NONE. Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 2 test(s) fail on main and pass on the PR; 383 test(s) ran on main, 384 on the PR; 1 new test(s) pass, 381 unchanged; probe model-p1-rewrite is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | PyCQA/isort#2866: Resolve src_paths from each config's folder with --resolve-all-configs | Probe: 1 observation(s) need attention: c5.returncode does not differ although the claim says it does (C5); probe model-p1 has no measured line coverage (no coverage data); it does not count as covering the change; probe model-p2 has no measured line coverage (no coverage data); it does not count as covering the change; tests: 101 test(s) ran on main, 102 on the PR; 1 new test(s) pass, 102 unchanged (1 of them skipped on both sides) | [PDF](isort-2866/REPORT.pdf) |
| COULD NOT VERIFY | pyinvoke/invoke#1114: Clarify how Invoke finds Bash on Unix | Could not verify: probe line coverage after the setup rerun does not show a changed line ran | [PDF](invoke-1114/REPORT.pdf) |
| COULD NOT VERIFY | urllib3/urllib3#5426: Skip loading default certs when cert_reqs is CERT_NONE | Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 2 test(s) fail on main and pass on the PR; 383 test(s) ran on main, 384 on the PR; 1 new test(s) pass, 381 unchanged; probe model-p1-rewrite is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count | [PDF](urllib3-5426/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#883: fix(strutils): strip the whole -es from sibilant plurals in singularize | 1 test(s) fail on main and pass on the PR; 47 test(s) ran on main, 47 on the PR; 0 new test(s) pass, 46 unchanged; probe: claim(s) C1 proven | [PDF](boltons-883/REPORT.pdf) |
| VERIFIED | PyCQA/isort#2865: Stop parenthesized import collection at closing parenthesis before semicolon | 8 test(s) fail on main and pass on the PR; 186 test(s) ran on main, 188 on the PR; 2 new test(s) pass, 178 unchanged; probe: claim(s) C1, C2 proven | [PDF](isort-2865/REPORT.pdf) |
