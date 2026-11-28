# Risks and Limitations

This page lists what the version of FixIt Campus submitted on 28 November 2026 (tag `v1.0.0`, commit `e70d5ec`) does not do, or does only in part. It lists 32 limitations (L-01 to L-32). A row can be marked **Fixed** in a later version instead of being deleted, so the history stays visible (the status reporting part of configuration management). The response for every row is to accept the limitation: the exposure is low for a course project, so we did not plan a fix or a contingency for it.

Section 1 lists limitations of the whole project and section 2 the features that are not in version v1.0.0. Sections 3 to 5 list each member's limitations, with evidence on that member's own pages.

## 1. Whole project

| # | Limitation | Affects | Evidence |
|---|---|---|---|
| L-01 | The app runs only on the development server (`DEBUG = True`, empty `ALLOWED_HOSTS`) and is not deployed | All | `settings.py`, lines 28 and 30 |
| L-02 | HTTPS with TLS 1.2 is not verified, because the development server uses HTTP | NFR-06 | No test |
| L-03 | No load test, so 200 users in 2 seconds is not verified. SQLite is a single-file database without row locks: in a manual check with 40 pairs of parallel Accept requests, no complaint was assigned twice, but about half of the pairs (17 and 20 of 40 in two runs) raised a "database is locked" error (a 500 page) | NFR-01, FR-12 | No load test; Appendix A on this page |
| L-04 | No automated browser, system or acceptance tests; the tests use Django's test client and a temporary database | All | [[Unit Testing]], section 7 |
| L-05 | Code documentation covers only merged code, shows no private (`_`) functions, and `interrogate` checks that a docstring exists, not that it is good | All | [[Source Code Documentation]], section 6 |
| L-06 | Only 36 of the 92 non-merge commits follow the Conventional Commits format (16 of the 17 commits that change Python files). The others are early setup commits, some documentation commits and GitHub web edits | All | [[Git Usage]], section 7 |
| L-07 | The folders `docs/scrum`, `docs/user-stories` and `docs/meetings` are empty template folders; the meeting minutes are on the Wiki | All | Repository, `.gitkeep` files |

## 2. Features not complete

| # | Limitation | Affects | Evidence |
|---|---|---|---|
| L-08 | F6 Supervisor (Overdue escalation, monitoring, assigning) exists only as screen designs in Figma; the code is not in version v1.0.0, so the supervisor screens are not implemented | FR-15 to FR-17 | [[F5 F6 (Puja Sur)]] |
| L-09 | F7 Reports and F8 Notifications are not in version v1.0.0. Their screens are not on the Wiki and there is no F7 F8 page | FR-05, FR-18, FR-19 | No F7 F8 page and no code on `main` |
| L-10 | Safety Hazard notification (FR-08) is only a hook: the flag is saved and shown, but nobody is notified (it needs FR-05) | FR-08 | [[F3 F4 Code Review (Jannatun Naim)]], finding 20 |
| L-11 | Resolving or rejecting a complaint does not notify the complainant or the followers; the code has a hook where FR-05 will plug in | FR-05, FR-13, FR-20 | `services.py`, hooks in `resolve_complaint` and `reject_complaint` |

## 3. F1 and F2: Abdullah Al Zubair

| # | Limitation | Affects | Evidence |
|---|---|---|---|
| L-12 | After 5 wrong passwords the account is locked for 15 minutes, so anyone can lock a real user on purpose (denial of service) | FR-02 | SDS, UC-02 |
| L-13 | A locked account cannot reset its password, so the owner has no way out until the lock ends | FR-02, FR-04 | SDS, UC-04, alternate flow 2c |
| L-14 | The "locked" message shows that the ID exists | FR-02, FR-04 | SDS, UC-04, alternate flow 2c |
| L-15 | Many wrong OTPs sent at the same moment can exceed 3 guesses | FR-01, FR-04 | [[F1 F2 Code Review (Abdullah Al Zubair)]], finding 5 |
| L-16 | The registration OTP counts as the first of 5 OTP requests | FR-01 | [[F1 F2 Code Review (Abdullah Al Zubair)]], finding 6 |
| L-17 | If email or SMS fails, the user sees a 500 page | FR-01, FR-04 | [[F1 F2 Code Review (Abdullah Al Zubair)]], finding 4 |
| L-18 | OTP messages are printed to the console, not sent as email or SMS (`ConsoleOtpSender`) | FR-01, FR-04 | `settings.py`, line 134 |
| L-19 | IUB records come from a JSON file, not from the real university system (`JsonRecordsClient`) | FR-01 | `settings.py`, line 135 |
| L-20 | The OTP page has no countdown, the reset page has no ID hint, error fields keep a normal border, and Verify stays enabled after too many wrong OTPs | FR-01, FR-02, FR-04 | [[F1 F2 (Abdullah Al Zubair)]] (design versus implementation), [[F1 F2 Nielsen (Abdullah Al Zubair)]] (F-4 to F-6) |
| L-21 | No favicon, no `<h1>` on the login page, and a redundant link (all Low, not fixed) | FR-02 | [[F1 F2 Nielsen (Abdullah Al Zubair)]] (F-1 to F-3) |
| L-22 | A correct OTP on the third attempt (after two wrong ones) has no test, and the password has no maximum length, so its upper boundary cannot be tested | FR-01, FR-04 | [[F1 F2 Unit Testing (Abdullah Al Zubair)]], section on equivalence classes |

