# Proof-of-Change go/no-go: 2026-12-15 on 748f814

2 report(s) in this folder: 1 need attention, 1 could not be verified, 0 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: mahmoud/boltons#889: Keep record type names from shadowing namedutils helpers. Probe: 7 observation(s) need attention: c4.namedlist.ValueError.globals_contains_typename differs and no claim covers it; c4.namedlist.list.globals_contains_typename differs and no claim covers it; c4.namedlist.map.globals_contains_typename differs and no claim covers it; c4.namedlist.zip.globals_contains_typename differs and no claim covers it; probe: 1 difference(s) no linked claim covers, shown as advisory only: c4.namedtuple.zip.globals_contains_typename; probe: claim(s) C2, C4 proven; probe: 5 other observation(s) identical on both sides; tests: 2 test(s) fail on main and pass on the PR; 71 test(s) ran on main, 87 on the PR; 16 new test(s) pass, 69 unchanged
- **COULD NOT VERIFY**: python-attrs/attrs#1595: Generate __reduce__ for auto_exc classes so kw_only exceptions pickle. Could not verify: claim(s) C1, C3, C4, C5 (+1 more) expect a difference but no observation matches (687 test(s) ran on main, 717 on the PR; 30 new test(s) pass, 691 unchanged (4 of them skipped on both sides); probe model-probe1-rewrite is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count)

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | mahmoud/boltons#889: Keep record type names from shadowing namedutils helpers | Probe: 7 observation(s) need attention: c4.namedlist.ValueError.globals_contains_typename differs and no claim covers it; c4.namedlist.list.globals_contains_typename differs and no claim covers it; c4.namedlist.map.globals_contains_typename differs and no claim covers it; c4.namedlist.zip.globals_contains_typename differs and no claim covers it; probe: 1 difference(s) no linked claim covers, shown as advisory only: c4.namedtuple.zip.globals_contains_typename; probe: claim(s) C2, C4 proven; probe: 5 other observation(s) identical on both sides; tests: 2 test(s) fail on main and pass on the PR; 71 test(s) ran on main, 87 on the PR; 16 new test(s) pass, 69 unchanged | [PDF](boltons-889/REPORT.pdf) |
| COULD NOT VERIFY | python-attrs/attrs#1595: Generate __reduce__ for auto_exc classes so kw_only exceptions pickle | Could not verify: claim(s) C1, C3, C4, C5 (+1 more) expect a difference but no observation matches (687 test(s) ran on main, 717 on the PR; 30 new test(s) pass, 691 unchanged (4 of them skipped on both sides); probe model-probe1-rewrite is not_adequate (the probe crashed or printed no parsed output on every main-side run; not counted as ran or adequate); its matching results do not count) | [PDF](attrs-1595/REPORT.pdf) |
