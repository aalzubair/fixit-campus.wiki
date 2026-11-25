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