## 4. F3 and F4: Jannatun Naim

| # | Limitation | Affects | Evidence |
|---|---|---|---|
| L-23 | Two complaints submitted at the same moment can get the same ID; the database rejects one and the user sees an error (no automatic retry) | FR-06 | [[F3 F4 Code Review (Jannatun Naim)]], finding 21 |
| L-24 | Photo checks look at extension, size and first bytes, so a damaged file with a valid header can pass | FR-06 | [[F3 F4 Code Review (Jannatun Naim)]], finding 22 |
| L-25 | Locations and categories are example values, not the official university lists (SRS Assumption 4) | FR-06 | [[F3 F4 Code Review (Jannatun Naim)]], finding 23 |
| L-26 | Only the complaint owner can view its photos; staff and supervisors cannot yet | FR-06, FR-11 | [[F3 F4 Code Review (Jannatun Naim)]], finding 24 |
| L-27 | The dependent location lists and the "Already reported?" panel use JavaScript, which the automated tests do not run; they were checked by hand | FR-06, FR-07 | [[F3 F4 Code Review (Jannatun Naim)]], limits of the tools |
| L-28 | Six wireframe screens (confirmation, Resolved, Reopen, empty state, In Progress, Expired) were not compared with the implementation; lists have no paging | FR-06, FR-09, FR-10 | [[F3 F4 (Jannatun Naim)]], section 3 |
| L-29 | Low contrast on grey helper text, an empty table header, no `<h1>`, and a cramped table and three-row navbar on a phone | FR-09, FR-21 | [[F3 F4 Nielsen (Jannatun Naim)]] (F-1 to F-3, F-6, F-7) |

## 5. F5 and F6: Puja Sur

| # | Limitation | Affects | Evidence |
|---|---|---|---|
| L-30 | The Nielsen review of F5 and F6 is based on the Figma screens only. Lighthouse and WAVE were not run on the implemented F5 pages, and F6 is not coded | FR-11 to FR-17, FR-20 | [[F5 F6 Nielsen (Puja Sur)]] |
| L-31 | No undo after Resolve, no confirmation before Resolve, no bulk assign, no help page (all Low, not fixed) | FR-13, FR-17 | [[F5 F6 Nielsen (Puja Sur)]] (N-1 to N-4) |
| L-32 | The Safety Hazard badge colour is not decided (Components versus My Complaints) | FR-08 | [[F5 F6 Nielsen (Puja Sur)]] |

## Appendix A. Concurrency check for L-03

Two staff members press Accept on the same complaint at the same moment. The script repeats this 40 times with two threads. It creates test users and complaints, so run it only in a fresh clone with a new database (it is not part of the repository).

Save the script as `conc_check.py` next to `manage.py` (inside `src`), then run:

    cd src
    python manage.py migrate
    python conc_check.py

Result on 28 November 2026 (Python 3.14, Django 6.0, SQLite), two runs: 17 and 20 of the 40 pairs raised "database is locked" for one of the two requests; in the other pairs the second request was refused with "Complaint already assigned"; no complaint was assigned to both staff members.

```python
import os, threading, django
os.environ["DJANGO_SETTINGS_MODULE"] = "fixit_campus.settings"
django.setup()
from django.utils import timezone
from django.db import connection
from campus.models import User, Complaint
from campus.services import accept_complaint, ServiceError

a = User.objects.create(username="9000001", role="maintenance_staff", account_status="active")
b = User.objects.create(username="9000002", role="maintenance_staff", account_status="active")
s = User.objects.create(username="9000003", role="student", account_status="active")
now = timezone.now()
res = []
for n in range(40):
    c = Complaint.objects.create(
        complaint_id=f"CMP-2026-{n:05d}", submitted_by=s, category="plumbing",
        building="X", room_or_area="1", status="open",
        created_at=now, opened_at=now, status_changed_at=now)
    bar = threading.Barrier(2)
    out = {}

    def go(u, k):
        try:
            bar.wait()
            accept_complaint(u, c.complaint_id)
            out[k] = "ok"
        except ServiceError as e:
            out[k] = "svc:" + e.message
        except Exception as e:
            out[k] = type(e).__name__ + ":" + str(e)[:30]
        finally:
            connection.close()

    t = [threading.Thread(target=go, args=(a, "a")),
         threading.Thread(target=go, args=(b, "b"))]
    [x.start() for x in t]
    [x.join() for x in t]
    c.refresh_from_db()
    res.append((tuple(sorted(out.values())),
                c.assigned_to.username if c.assigned_to else None))
from collections import Counter
for k, v in Counter(r[0] for r in res).items():
    print(v, k)
print("double-assign (both ok):", sum(1 for r in res if r[0].count("ok") == 2))
```