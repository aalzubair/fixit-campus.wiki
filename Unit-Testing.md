# Unit Testing

## 1. Scope

This page describes the tests on `main` on 25 November 2026. On that date, `main` contained features F1 (register with OTP) and F2 (login, logout, and password reset), and the member name from the IUB records (change CR-03).

Sections 2 to 7 describe the whole test suite. Where a team member has described the tests of their own features, that section is at the end of the page.

Tools: Django `TestCase` (unittest style) and `coverage` for coverage.
Run from the `src/` folder: `python manage.py test`

## 2. Test inventory (243 tests)

| Level (Lecture 5) | Files | Tests |
|---|---|---|
| Unit / module: service functions called directly, with a fake OTP sender, a fake records client, and a fixed clock | `test_services_login`, `test_services_register`, `test_services_password_reset` | 111 |
| Unit | `test_forms`, `test_models`, `test_records`, `test_delivery` | 49 |
| Integration: a real HTTP request goes through URL, view, service and the test database | `test_views_auth`, `test_views_register`, `test_views_password_reset` | 76 |
| Architecture rules (see section 4) | `test_architecture` | 7 |

The service tests are not fully isolated: they use the test database and
call `register_user` during setup. We call them unit/module tests for that
reason.

## 3. Test doubles

| Double | Replaces |
|---|---|
| `FakeOtpSender` | sending the OTP by email or SMS (the test reads the last code) |
| `FailingOtpSender` | a delivery failure |
| `FakeRecordsClient` | the IUB records file |
| fixed clock (`START_TIME`) | the real time, so lock and OTP expiry are repeatable |
| MD5 password hasher (tests only) | the slow real hasher, to keep the suite fast |

## 4. Architecture tests

`test_architecture.py` reads the code with Python's `ast` module and fails
when a layer rule is broken: a module imports a layer it may not use, a view
touches the database directly, a constant can be changed or is never used.
It also tests the checker itself with deliberately wrong sample code.

## 5. Coverage (25 November 2026, `main`)

    coverage run --branch --source=campus --omit="*/migrations/*,*/tests/*" manage.py test
    coverage report -m

| Measure | Result |
|---|---|
| Tests | 243, all OK |
| Statements | 479, 0 missed |
| Branches | 76, 0 partly covered |
| Total coverage | 100% |

<img width="1076" height="344" alt="11-1-tests-and-coverage" src="https://github.com/user-attachments/assets/e210457a-26ea-4dd7-b702-247f4b3bde3e" />

## 6. Quality evidence: a bug we found and fixed

**Bug.** After Log out, pressing the browser Back button showed the
protected page again. The server was correct (a new request goes to the
login page), but the browser did not ask the server. It showed a saved copy.

**Fix, in two layers.**
1. `never_cache` is applied to every protected view. The response carries
   `Cache-Control: no-cache, no-store, must-revalidate, private`.
2. Some browsers still restore a page from their back-forward cache even
   with these headers. A small script (`bfcache-reload` in `base.html`)
   listens for `pageshow`. If the page came from that cache
   (`event.persisted`), it reloads the page, so the server checks the login
   again (SRS FR-03, acceptance criterion 2). The script is added only to
   logged-in pages.

**Tests that guard the fix** (`test_views_auth.py`):

| Test | What it checks |
|---|---|
| `test_protected_page_after_logout_asks_to_log_in` | after logout a protected page asks to log in |
| `test_home_page_is_never_cached` | the home page sends `no-store` |
| `test_allowed_and_denied_pages_are_never_cached` | allowed and denied (403) pages send `no-store` |
| `test_logged_in_page_has_reload_script` | logged-in pages contain the script |
| `test_403_page_has_reload_script` | the 403 page contains the script |
| `test_login_page_has_no_reload_script` | the login page has no script |
| `test_login_page_after_logout_has_no_reload_script` | the login page after logout has no script |
| `test_home_page_still_sends_no_cache_headers` | the script does not replace the headers |

**Evidence (screen recordings, 22 November 2026).**

