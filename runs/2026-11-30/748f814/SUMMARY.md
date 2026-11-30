# Proof-of-Change go/no-go: 2026-11-30 on 748f814

2 report(s) in this folder: 0 need attention, 2 could not be verified, 0 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **COULD NOT VERIFY**: python-attrs/attrs#1643: fix(slots): preserve __dict__ state when pickling slotted classes. Could not verify: claim(s) C3 expect a difference but no observation matches (333 test(s) ran on main, 339 on the PR; 6 new test(s) pass, 334 unchanged (1 of them skipped on both sides); probe model-probe-c3 is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count)
- **COULD NOT VERIFY**: pyinvoke/invoke#1072: Handle long task names in --list output. Could not verify: probe line coverage after the setup rerun does not show a changed line ran

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| COULD NOT VERIFY | python-attrs/attrs#1643: fix(slots): preserve __dict__ state when pickling slotted classes | Could not verify: claim(s) C3 expect a difference but no observation matches (333 test(s) ran on main, 339 on the PR; 6 new test(s) pass, 334 unchanged (1 of them skipped on both sides); probe model-probe-c3 is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count) | [PDF](attrs-1643/REPORT.pdf) |
| COULD NOT VERIFY | pyinvoke/invoke#1072: Handle long task names in --list output | Could not verify: probe line coverage after the setup rerun does not show a changed line ran | [PDF](invoke-1072/REPORT.pdf) |
