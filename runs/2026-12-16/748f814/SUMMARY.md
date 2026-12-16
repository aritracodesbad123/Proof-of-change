# Proof-of-Change go/no-go: 2026-12-16 on 748f814

2 report(s) in this folder: 0 need attention, 1 could not be verified, 1 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **COULD NOT VERIFY**: mahmoud/boltons#897: statsutils: return exact mean for constant samples. 1 test(s) fail on main and pass on the PR; 11 test(s) ran on main, 11 on the PR; 0 new test(s) pass, 10 unchanged; probe: 18 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.mean_5p0 (C1); c1.mean_n2 (C1); c1.mean_zero (C1); c3._calc_mean_5p0 (C3) (+14 more); probe: claim(s) C1, C3, C4, C5 proven; a probe rewrite cannot raise the verdict: without the rewrite it is could_not_verify

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| COULD NOT VERIFY | mahmoud/boltons#897: statsutils: return exact mean for constant samples | 1 test(s) fail on main and pass on the PR; 11 test(s) ran on main, 11 on the PR; 0 new test(s) pass, 10 unchanged; probe: 18 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.mean_5p0 (C1); c1.mean_n2 (C1); c1.mean_zero (C1); c3._calc_mean_5p0 (C3) (+14 more); probe: claim(s) C1, C3, C4, C5 proven; a probe rewrite cannot raise the verdict: without the rewrite it is could_not_verify | [PDF](boltons-897/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#894: Guard OrderedMultiDict representations against recursive values | 6 test(s) fail on main and pass on the PR; 104 test(s) ran on main, 108 on the PR; 4 new test(s) pass, 98 unchanged; probe: claim(s) C1, C2 proven | [PDF](boltons-894/REPORT.pdf) |