- Before the fix: 

https://github.com/user-attachments/assets/29464b41-816e-47b7-997e-12bd33303976

- After the fix:

https://github.com/user-attachments/assets/3ab26773-e793-41c2-abe1-7d44271e2d50

The recordings were made on 22 November 2026, before change CR-03, so the navbar shows the ID number and not the name. The Back button fix did not change. After CR-03 we checked it by hand again, and the tests above still pass.

## 7. Limits

- 100% coverage means every line and branch ran. It does not prove there are
  no bugs.
- We have no automated browser tests. All tests use Django's test client,
  which does not run a real browser. The screens were checked by hand and
  with Lighthouse and WAVE (see Nielsen-Heuristics), and the Back button fix
  was checked by hand (see section 6).
- The tests use Django's temporary test database, not the real database.

## 8. Tests that a browser cannot do

Some rules depend on exact time or on what is saved in the database. A person in a browser cannot wait 15 minutes and act at the exact second. Our tests use a fixed clock (`START_TIME`) and move it with `move_clock`, so the boundary is tested on purpose.

| Test | File | What it checks (SRS) |
|---|---|---|
| `test_lock_still_active_at_fourteen_fifty_nine` and `test_lock_is_over_at_fifteen_minutes` | `test_services_login.py` | The account stays locked at 14:59 and the correct password works at 15:00 (FR-02) |
| `test_otp_is_accepted_at_four_minutes_fifty_nine` and `test_otp_is_rejected_at_five_minutes_one_second` | `test_services_register.py` | An OTP works at 4:59 and is expired at 5:01 (FR-01) |
| `test_sixth_request_at_fourteen_fifty_nine_is_rejected` | `test_services_register.py` | The sixth OTP request within 15 minutes is rejected (FR-01) |
| `test_wrong_attempt_is_still_counted_after_error` | `test_services_register.py` | A wrong OTP is counted even though an error is raised |

## 9. Key test cases

| ID | Requirement | Technique | Input | Expected result | Test |
|---|---|---|---|---|---|
| TC-01 | FR-01 | Boundary value | Password of 7 characters, then 8 | 7 is rejected, 8 is accepted | `test_seven_character_password_is_rejected`, `test_eight_character_password_is_accepted` |
| TC-02 | FR-01 | State transition | Wrong OTP 1, 2, 3 times | The OTP stays valid after the 2nd, and is invalid after the 3rd | `test_second_wrong_otp_keeps_otp_valid`, `test_third_wrong_otp_invalidates_otp` |
| TC-03 | FR-01 | Boundary value | OTP used at 4:59 and at 5:01 | Accepted at 4:59, expired at 5:01 | see section 8 |
| TC-04 | FR-02 | Boundary value | 4 wrong passwords, then the 5th | No lock after the 4th, 15-minute lock after the 5th | `test_fourth_wrong_password_does_not_lock`, `test_fifth_wrong_password_locks_for_fifteen_minutes` |
| TC-05 | FR-02 | Boundary value | Correct password at 14:59 and at 15:00 | Rejected at 14:59, accepted at 15:00 | see section 8 |
| TC-06 | FR-02 | Equivalence | A locked account, correct password | Rejected as locked | `test_locked_account_rejects_correct_password` |
| TC-07 | FR-03 | Acceptance criterion 2 | A protected page after logout | The login page is shown | `test_protected_page_after_logout_asks_to_log_in` |

## 10. How the tests were prepared

The tests were written together with the code, with Claude Code, in stages. Each feature started with a plan that we approved. Stage 4 was the tests: one or more tests for every acceptance criterion in the SRS, plus boundaries, invalid input and exceptions. We reviewed each stage before the next one, then ran all checks and coverage. The prompts and responses are in `docs/ai-prompts` (for example `F1-prompt-05`). A teammate's review of PR #10 found two problems that the tests missed (a blank name was accepted, and an old last name stayed after login), and both were fixed.

We did not write a separate test plan before coding. The boundary and decision-table cases above were chosen by the AI from the SRS criteria and checked by us.