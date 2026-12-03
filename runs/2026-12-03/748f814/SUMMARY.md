# Proof-of-Change go/no-go: 2026-12-03 on 748f814

4 report(s) in this folder: 0 need attention, 2 could not be verified, 2 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **COULD NOT VERIFY**: mahmoud/boltons#864: Avoid copying the middle of a string to compute its numeronym. Not fully verified: changed code never ran: 0 of 1 changed executable line(s) ran (0%) (tests: 33 test(s) ran on main, 33 on the PR; 0 new test(s) pass, 33 unchanged; probe: 8 other observation(s) identical on both sides)
- **COULD NOT VERIFY**: pallets/click#3924: Parser rewrite 2. Not fully verified: a replaced test was not run on the PR (2 test(s) removed from a test file the PR edits, with new passing tests added (replaced, not a finding); 3 test(s) fail on main and pass on the PR; 23 new test(s) skipped on the PR (they did not exist before; listed, not a finding); 1 test(s) re-parametrized (9 -> 1 ids); 492 test(s) ran on main, 1518 on the PR; 1037 new test(s) pass, 478 unchanged); probe model-p1 is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count; probe model-p2 is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count; probe model-p3 has no measured line coverage (no coverage data); it does not count as covering the change

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| COULD NOT VERIFY | mahmoud/boltons#864: Avoid copying the middle of a string to compute its numeronym | Not fully verified: changed code never ran: 0 of 1 changed executable line(s) ran (0%) (tests: 33 test(s) ran on main, 33 on the PR; 0 new test(s) pass, 33 unchanged; probe: 8 other observation(s) identical on both sides) | [PDF](boltons-864/REPORT.pdf) |
| COULD NOT VERIFY | pallets/click#3924: Parser rewrite 2 | Not fully verified: a replaced test was not run on the PR (2 test(s) removed from a test file the PR edits, with new passing tests added (replaced, not a finding); 3 test(s) fail on main and pass on the PR; 23 new test(s) skipped on the PR (they did not exist before; listed, not a finding); 1 test(s) re-parametrized (9 -> 1 ids); 492 test(s) ran on main, 1518 on the PR; 1037 new test(s) pass, 478 unchanged); probe model-p1 is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count; probe model-p2 is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count; probe model-p3 has no measured line coverage (no coverage data); it does not count as covering the change | [PDF](click-3924/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#865: Use membership tests for complemented IndexedSet operands | 1 test(s) fail on main and pass on the PR; 29 test(s) ran on main, 29 on the PR; 0 new test(s) pass, 28 unchanged; probe: claim(s) C3 proven | [PDF](boltons-865/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#866: Track only endpoints when formatting consecutive integer ranges | 33 test(s) ran on main, 33 on the PR; 0 new test(s) pass, 33 unchanged; probe: claim(s) C1, C2, C3 proven | [PDF](boltons-866/REPORT.pdf) |
