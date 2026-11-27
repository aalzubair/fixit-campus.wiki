# F1 F2 Unit Testing (Abdullah Al Zubair)

Tests of Feature 1 (Register + OTP), Feature 2 (Login, Logout, Reset password) and the member name change CR-03. Tools, test doubles, coverage and the layer-rule tests for the whole suite are on [[Unit Testing]].

## 1. Quality evidence: a bug we found and fixed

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

## 2. Tests that a browser cannot do

Some rules depend on exact time or on what is saved in the database. A person in a browser cannot wait 15 minutes and act at the exact second. Our tests use a fixed clock (`START_TIME`) and move it with `move_clock`, so the boundary is tested on purpose.

| Test | File | What it checks (SRS) |
|---|---|---|
| `test_lock_still_active_at_fourteen_fifty_nine` and `test_lock_is_over_at_fifteen_minutes` | `test_services_login.py` | The account stays locked at 14:59 and the correct password works at 15:00 (FR-02) |
| `test_otp_is_accepted_at_four_minutes_fifty_nine` and `test_otp_is_rejected_at_five_minutes_one_second` | `test_services_register.py` | An OTP works at 4:59 and is expired at 5:01 (FR-01) |
| `test_sixth_request_at_fourteen_fifty_nine_is_rejected` | `test_services_register.py` | The sixth OTP request within 15 minutes is rejected (FR-01) |
| `test_wrong_attempt_is_still_counted_after_error` | `test_services_register.py` | A wrong OTP is counted even though an error is raised |

## 3. Key test cases

| ID | Requirement | Technique | Input | Expected result | Test |
|---|---|---|---|---|---|
| TC-01 | FR-01 | Boundary value | Password of 7 characters, then 8 | 7 is rejected, 8 is accepted | `test_seven_character_password_is_rejected`, `test_eight_character_password_is_accepted` |
| TC-02 | FR-01 | State transition | Wrong OTP 1, 2, 3 times | The OTP stays valid after the 2nd, and is invalid after the 3rd | `test_second_wrong_otp_keeps_otp_valid`, `test_third_wrong_otp_invalidates_otp` |
| TC-03 | FR-01 | Boundary value | OTP used at 4:59 and at 5:01 | Accepted at 4:59, expired at 5:01 | see section 2 |
| TC-04 | FR-02 | Boundary value | 4 wrong passwords, then the 5th | No lock after the 4th, 15-minute lock after the 5th | `test_fourth_wrong_password_does_not_lock`, `test_fifth_wrong_password_locks_for_fifteen_minutes` |
| TC-05 | FR-02 | Boundary value | Correct password at 14:59 and at 15:00 | Rejected at 14:59, accepted at 15:00 | see section 2 |
| TC-06 | FR-02 | Equivalence | A locked account, correct password | Rejected as locked | `test_locked_account_rejects_correct_password` |
| TC-07 | FR-03 | Acceptance criterion 2 | A protected page after logout | The login page is shown | `test_protected_page_after_logout_asks_to_log_in` |

## 4. Equivalence classes and boundary values

Black box tests split the input into **equivalence classes** (inputs that behave the same, one test per class) and test the edges with **boundary value analysis (BVA)**. All tests below use the fixed clock, so a boundary can be tested on purpose.

### Password length (FR-01, FR-04)

| Class | Values | Expected result | Test |
|---|---|---|---|
| Invalid | 0 to 7 characters | "Password must be at least 8 characters." | `test_seven_character_password_is_rejected` |
| Valid | 8 or more characters | Accepted | `test_eight_character_password_is_accepted` |

BVA: 7 (min-1) and 8 (min) are tested. 9 (min+1) is not tested separately. There is **no upper boundary**: the SRS sets no maximum length, so max-1, max and max+1 cannot be tested. This is recorded on [[Risks and Limitations]].

### OTP: attempt number, correctness and age (FR-01, FR-04)

| Class | Situation | Expected result | Test |
|---|---|---|---|
| Valid | Correct OTP within 5 minutes | Accepted | `test_correct_otp_activates_account` |
| Invalid | Wrong OTP, attempt 1 | Rejected, the user may try again | `test_wrong_otp_is_rejected_and_user_may_retry` |
| Invalid | Wrong OTP, attempt 2 | Rejected, the OTP stays valid | `test_second_wrong_otp_keeps_otp_valid` |
| Invalid | Wrong OTP, attempt 3 | The OTP becomes invalid, a new OTP is needed | `test_third_wrong_otp_invalidates_otp`, `test_correct_otp_after_invalidation_is_rejected` |
| Valid | Correct OTP on attempt 3 (after two wrong ones) | Accepted | No test (known limitation, see [[Risks and Limitations]]) || Invalid | Correct OTP after 5 minutes | Rejected as expired | `test_otp_is_rejected_at_five_minutes_one_second` |
| Invalid | An older OTP after a new one was requested | Rejected | `test_old_code_is_rejected_after_new_otp` |

The third attempt is the tricky class: it can be valid (correct code) or invalid (wrong code), so attempts 1 and 2 form one class and attempt 3 forms two.

### Boundaries in time and counts

| Rule | Boundary | Tests |
|---|---|---|
| OTP lifetime, 5 minutes (FR-01, FR-04) | 4:59 accepted, 5:00 not expired, 5:01 rejected | `test_otp_is_accepted_at_four_minutes_fifty_nine`, `test_not_expired_at_exact_expiry_time` (`test_models.py`), `test_otp_is_rejected_at_five_minutes_one_second` |
| Wrong passwords, lock after 5 (FR-02) | 4th wrong: no lock, 5th wrong: locked | `test_fourth_wrong_password_does_not_lock`, `test_fifth_wrong_password_locks_for_fifteen_minutes` |
| Lock time, 15 minutes (FR-02) | 14:59 locked, exactly 15:00 not locked | `test_lock_still_active_at_fourteen_fifty_nine`, `test_not_locked_at_exact_lock_end` (`test_models.py`) |
| OTP requests, 5 in 15 minutes (FR-01, FR-04) | 5th accepted, 6th rejected; 6th at 14:59 rejected, at 15:00 accepted | `test_fifth_request_in_window_is_accepted`, `test_sixth_request_in_window_is_rejected`, `test_sixth_request_at_fourteen_fifty_nine_is_rejected`, `test_sixth_request_at_fifteen_minutes_is_accepted` |
| Idle session, 15 minutes (FR-03) | 14:59 stays logged in, 15:00 logged out | `test_idle_fourteen_fifty_nine_stays_logged_in`, `test_idle_exactly_fifteen_minutes_logs_out` |

Honest limit: we did not test all six BVA points for every input.

## 5. How the tests were prepared

The tests were written together with the code, with Claude Code, in stages. Each feature started with a plan that we approved. Stage 4 was the tests: one or more tests for every acceptance criterion in the SRS, plus boundaries, invalid input and exceptions. We reviewed each stage before the next one, then ran all checks and coverage. The prompts and responses are in `docs/ai-prompts` (for example `F1-prompt-05`). A teammate's review of PR #10 found two problems that the tests missed (a blank name was accepted, and an old last name stayed after login), and both were fixed.

We did not write a separate test plan before coding. The boundary and decision-table cases above were chosen by the AI from the SRS criteria and checked by us.