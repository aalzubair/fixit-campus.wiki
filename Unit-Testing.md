# Unit Testing

## 1. Scope

This page describes the tests on `main` on 25 November 2026. On that date, `main` contained features F1 (register with OTP) and F2 (login, logout, and password reset), and the member name from the IUB records (change CR-03).

This page describes the whole test suite. Each team member describes the tests of their own features on their own page (table in section 7).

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

<img width="1076" alt="11-1-tests-and-coverage" src="https://github.com/user-attachments/assets/e210457a-26ea-4dd7-b702-247f4b3bde3e" />

## 6. Black box and white box testing

| | Black box testing | White box testing |
|---|---|---|
| Looks at | Inputs and outputs only, from the requirements | The code: which statements and branches run |
| Techniques | Equivalence partitioning, boundary value analysis, preconditions and postconditions | Control flow graph, cyclomatic complexity V(G), basis path, statement and branch coverage |

| Technique | Did we use it? | Evidence |
|---|---|---|
| Equivalence partitioning | Yes | [[F1 F2 Unit Testing (Abdullah Al Zubair)]], section on equivalence classes |
| Boundary value analysis | Yes, for the main limits (password length, OTP time and attempts, lock, request limit, idle session) | Same page |
| Preconditions and postconditions | Partly: each test sets a starting state and checks the result, but we did not write them in a table | Test cases TC-01 to TC-07 |
| Statement and branch coverage | Yes, 100% (see section 5) | Coverage report |
| Control flow graph, V(G), basis path | **No.** We did not draw graphs or count paths by hand. pylint warns about functions with too many branches, and it reported no such warning | pylint 10.00/10 |

The tests were written from the SRS confirmations (black box) and then checked with the coverage tool (white box).

## 7. Limits

- 100% coverage means every line and branch ran. It does not prove there are
  no bugs.
- We have no automated browser tests. All tests use Django's test client,
  which does not run a real browser. The screens were checked by hand and
  with Lighthouse and WAVE (see Nielsen-Heuristics), and the Back button fix
  was checked by hand (see the F1 F2 page).
- The tests use Django's temporary test database, not the real database.

## 8. Tests by team member

| Owner | Page | Features |
|---|---|---|
| Abdullah Al Zubair | [[F1 F2 Unit Testing (Abdullah Al Zubair)]] | F1 Register + OTP, F2 Login, Logout, Reset password |
| Jannatun Naim | [[F3 F4 Unit Testing (Jannatun Naim)]] | F3 Submit complaint, F4 Track, Reopen, Browse |
| Puja Sur | No page | F5 Staff actions (its tests are in the common suite); F6 Supervisor (not coded, no tests) |
| Asiful Islam | No page (F7 and F8 are not in version v1.0.0) | F7 Reports, F8 Notifications |