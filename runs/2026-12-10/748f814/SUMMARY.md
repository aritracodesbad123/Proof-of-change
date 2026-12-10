# Proof-of-Change go/no-go: 2026-12-10 on 748f814

2 report(s) in this folder: 1 need attention, 1 could not be verified, 0 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: mahmoud/boltons#871: Make Bits.val and Bits.len read-only. Probe: 1 observation(s) need attention: c3.set_membership_after_attempt differs although the claim says it does not (C3); probe: 1 unchanged sub-check(s) of an input where the claim's change was seen, shown as advisory only: c2.set_membership_after_len (C2); probe: claim(s) C1, C2 proven; tests: 1 test(s) fail on main and pass on the PR; 17 test(s) ran on main, 21 on the PR; 4 new test(s) pass, 16 unchanged
- **COULD NOT VERIFY**: PyCQA/isort#2850: Order length-sorted imports numerically with sort_order=native. Could not verify: claim(s) C1, C3 expect a difference but no observation matches (2 test(s) fail on main and pass on the PR; 408 test(s) ran on main, 410 on the PR; 2 new test(s) pass, 405 unchanged (1 of them skipped on both sides); 2 test failure(s) pre-existing and identical on both sides; probe model-probe-module-key is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count; probe model-probe-section-key is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count)

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | mahmoud/boltons#871: Make Bits.val and Bits.len read-only | Probe: 1 observation(s) need attention: c3.set_membership_after_attempt differs although the claim says it does not (C3); probe: 1 unchanged sub-check(s) of an input where the claim's change was seen, shown as advisory only: c2.set_membership_after_len (C2); probe: claim(s) C1, C2 proven; tests: 1 test(s) fail on main and pass on the PR; 17 test(s) ran on main, 21 on the PR; 4 new test(s) pass, 16 unchanged | [PDF](boltons-871/REPORT.pdf) |
| COULD NOT VERIFY | PyCQA/isort#2850: Order length-sorted imports numerically with sort_order=native | Could not verify: claim(s) C1, C3 expect a difference but no observation matches (2 test(s) fail on main and pass on the PR; 408 test(s) ran on main, 410 on the PR; 2 new test(s) pass, 405 unchanged (1 of them skipped on both sides); 2 test failure(s) pre-existing and identical on both sides; probe model-probe-module-key is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count; probe model-probe-section-key is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count) | [PDF](isort-2850/REPORT.pdf) |
