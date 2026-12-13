# Proof-of-Change go/no-go: 2026-12-13 on 748f814

2 report(s) in this folder: 1 need attention, 1 could not be verified, 0 verified. Built from every record.json stored in this folder, so a later one-PR run cannot narrow it.

## Needs a decision first

- **NEEDS ATTENTION**: encode/httpx#3926: Keep the other credential when copy_with changes username or password. Probe: 4 observation(s) need attention: c1.password_after_copy_with_username differs although the claim says it does not (C1); c2.username_after_copy_with_password differs although the claim says it does not (C2); c3.username_after_copy_with_password_none differs although the claim says it does not (C3); c4.password_after_copy_with_username_percent_encoded differs although the claim says it does not (C4); tests: 4 test(s) fail on main and pass on the PR; 657 test(s) ran on main, 658 on the PR; 1 new test(s) pass, 653 unchanged
- **COULD NOT VERIFY**: mahmoud/boltons#878: Reject out-of-range ports in parse_url. Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 1 test(s) fail on main and pass on the PR; 173 test(s) ran on main, 173 on the PR; 0 new test(s) pass, 172 unchanged

## All reports

| Verdict | Subject | Why | Report |
|---|---|---|---|
| NEEDS ATTENTION | encode/httpx#3926: Keep the other credential when copy_with changes username or password | Probe: 4 observation(s) need attention: c1.password_after_copy_with_username differs although the claim says it does not (C1); c2.username_after_copy_with_password differs although the claim says it does not (C2); c3.username_after_copy_with_password_none differs although the claim says it does not (C3); c4.password_after_copy_with_username_percent_encoded differs although the claim says it does not (C4); tests: 4 test(s) fail on main and pass on the PR; 657 test(s) ran on main, 658 on the PR; 1 new test(s) pass, 653 unchanged | [PDF](httpx-3926/REPORT.pdf) |
| COULD NOT VERIFY | mahmoud/boltons#878: Reject out-of-range ports in parse_url | Not verified: no AI-written probe ran any changed line, so the change itself was not exercised by a probe; 1 test(s) fail on main and pass on the PR; 173 test(s) ran on main, 173 on the PR; 0 new test(s) pass, 172 unchanged | [PDF](boltons-878/REPORT.pdf) |
