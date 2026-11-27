# Risks and Limitations

This page lists what the version of FixIt Campus submitted on 28 November 2026 does not do, or does only in part. A row can be marked **Fixed** in a later version instead of being deleted, so the history stays visible (the status reporting part of configuration management). The response for every row is **Accept** (Lecture 8 responses: avoid, reduce, transfer, accept): the exposure is low for a course project and we did not write a contingency plan.

Each member's limitations are in a separate section, with evidence on that member's own pages.

## 1. Features not complete

| # | Limitation | Affects | Evidence |
|---|---|---|---|
| L-01 | F5 Staff actions: wireframes are done, but the code is in pull request #13 and is not merged. Delete this row if it is merged. | FR-11 to FR-14, FR-20 | [[F5 F6 (Puja Sur)]] |
| L-02 | F6 Supervisor (Overdue escalation, monitoring, assigning) exists only as wireframes, so the supervisor screens are not implemented | FR-15 to FR-17 | [[F5 F6 (Puja Sur)]] |
| L-03 | F7 Reports and F8 Notifications are not implemented | FR-05, FR-18, FR-19 | No F7 F8 page and no code on `main` |
| L-04 | Safety Hazard notification (FR-08) is only a hook: the flag is saved and shown, but nobody is notified (it needs FR-05) | FR-08 | [[F3 F4 Code Review (Jannatun Naim)]], finding 20 |

## 2. F1 and F2: Abdullah Al Zubair

| # | Limitation | Affects | Evidence |
|---|---|---|---|
| L-05 | After 5 wrong passwords the account is locked for 15 minutes, so anyone can lock a real user on purpose (denial of service) | FR-02 | SDS, UC-02 |
| L-06 | A locked account cannot reset its password, so the owner has no way out until the lock ends | FR-02, FR-04 | SDS, UC-04, alternate flow 2c |
| L-07 | The "locked" message shows that the ID exists | FR-02, FR-04 | SDS, UC-04, alternate flow 2c |
| L-08 | Many wrong OTPs sent at the same moment can exceed 3 guesses | FR-01, FR-04 | [[F1 F2 Code Review (Abdullah Al Zubair)]], finding 5 |
| L-09 | The registration OTP counts as the first of 5 OTP requests | FR-01 | [[F1 F2 Code Review (Abdullah Al Zubair)]], finding 6 |
| L-10 | If email or SMS fails, the user sees a 500 page | FR-01, FR-04 | [[F1 F2 Code Review (Abdullah Al Zubair)]], finding 4 |
| L-11 | OTP messages are printed to the console, not sent as email or SMS (`ConsoleOtpSender`) | FR-01, FR-04 | `settings.py`, line 134 |
| L-12 | IUB records come from a JSON file, not from the real university system (`JsonRecordsClient`) | FR-01 | `settings.py`, line 135 |
| L-13 | The OTP page has no countdown, the reset page has no ID hint, error fields keep a normal border, and Verify stays enabled after too many wrong OTPs | FR-01, FR-02, FR-04 | [[F1 F2 (Abdullah Al Zubair)]] (design versus implementation), [[F1 F2 Nielsen (Abdullah Al Zubair)]] (F-4 to F-6) |
| L-14 | No favicon, no `<h1>` on the login page, and a redundant link (all Low, not fixed) | FR-02 | [[F1 F2 Nielsen (Abdullah Al Zubair)]] (F-1 to F-3) |
| L-30 | A correct OTP on the third attempt (after two wrong ones) has no test, and the password has no maximum length, so its upper boundary cannot be tested | FR-01, FR-04 | [[F1 F2 Unit Testing (Abdullah Al Zubair)]], section on equivalence classes |

## 3. F3 and F4: Jannatun Naim

| # | Limitation | Affects | Evidence |
|---|---|---|---|
| L-15 | Two complaints submitted at the same moment can get the same ID; the database rejects one and the user sees an error (no automatic retry) | FR-06 | [[F3 F4 Code Review (Jannatun Naim)]], finding 21 |
| L-16 | Photo checks look at extension, size and first bytes, so a damaged file with a valid header can pass | FR-06 | [[F3 F4 Code Review (Jannatun Naim)]], finding 22 |
| L-17 | Locations and categories are example values, not the official university lists (SRS Assumption 4) | FR-06 | [[F3 F4 Code Review (Jannatun Naim)]], finding 23 |
| L-18 | Only the complaint owner can view its photos; staff and supervisors cannot yet | FR-06, FR-11 | [[F3 F4 Code Review (Jannatun Naim)]], finding 24 |
| L-19 | The dependent location lists and the "Already reported?" panel use JavaScript, which the automated tests do not run; they were checked by hand | FR-06, FR-07 | [[F3 F4 Code Review (Jannatun Naim)]], limits of the tools |
| L-20 | Six wireframe screens (confirmation, Resolved, Reopen, empty state, In Progress, Expired) were not compared with the implementation; lists have no paging | FR-06, FR-09, FR-10 | [[F3 F4 (Jannatun Naim)]], section 3 |
| L-21 | Low contrast on grey helper text, an empty table header, no `<h1>`, and a cramped table and three-row navbar on a phone | FR-09, FR-21 | [[F3 F4 Nielsen (Jannatun Naim)]] (F-1 to F-3, F-6, F-7) |

## 4. F5 and F6: Puja Sur

| # | Limitation | Affects | Evidence |
|---|---|---|---|
| L-22 | The screens were reviewed as wireframes only; Lighthouse and WAVE were not run because the pages are not coded | FR-11 to FR-17, FR-20 | [[F5 F6 Nielsen (Puja Sur)]] |
| L-23 | No undo after Resolve, no confirmation before Resolve, no bulk assign, no help page (all Low, not fixed) | FR-13, FR-17 | [[F5 F6 Nielsen (Puja Sur)]] (N-1 to N-4) |
| L-24 | The Safety Hazard badge colour is not decided (Components versus My Complaints) | FR-08 | [[F5 F6 Nielsen (Puja Sur)]] |

## 5. Whole project

| # | Limitation | Affects | Evidence |
|---|---|---|---|
| L-25 | The app runs only on the development server (`DEBUG = True`, empty `ALLOWED_HOSTS`) and is not deployed | All | `settings.py`, lines 28 and 30 |
| L-26 | HTTPS with TLS 1.2 is not verified, because the development server uses HTTP | NFR-06 | No test |
| L-27 | No load test, so 200 users in 2 seconds is not verified; SQLite is a single-file database | NFR-01 | No test |
| L-28 | No automated browser, system or acceptance tests; the tests use Django's test client and a temporary database | All | [[Unit Testing]], section 6 |
| L-29 | Code documentation covers only merged code, shows no private (`_`) functions, and `interrogate` checks that a docstring exists, not that it is good | All | [[Source Code Documentation]], section 6 |