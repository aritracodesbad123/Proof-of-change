# Proof-of-Change go/no-go: 2026-12-09 on 748f814

9 report(s) in this folder: 1 need attention, 4 could not be verified, 4 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: prettytable/prettytable#577: Honor per-call column widths when rendering tables. Probe: 2 observation(s) need attention: c1.get_string_arg differs although the claim says it does not (C1); c3.get_string_arg differs although the claim says it does not (C3); probe: claim(s) C1, C3 proven; tests: 4 test(s) fail on main and pass on the PR; 288 test(s) ran on main, 288 on the PR; 0 new test(s) pass, 284 unchanged
- **COULD NOT VERIFY**: pyinvoke/invoke#1108: Load subcollection configuration for implicit default tasks. Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 1 test(s) fail on main and pass on the PR; 159 test(s) ran on main, 159 on the PR; 0 new test(s) pass, 160 unchanged (2 of them skipped on both sides)
- **COULD NOT VERIFY**: PyCQA/isort#2859: Keep blank-only chunks intact when floating imports to top. Could not verify: probe line coverage after the setup rerun does not show a changed line ran
- **COULD NOT VERIFY**: python-jsonschema/jsonschema#1561: Support swappable regular expression engines. Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 473 test(s) ran on main, 480 on the PR; 7 new test(s) pass, 473 unchanged
- **COULD NOT VERIFY**: pytest-dev/pytest#15560: doctest: warn when a doctest module shadows a namespace directory (#9586). Tests produced no results on both sides (collection failed; see pytest logs)

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | prettytable/prettytable#577: Honor per-call column widths when rendering tables | Probe: 2 observation(s) need attention: c1.get_string_arg differs although the claim says it does not (C1); c3.get_string_arg differs although the claim says it does not (C3); probe: claim(s) C1, C3 proven; tests: 4 test(s) fail on main and pass on the PR; 288 test(s) ran on main, 288 on the PR; 0 new test(s) pass, 284 unchanged | [PDF](prettytable-577/REPORT.pdf) |
| COULD NOT VERIFY | pyinvoke/invoke#1108: Load subcollection configuration for implicit default tasks | Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 1 test(s) fail on main and pass on the PR; 159 test(s) ran on main, 159 on the PR; 0 new test(s) pass, 160 unchanged (2 of them skipped on both sides) | [PDF](invoke-1108/REPORT.pdf) |
| COULD NOT VERIFY | PyCQA/isort#2859: Keep blank-only chunks intact when floating imports to top | Could not verify: probe line coverage after the setup rerun does not show a changed line ran | [PDF](isort-2859/REPORT.pdf) |
| COULD NOT VERIFY | python-jsonschema/jsonschema#1561: Support swappable regular expression engines | Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 473 test(s) ran on main, 480 on the PR; 7 new test(s) pass, 473 unchanged | [PDF](jsonschema-1561/REPORT.pdf) |
| COULD NOT VERIFY | pytest-dev/pytest#15560: doctest: warn when a doctest module shadows a namespace directory (#9586) | Tests produced no results on both sides (collection failed; see pytest logs) | [PDF](pytest-15560/REPORT.pdf) |
| VERIFIED | encode/httpx#3906: Percent-encode '|' in URL paths | 4 test(s) fail on main and pass on the PR; 654 test(s) ran on main, 654 on the PR; 0 new test(s) pass, 650 unchanged; probe: 3 observation(s) shown as advisory only (the probe input may not reach the changed code; the tests already prove the change): c2.path_6 (C2); c2.path_7 (C2); c2.path_8 (C2); probe: claim(s) C2 proven | [PDF](httpx-3906/REPORT.pdf) |
| VERIFIED | Delgan/loguru#1575: Fix parse_time failing on AM/PM times in non-English locales | 1 new test(s) skipped on the PR (they did not exist before; listed, not a finding); 59 test(s) ran on main, 65 on the PR; 6 new test(s) pass, 59 unchanged; probe: 34 observation(s) shown as advisory only (claim not shown on these inputs; a related change was proven): c1.am12_C (C1); c1.am12_de_DE_UTF_8 (C1); c1.am12_fr_FR_UTF_8 (C1); c1.am12_ja_JP_UTF_8 (C1) (+30 more); probe: claim(s) C3 proven | [PDF](loguru-1575/REPORT.pdf) |
| VERIFIED | Delgan/loguru#1576: Fix falsy BaseException instances being ignored by logger.opt(exception=...) | 1 test(s) fail on main and pass on the PR; 203 test(s) ran on main, 206 on the PR; 3 new test(s) pass, 202 unchanged; probe: claim(s) C2 proven | [PDF](loguru-1576/REPORT.pdf) |
| VERIFIED | prettytable/prettytable#576: Fix rendering of multiline field names | 2 test(s) fail on main and pass on the PR; 274 test(s) ran on main, 274 on the PR; 0 new test(s) pass, 272 unchanged; probe: claim(s) C1 proven | [PDF](prettytable-576/REPORT.pdf) |
