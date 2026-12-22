# Proof-of-Change go/no-go: 2026-12-22 on 748f814

4 report(s) in this folder: 1 need attention, 1 could not be verified, 2 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: python-attrs/attrs#1660: asdict: skip per-call fields() and keyword plumbing on the default path. Probe: 10 observation(s) need attention: c1.count_input0_default does not differ although the claim says it does (C1); c1.count_input1_default does not differ although the claim says it does (C1); c1.count_input2_default does not differ although the claim says it does (C1); c1.count_input3_default does not differ although the claim says it does (C1); probe: claim(s) C5 proven; tests: 53 test(s) ran on main, 55 on the PR; 2 new test(s) pass, 53 unchanged
- **COULD NOT VERIFY**: mahmoud/boltons#913: Document case-conversion boundary loss. Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; docstring-only change (AST equal after blanking docstrings); behaviour claims hold by construction

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | python-attrs/attrs#1660: asdict: skip per-call fields() and keyword plumbing on the default path | Probe: 10 observation(s) need attention: c1.count_input0_default does not differ although the claim says it does (C1); c1.count_input1_default does not differ although the claim says it does (C1); c1.count_input2_default does not differ although the claim says it does (C1); c1.count_input3_default does not differ although the claim says it does (C1); probe: claim(s) C5 proven; tests: 53 test(s) ran on main, 55 on the PR; 2 new test(s) pass, 53 unchanged | [PDF](attrs-1660/REPORT.pdf) |
| COULD NOT VERIFY | mahmoud/boltons#913: Document case-conversion boundary loss | Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; docstring-only change (AST equal after blanking docstrings); behaviour claims hold by construction | [PDF](boltons-913/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#914: urlutils: reject ports outside 0-65535 | 1 test(s) fail on main and pass on the PR; 173 test(s) ran on main, 173 on the PR; 0 new test(s) pass, 172 unchanged; probe: 3 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.port_0 (C1); c1.port_65535 (C1); c1.port_none (C1); probe: claim(s) C1, C3 proven | [PDF](boltons-914/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#915: Preserve frozen complement keys during in-place union | 1 test(s) fail on main and pass on the PR; 29 test(s) ran on main, 31 on the PR; 2 new test(s) pass, 28 unchanged; probe: 6 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c4.test1 (C4); c4.test2 (C4); c4.test3 (C4); c4.test4 (C4) (+2 more); probe: claim(s) C2 proven | [PDF](boltons-915/REPORT.pdf) |
