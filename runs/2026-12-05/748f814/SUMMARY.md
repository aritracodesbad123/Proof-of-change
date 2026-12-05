# Proof-of-Change go/no-go: 2026-12-05 on 748f814

10 report(s) in this folder: 1 need attention, 6 could not be verified, 3 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: pytest-dev/pytest#15479: Deprecate calling pytest.skip() during teardown. Needs attention: flagged claim(s) C1, C3; no tests ran (tests produced no results on both sides (collection failed; see pytest logs))
- **COULD NOT VERIFY**: python-attrs/attrs#1667: perf: optimize asdict, astuple, and fields fast paths. Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 341 test(s) ran on main, 342 on the PR; 1 new test(s) pass, 341 unchanged; probe model-p2 is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count
- **COULD NOT VERIFY**: pyinvoke/invoke#1107: Use registered task names in JSON listings. Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 1 test(s) fail on main and pass on the PR; 251 test(s) ran on main, 251 on the PR; 0 new test(s) pass, 250 unchanged
- **COULD NOT VERIFY**: PyCQA/isort#2833: Check all source roots for namespace imports. Unverified behaviour claim: "The original two-library layout passed through the CLI with globs and both root orders."; needs a probe (1 test(s) fail on main and pass on the PR; 151 test(s) ran on main, 151 on the PR; 0 new test(s) pass, 150 unchanged; probe model-p1-rewrite is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count; probe model-p2-rewrite is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count)
- **COULD NOT VERIFY**: o/lib#7: t. Harness error: RuntimeError: crashed partway
- **COULD NOT VERIFY**: scikit-learn/scikit-learn#29677: API Revamp estimator tags. No reason recorded
- **COULD NOT VERIFY**: pytest-dev/pytest#15282: Fix: show whitespace escape codes in string diffs (issue #10704). Tests produced no results on both sides (collection failed; see pytest logs)

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | pytest-dev/pytest#15479: Deprecate calling pytest.skip() during teardown | Needs attention: flagged claim(s) C1, C3; no tests ran (tests produced no results on both sides (collection failed; see pytest logs)) | [PDF](pytest-15479/REPORT.pdf) |
| COULD NOT VERIFY | python-attrs/attrs#1667: perf: optimize asdict, astuple, and fields fast paths | Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 341 test(s) ran on main, 342 on the PR; 1 new test(s) pass, 341 unchanged; probe model-p2 is uninformative (uninformative: every observation is probe-broken (the same exception or skip value on both sides)); its matching results do not count | [PDF](attrs-1667/REPORT.pdf) |
| COULD NOT VERIFY | pyinvoke/invoke#1107: Use registered task names in JSON listings | Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 1 test(s) fail on main and pass on the PR; 251 test(s) ran on main, 251 on the PR; 0 new test(s) pass, 250 unchanged | [PDF](invoke-1107/REPORT.pdf) |
| COULD NOT VERIFY | PyCQA/isort#2833: Check all source roots for namespace imports | Unverified behaviour claim: "The original two-library layout passed through the CLI with globs and both root orders."; needs a probe (1 test(s) fail on main and pass on the PR; 151 test(s) ran on main, 151 on the PR; 0 new test(s) pass, 150 unchanged; probe model-p1-rewrite is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count; probe model-p2-rewrite is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count) | [PDF](isort-2833/REPORT.pdf) |
| COULD NOT VERIFY | o/lib#7: t | Harness error: RuntimeError: crashed partway | [PDF](lib-7/REPORT.pdf) |
| COULD NOT VERIFY | scikit-learn/scikit-learn#29677: API Revamp estimator tags | No reason recorded | [PDF](pr1/REPORT.pdf) |
| COULD NOT VERIFY | pytest-dev/pytest#15282: Fix: show whitespace escape codes in string diffs (issue #10704) | Tests produced no results on both sides (collection failed; see pytest logs) | [PDF](pytest-15282/REPORT.pdf) |
| VERIFIED | encode/httpx#3890: Fix _parse_header_links() when parameter value contains '=' | 1 test(s) fail on main and pass on the PR; 591 test(s) ran on main, 591 on the PR; 0 new test(s) pass, 590 unchanged; probe: claim(s) C2, C3 proven | [PDF](httpx-3890/REPORT.pdf) |
| VERIFIED | pytoolz/toolz#669: Expose takewhile in the curried namespace | 60 test(s) ran on main, 61 on the PR; 1 new test(s) pass, 61 unchanged (1 of them skipped on both sides); probe: claim(s) C2, C3 proven; probe: 2 other observation(s) identical on both sides | [PDF](toolz-669/REPORT.pdf) |
| VERIFIED | urllib3/urllib3#5410: Respect respect_retry_after_header=False on redirects | 5 test(s) fail on main and pass on the PR; 443 test(s) ran on main, 444 on the PR; 1 new test(s) pass, 439 unchanged (1 of them skipped on both sides); probe: claim(s) C1, C2, C5, C6, C7, C8 proven | [PDF](urllib3-5410/REPORT.pdf) |
