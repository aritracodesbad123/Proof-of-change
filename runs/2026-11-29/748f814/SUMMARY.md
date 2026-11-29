# Proof-of-Change go/no-go: 2026-11-29 on 748f814

4 report(s) in this folder: 1 need attention, 0 could not be verified, 3 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: mahmoud/boltons#748: Preserve unevaluated DeferredValue across copying and pickling. Probe: 9 observation(s) need attention: c10deepcopy_func_called differs although the claim says it does not (C10); c10deepcopy_returned_42 differs although the claim says it does not (C10); c10pickle_func_called differs although the claim says it does not (C10); c10pickle_returned_42 differs although the claim says it does not (C10); probe: claim(s) C5, C6, C7 proven; tests: 3 test(s) fail on main and pass on the PR; 8 test(s) ran on main, 8 on the PR; 0 new test(s) pass, 5 unchanged

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | mahmoud/boltons#748: Preserve unevaluated DeferredValue across copying and pickling | Probe: 9 observation(s) need attention: c10deepcopy_func_called differs although the claim says it does not (C10); c10deepcopy_returned_42 differs although the claim says it does not (C10); c10pickle_func_called differs although the claim says it does not (C10); c10pickle_returned_42 differs although the claim says it does not (C10); probe: claim(s) C5, C6, C7 proven; tests: 3 test(s) fail on main and pass on the PR; 8 test(s) ran on main, 8 on the PR; 0 new test(s) pass, 5 unchanged | [PDF](boltons-748/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#854: Avoid quadratic setup for padded windows over exhausted input | 1 test(s) fail on main and pass on the PR; 59 test(s) ran on main, 59 on the PR; 0 new test(s) pass, 58 unchanged; probe: claim(s) C1, C2 proven; probe: 2 other observation(s) identical on both sides | [PDF](boltons-854/REPORT.pdf) |
| VERIFIED | mahmoud/boltons#856: Avoid intermediate overflow when formatting large integer byte counts | 24 test(s) fail on main and pass on the PR; 70 test(s) ran on main, 72 on the PR; 2 new test(s) pass, 46 unchanged; probe: claim(s) C3, C4 proven; probe: 5 probe(s) could not run on either side | [PDF](boltons-856/REPORT.pdf) |
| VERIFIED | PyCQA/isort#2819: Apply matching EditorConfig sections in file order | Cross-run settled differs claim(s) C2 as proven (4 new or changed test(s) fail on the base and pass on the PR: tests.unit.test_settings::test_editorconfig_later_matching_section_wins[**.py-*], tests.unit.test_settings::test_editorconfig_later_matching_section_wins[*.{py,pyi}-*.py], tests.unit.test_settings::test_editorconfig_repeated_section[-4] (+1 more)); 4 test(s) fail on main and pass on the PR; 67 test(s) ran on main, 68 on the PR; 1 new test(s) pass, 64 unchanged (1 of them skipped on both sides) | [PDF](isort-2819/REPORT.pdf) |
