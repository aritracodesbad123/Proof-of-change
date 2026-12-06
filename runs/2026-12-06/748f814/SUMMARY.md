# Proof-of-Change go/no-go: 2026-12-06 on 748f814

2 report(s) in this folder: 1 need attention, 1 could not be verified, 0 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: PyCQA/isort#2847: Preserve trailing comments after non-ASCII literals. Probe: 2 observation(s) need attention: c2.output differs although the claim says it does not (C2); c2.preserved differs although the claim says it does not (C2); probe model-p1 has no measured line coverage (no coverage data); it does not count as covering the change; tests: 2 test(s) fail on main and pass on the PR; 187 test(s) ran on main, 187 on the PR; 0 new test(s) pass, 185 unchanged
- **COULD NOT VERIFY**: mahmoud/boltons#861: Raise ValueError for out-of-range parsed durations. Could not verify: difference(s) no linked claim covers (model-probe1 c1.0_exc_msgs, model-probe1 c1.2_exc_msgs, model-probe1 c1.3_exc_msgs), so the change is not confirmed (7 test(s) fail on main and pass on the PR; 24 test(s) ran on main, 28 on the PR; 4 new test(s) pass, 17 unchanged; probe: 3 difference(s) no linked claim covers, shown as advisory only: c1.0_exc_msgs, c1.2_exc_msgs, c1.3_exc_msgs; probe: 2 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.1_exc (C1); c1.1_result (C1); probe: claim(s) C1 proven)

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | PyCQA/isort#2847: Preserve trailing comments after non-ASCII literals | Probe: 2 observation(s) need attention: c2.output differs although the claim says it does not (C2); c2.preserved differs although the claim says it does not (C2); probe model-p1 has no measured line coverage (no coverage data); it does not count as covering the change; tests: 2 test(s) fail on main and pass on the PR; 187 test(s) ran on main, 187 on the PR; 0 new test(s) pass, 185 unchanged | [PDF](isort-2847/REPORT.pdf) |
| COULD NOT VERIFY | mahmoud/boltons#861: Raise ValueError for out-of-range parsed durations | Could not verify: difference(s) no linked claim covers (model-probe1 c1.0_exc_msgs, model-probe1 c1.2_exc_msgs, model-probe1 c1.3_exc_msgs), so the change is not confirmed (7 test(s) fail on main and pass on the PR; 24 test(s) ran on main, 28 on the PR; 4 new test(s) pass, 17 unchanged; probe: 3 difference(s) no linked claim covers, shown as advisory only: c1.0_exc_msgs, c1.2_exc_msgs, c1.3_exc_msgs; probe: 2 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.1_exc (C1); c1.1_result (C1); probe: claim(s) C1 proven) | [PDF](boltons-861/REPORT.pdf) |
