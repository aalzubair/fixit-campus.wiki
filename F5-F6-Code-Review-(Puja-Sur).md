# F5 F6 Code Review (Puja Sur)

This page records the code review of Feature 5 (Staff actions, FR-11 to FR-14 and FR-20). The method and the tools are described on [[Code Review]]. F6 (Supervisor) is not coded in version v1.0.0, so it has no code review.

## 1. Pull request review

F5 was first opened as pull request #13. It was closed automatically when its base branch `feature/F3-F4` was deleted. The four F5 commits were then rebased onto the new `main` (one conflict in the import list of `services.py`, both names kept) and opened again as **pull request #17**.

Abdullah Al Zubair reviewed pull request #17 with the seven-point checklist from the course slides and **approved** it on 27 November 2026, with four non-blocking suggestions and one note:

| # | Source | Finding | Where | Result |
|---|---|---|---|---|
| 1 | Teammate review | `accept_complaint` and `resolve_complaint` have no role check in `services.py` (`reject_complaint` has one). Only the view decorator protects them, and no test posts to accept or resolve as a student | `services.py`, tests | Fixed in `e433d37`: `accept_complaint` refuses anyone who is not maintenance staff, `resolve_complaint` anyone who is not staff or a supervisor, with `MSG_NOT_AUTHORIZED`. 5 new tests |
| 2 | Teammate review | "Rejected by" and "Assigned to" show the ID number. FR-20 and CR-03 want the name | `staff_complaints.html`, `staff_complaint_detail.html` | Fixed in `e433d37`: `get_full_name\|default:username`, like the navbar. Test `test_staff_names_are_shown_instead_of_id_numbers` |
| 3 | Teammate review | `select_for_update` does nothing on SQLite, so the docstring of `accept_complaint` claims too much | `services.py` | Fixed in `e433d37`: the docstring says the row is locked only on databases with row locks; SQLite serialises the writes instead |
| 4 | Teammate review | `REJECTABLE_STATUSES` equals `BROWSABLE_STATUSES`; reuse one or rename it (`ACTIVE_STATUSES`) | `constants.py` | Not changed in v1.0.0 (non-blocking). Both constants are still `(Open, In Progress)` |
| 5 | Teammate review (note) | The known gaps (FR-13 Confirmations 2 and 6, FR-20 Confirmation 4 need FR-05 notifications) should go to the Risks page | [[Risks and Limitations]] | Done: L-11 |

### Tests added after the review

| Test | File | What it checks |
|---|---|---|
| `test_only_maintenance_staff_can_accept` | `test_services_staff.py` | A supervisor, student, faculty member and administrator cannot accept; the complaint stays Open and unassigned |
| `test_complainant_roles_cannot_resolve` | `test_services_staff.py` | A student, faculty member and administrator cannot resolve |
| `test_complainant_roles_get_403_on_accept_and_resolve` | `test_views_staff.py` | The same roles get 403 on the accept and resolve pages |
| `test_anonymous_user_posting_goes_to_login` | `test_views_staff.py` | A user who is not logged in is sent to the login page |
| `test_staff_names_are_shown_instead_of_id_numbers` | `test_views_staff.py` | The list and detail pages show names, not ID numbers |

The test suite grew from 420 to 425 tests, all OK. Pull request #17 was merged into `main` on 27 November 2026 (merge commit `1f64d41`).

## 2. AI usage

The code and the review fixes were written with Claude under `CLAUDE.md`. The prompts and responses are in `docs/ai-prompts/`:

- `F5-prompt-01.md` and `F5-response-01.md`: the feature
- `F5-prompt-02.md` and `F5-response-02.md`: the fixes for findings 1 to 3 above

## 3. Static analysis

Checked on `main` after the merge (28 November 2026):

| Tool | Result |
|---|---|
| flake8 | Clean |
| black | Clean (`39 files would be left unchanged`) |
| pylint with pylint-django | 10.00/10 |
| `python manage.py check` | No issues |
| `makemigrations --check` | No changes (F5 adds no migration) |

## 4. Known limitations from the review

- Notifications for resolve and reject wait for FR-05 (see [[Risks and Limitations]], L-11).
- The complaint photo is not shown on the staff page yet, because in F4 the photo address is limited to the complaint owner.
- FR-13 Confirmation 3 has no exact text in the SRS; the message is "Please accept this complaint first."
