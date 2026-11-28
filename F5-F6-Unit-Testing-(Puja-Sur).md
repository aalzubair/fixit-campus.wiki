# F5 F6 Unit Testing (Puja Sur)

This page documents the automated tests of Feature 5 (Staff actions: filter, accept, resolve, location history, reject; FR-11 to FR-14 and FR-20). The whole test suite is described on [[Unit Testing]]. F6 (Supervisor) is not coded in version v1.0.0, so it has no tests (see [[Risks and Limitations]], L-08).

## 1. Test files

| File | Level (Lecture 5) | Tests | What it covers |
|---|---|---|---|
| `test_services_staff.py` | Unit / module: the service functions are called directly | 31 | `list_staff_complaints`, `accept_complaint`, `resolve_complaint`, `reject_complaint`, `get_staff_complaint_detail` |
| `test_views_staff.py` | Integration: a real HTTP request goes through URL, view, service and the test database | 23 | The staff list, detail, accept, resolve and reject pages, access rules and the SRS messages |
| `staff_base.py` | Shared setup | none | `StaffTestCase`: two maintenance staff members, a supervisor, the complainant roles (student, faculty member, administrator), helpers that make Open, In Progress and Resolved complaints, and a fixed clock |

54 tests in total. 49 were added with the feature (`4d96bc8`) and 5 after the pull request review (`e433d37`, see [[F5 F6 Code Review (Puja Sur)]]).

## 2. Automated testing

Run from the `src/` folder:

```
python manage.py test campus.tests.test_services_staff campus.tests.test_views_staff
```

Result on `main` (28 November 2026):

```
Ran 54 tests in 1.345s

OK
```

The full suite (`python manage.py test`) runs 425 tests, all OK.

## 3. Coverage of the F5 code

The F5 tests were run **alone** with coverage, to check that they cover the F5 code without help from the other members' tests:

```
coverage run --branch --source=campus --omit="*/migrations/*,*/tests/*" manage.py test campus.tests.test_services_staff campus.tests.test_views_staff
coverage report -m
```

| F5 code | Statements and branches covered |
|---|---|
| `services.py`: `list_staff_complaints`, `get_staff_complaint_detail`, `accept_complaint`, `resolve_complaint`, `reject_complaint`, `_get_complaint_for_update`, `_check_assigned_or_supervisor`, `StaffFilters`, `StaffComplaintDetail` | 100% |
| `views.py`: `staff_complaints_view`, `staff_complaint_detail_view`, `accept_complaint_view`, `resolve_complaint_view`, `reject_complaint_view`, `_run_staff_action` | 100% |
| `forms.py`: `StaffFilterForm`, `RejectForm` | 100% |

With the full suite, the whole `campus` app has 100% statement and branch coverage (see [[Unit Testing]], section 5).

## 4. Key test cases

| ID | Requirement | Technique | Input | Expected result | Test |
|---|---|---|---|---|---|
| TC-F5-01 | FR-11 | Equivalence | Complaints in all four statuses, one Safety Hazard | All are listed, Safety Hazard first | `test_list_shows_every_status_with_safety_hazard_first` |
| TC-F5-02 | FR-11 | Equivalence | Filters that match nothing | Empty list, "No complaints match your filters." | `test_filters_with_no_match_give_an_empty_list`, `test_empty_list_and_no_match_messages` |
| TC-F5-03 | FR-12 | State transition | Staff member accepts an Open, unassigned complaint | In Progress, assigned to this staff member | `test_open_complaint_becomes_in_progress_and_mine` |
| TC-F5-04 | FR-12 | Equivalence | Accept a complaint that another staff member has | "Complaint already assigned", nothing changes | `test_in_progress_complaint_of_another_cannot_be_accepted`, `test_open_complaint_assigned_to_another_cannot_be_accepted` |
| TC-F5-05 | FR-13 | State transition | Assigned staff member resolves an In Progress complaint | Resolved, with the time saved | `test_assigned_staff_member_resolves_with_time` |
| TC-F5-06 | FR-13 | Equivalence | Another staff member tries to resolve | "Only the assigned staff member or a supervisor can resolve this complaint." | `test_other_staff_member_cannot_resolve` |
| TC-F5-07 | FR-13 | Precondition | Resolve an Open complaint | "Please accept this complaint first." | `test_open_complaint_must_be_accepted_first` |
| TC-F5-08 | FR-14 | Equivalence | A place with and without earlier complaints | Earlier complaints listed (Rejected included), or "No complaint history available." | `test_history_lists_earlier_complaints_at_same_place`, `test_history_is_empty_without_earlier_complaints` |
| TC-F5-09 | FR-20 | Equivalence | Reject with an empty reason | "Please enter a reason.", nothing changes | `test_missing_reason_shows_message` |
| TC-F5-10 | FR-20 | Postcondition | Reject with a reason | Rejected; reason, who and when are saved | `test_open_complaint_can_be_rejected_by_any_staff` |
| TC-F5-11 | FR-12, FR-13, FR-20 | Equivalence | A student, faculty member or administrator posts to accept, resolve or reject | Refused (403 on the page, `ServiceError` in the service), nothing changes | `test_complainant_roles_get_403_on_accept_and_resolve`, `test_complainant_roles_cannot_resolve`, `test_complainant_roles_cannot_reject` |

