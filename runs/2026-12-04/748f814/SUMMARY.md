# Proof-of-Change go/no-go: 2026-12-04 on 748f814

4 report(s) in this folder: 2 need attention, 2 could not be verified, 0 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: python-attrs/attrs#1629: fix: support string annotations in attrs.converters.optional. Probe: 1 observation(s) need attention: c7.annotation differs although the claim says it does not (C7); probe: claim(s) C1, C7, C8 proven; tests: 1 test(s) fail on main and pass on the PR; 367 test(s) ran on main, 367 on the PR; 0 new test(s) pass, 368 unchanged (2 of them skipped on both sides)
- **NEEDS ATTENTION**: PyCQA/isort#2843: Keep prefixed and single-quoted module docstrings above floated imports. Probe: 2 observation(s) need attention: c2.condition_uses_opens_docstring differs although the claim says it does not (C2); c2.function_exists differs although the claim says it does not (C2); probe model-p1 has no measured line coverage (no coverage data); it does not count as covering the change; tests: 18 test(s) fail on main and pass on the PR; 194 test(s) ran on main, 200 on the PR; 6 new test(s) pass, 176 unchanged
- **COULD NOT VERIFY**: PyCQA/isort#2834: Fix append-only mode placing added __future__ imports after code. Could not verify: probe line coverage after the setup rerun does not show a changed line ran
- **COULD NOT VERIFY**: PyCQA/isort#2840: Carry quote state through semicolon continuations. Could not verify: claim(s) C1 expect a difference but no observation matches (7 test(s) fail on main and pass on the PR; 222 test(s) ran on main, 223 on the PR; 1 new test(s) pass, 215 unchanged; probe model-p1 is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count)

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | python-attrs/attrs#1629: fix: support string annotations in attrs.converters.optional | Probe: 1 observation(s) need attention: c7.annotation differs although the claim says it does not (C7); probe: claim(s) C1, C7, C8 proven; tests: 1 test(s) fail on main and pass on the PR; 367 test(s) ran on main, 367 on the PR; 0 new test(s) pass, 368 unchanged (2 of them skipped on both sides) | [PDF](attrs-1629/REPORT.pdf) |
| NEEDS ATTENTION | PyCQA/isort#2843: Keep prefixed and single-quoted module docstrings above floated imports | Probe: 2 observation(s) need attention: c2.condition_uses_opens_docstring differs although the claim says it does not (C2); c2.function_exists differs although the claim says it does not (C2); probe model-p1 has no measured line coverage (no coverage data); it does not count as covering the change; tests: 18 test(s) fail on main and pass on the PR; 194 test(s) ran on main, 200 on the PR; 6 new test(s) pass, 176 unchanged | [PDF](isort-2843/REPORT.pdf) |
| COULD NOT VERIFY | PyCQA/isort#2834: Fix append-only mode placing added __future__ imports after code | Could not verify: probe line coverage after the setup rerun does not show a changed line ran | [PDF](isort-2834/REPORT.pdf) |
| COULD NOT VERIFY | PyCQA/isort#2840: Carry quote state through semicolon continuations | Could not verify: claim(s) C1 expect a difference but no observation matches (7 test(s) fail on main and pass on the PR; 222 test(s) ran on main, 223 on the PR; 1 new test(s) pass, 215 unchanged; probe model-p1 is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count) | [PDF](isort-2840/REPORT.pdf) |
