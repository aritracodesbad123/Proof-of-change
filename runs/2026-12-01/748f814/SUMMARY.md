# Proof-of-Change go/no-go: 2026-12-01 on 748f814

3 report(s) in this folder: 1 need attention, 1 could not be verified, 1 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: encode/httpx#3854: Normalize dot segments in URL paths per RFC 3986, including percent-encoded forms. Probe: 2 observation(s) need attention: c6.path_as_is differs although the claim says it does not (C6); c7.path_value differs although the claim says it does not (C7); probe: 2 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.percent_encoded_mixed (C1); c14.pytest_exitcode (C14); probe: claim(s) C1, C10, C12, C13, C15, C17 proven; tests: 10 test(s) fail on main and pass on the PR; 663 test(s) ran on main, 666 on the PR; 3 new test(s) pass, 653 unchanged
- **COULD NOT VERIFY**: PyCQA/isort#2814: fix: group imports by configured known-package prefix in separate_packages. Could not verify: probe line coverage after the setup rerun does not show a changed line ran

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | encode/httpx#3854: Normalize dot segments in URL paths per RFC 3986, including percent-encoded forms | Probe: 2 observation(s) need attention: c6.path_as_is differs although the claim says it does not (C6); c7.path_value differs although the claim says it does not (C7); probe: 2 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.percent_encoded_mixed (C1); c14.pytest_exitcode (C14); probe: claim(s) C1, C10, C12, C13, C15, C17 proven; tests: 10 test(s) fail on main and pass on the PR; 663 test(s) ran on main, 666 on the PR; 3 new test(s) pass, 653 unchanged | [PDF](httpx-3854/REPORT.pdf) |
| COULD NOT VERIFY | PyCQA/isort#2814: fix: group imports by configured known-package prefix in separate_packages | Could not verify: probe line coverage after the setup rerun does not show a changed line ran | [PDF](isort-2814/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#858: Handle sized Stats inputs without truth testing | 8 test(s) fail on main and pass on the PR; 18 test(s) ran on main, 63 on the PR; 45 new test(s) pass, 10 unchanged; probe: 1 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c1.mean.value (C1); probe: claim(s) C1 proven | [PDF](boltons-858/REPORT.pdf) |