## 5. Equivalence classes

### Who does the action

| Class | Accept (FR-12) | Resolve (FR-13) | Reject (FR-20) | Tests |
|---|---|---|---|---|
| Maintenance staff, assigned to the complaint | Allowed | Allowed | Allowed | `test_open_complaint_assigned_to_me_can_be_accepted`, `test_assigned_staff_member_resolves_with_time`, `test_assigned_staff_member_rejects_in_progress` |
| Maintenance staff, not assigned | Allowed only if unassigned and Open | Refused | Open: allowed; In Progress: refused | `test_other_staff_member_cannot_resolve`, `test_other_staff_member_cannot_reject_in_progress` |
| Supervisor | Refused (FR-12 is for staff only) | Allowed | Allowed | `test_supervisor_cannot_accept`, `test_supervisor_can_resolve_a_complaint_of_staff`, `test_supervisor_rejects_in_progress_of_staff` |
| Student, faculty member, administrator | Refused | Refused | Refused with the FR-20 message | `test_only_maintenance_staff_can_accept`, `test_complainant_roles_cannot_resolve`, `test_complainant_roles_cannot_reject`, `test_complainant_gets_the_fr20_message` |
| Not logged in | Sent to login | Sent to login | Sent to login | `test_anonymous_user_goes_to_login`, `test_anonymous_user_posting_goes_to_login` |

### Status of the complaint

| Status | Accept | Resolve | Reject | Tests |
|---|---|---|---|---|
| Open | Allowed | Refused ("Please accept this complaint first.") | Allowed | `test_open_complaint_becomes_in_progress_and_mine`, `test_open_complaint_must_be_accepted_first`, `test_open_complaint_can_be_rejected_by_any_staff` |
| In Progress | Refused if another staff member has it | Allowed for the assignee or a supervisor | Allowed for the assignee or a supervisor | see the table above |
| Resolved, Rejected | Refused | Refused | Refused | `test_resolved_or_rejected_complaint_cannot_be_accepted`, `..._cannot_be_resolved`, `..._cannot_be_rejected` |
| Unknown complaint ID | "Not found" | "Not found" | "Not found" (404 on the pages) | `test_unknown_complaint_cannot_be_accepted`, `test_unknown_complaint_action_gives_404`, `test_unknown_complaint_gives_404` |

## 6. Limits

- **Boundary values:** F5 has few numeric limits. The reject reason has a maximum of 500 characters (the same field as the reopen reason), but there is no F5 test at 500 and 501 characters, and no test for a reason of only spaces.
- **Two staff members accepting at the same moment:** `accept_complaint` uses one transaction with `select_for_update`. The tests run one request at a time, so this case is not tested. SQLite has no row locks; it serialises the writes instead.
- **Notifications:** FR-13 Confirmations 2 and 6 and FR-20 Confirmation 4 need FR-05 (notifications), which is not built. The tests do not check notifications (see [[Risks and Limitations]], L-11).
- **No browser tests:** the tests use Django's test client, which does not run a real browser.
