# F5 F6 Source Code Documentation (Puja Sur)

Docstrings of Feature 5 (Staff actions: filter, accept, resolve, location history, reject; FR-11 to FR-14 and FR-20). The standard, the Sphinx tool, the `interrogate` coverage and the rebuild steps are on [[Source Code Documentation]]. F6 (Supervisor) is not coded in version v1.0.0, so it has no source code to document.

## 1. What is documented

Every F5 class and function has a Google-style docstring: what it does, then **Args**, **Returns** and **Raises** where they apply. Where it fits, the docstring names the requirement (for example "(FR-20)").

| Layer | File | Documented items |
|---|---|---|
| Application (business rules) | `services.py` | `StaffFilters`, `StaffComplaintDetail`, `list_staff_complaints()`, `get_staff_complaint_detail()`, `accept_complaint()`, `resolve_complaint()`, `reject_complaint()`, and the private helpers `_get_complaint_for_update()` and `_check_assigned_or_supervisor()` |
| Presentation (pages) | `views.py` | `staff_complaints_view()`, `staff_complaint_detail_view()`, `accept_complaint_view()`, `resolve_complaint_view()`, `reject_complaint_view()`, and the private helper `_run_staff_action()` |
| Presentation (forms) | `forms.py` | `StaffFilterForm`, `RejectForm` |
| Tests | `staff_base.py`, `test_services_staff.py`, `test_views_staff.py` | Every test class and test method (74 items). Most test docstrings name the SRS confirmation they check |

## 2. Quality example

The docstring of `reject_complaint()` in `services.py` says what the function does, what is saved, each argument, and every case in which it raises an error:

```python
def reject_complaint(user: User, complaint_id: str, reason: str) -> None:
    """Reject an Open or In Progress complaint with a reason (FR-20).

    The reason, the person who rejected it and the time are saved.

    Args:
        user: The logged-in user.
        complaint_id: The complaint ID.
        reason: The checked, non-empty reason.

    Raises:
        ServiceError: If the user is not staff or a supervisor, the complaint
            does not exist, is Resolved or Rejected, or is In Progress with
            another staff member and the user is not a supervisor.
    """
```

The docstring of `accept_complaint()` also records a design decision. After the review of pull request #17 (see [[F5 F6 Code Review (Puja Sur)]], finding 3), it explains that `select_for_update` locks the row only on databases with row locks, and that SQLite serialises the writes instead.

## 3. How the docstrings were checked

**Coverage with `interrogate`** (28 November 2026, `main`):

```
interrogate -vv --exclude src/campus/migrations src/campus/services.py src/campus/views.py src/campus/forms.py
```

All 17 F5 items in `services.py`, `views.py` and `forms.py` are reported as COVERED. The F5 test files are also at 100% (`staff_base.py` 5 of 5, `test_services_staff.py` 38 of 38, `test_views_staff.py` 31 of 31). The whole app is at 747 of 747 (100%).

**Sphinx output:** the HTML was built with

```
sphinx-build -b html docs/sphinx/source docs/sphinx/build/html
```

The page `campus.html` contains entries for `StaffFilters`, `StaffComplaintDetail`, `list_staff_complaints`, `get_staff_complaint_detail`, `accept_complaint`, `resolve_complaint` and `reject_complaint`, each with its description and its Args, Returns or Raises sections.

**Checked against the code:** the Raises sections were compared with the error messages that the F5 tests expect (see [[F5 F6 Unit Testing (Puja Sur)]]). The 54 F5 tests pass.

## 4. Limits

- The private helpers (`_get_complaint_for_update`, `_check_assigned_or_supervisor`, `_run_staff_action`) have docstrings, but Sphinx does not show them by default.
- Sphinx prints "duplicate object description" warnings for the fields of the data classes, including `StaffFilters` and `StaffComplaintDetail`. The same warning appears for the data classes of other features. The pages are still built.
- F6 is not coded, so there are no F6 docstrings.
