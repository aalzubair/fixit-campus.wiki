# F3 and F4 (Jannatun Naim)

This page describes the code review of F3 (Submit Complaint) and F4 (Track, Reopen, Browse), up to 27 November 2026. The features were implemented with AI assistance (Claude). Prompts and responses are in `docs/ai-prompts/F3-F4-*.md` and are summarised in the [[AI Usage Log]].

## 1. How We Review

**Teammate pull request review**

Abdullah Al Zubair reviewed the original F3/F4 pull request [#12](https://github.com/aalzubair/fixit-campus/pull/12). Following the review, the branch was rebuilt on the current `main` branch, and a new pull request, [#16](https://github.com/aalzubair/fixit-campus/pull/16), was opened.

**AI-assisted review**

AI assistance was used during implementation and review. The prompts and responses are documented in `docs/ai-prompts/`.

**Static analysis**

Three tools were used to check code quality:

- **flake8:** checks style violations and common formatting issues.
- **black:** checks code formatting.
- **pylint with pylint-django:** checks potential bugs, code quality, and complexity.

The final checks reported no flake8 violations, no Black formatting changes were required, and Pylint achieved a score of 10.00/10.

**Automated testing and coverage**

F3/F4 added 128 tests to the project. The final test suite on version v1.0.0 contains 425 tests (see [[Unit Testing]]).

The following modules reached 100% test coverage:

- `constants.py`
- `forms.py`
- `models.py`
- `services.py`
- `urls.py`
- `views.py`

**Manual testing**

The author manually tested complaint submission, tracking, reopening, and browsing workflows in the browser using student and faculty accounts.

**Architecture tests**

`test_architecture.py` checks that:
- Views do not query the database directly.
- Forms import constants rather than defining duplicate values.
- Every defined constant is used.

### Code Review vs. Static Analysis

| Aspect | Code Review | Static Analysis |
|---|---|---|
| Who | AI reviewer, teammate, or author | Automated tools |
| Finds | Design, logic, and workflow problems | Style violations and potential code problems |
| Tools used | AI review, GitHub pull requests, manual testing | flake8, black, pylint |

## 2. Findings

The following findings continue the numbering from the F1/F2 review.

| # | Source | Finding | Location | Result |
|---|---|---|---|---|
| 11 | Pylint | `too-many-instance-attributes` (9 attributes, limit 7) | `services.py` | Fixed by splitting the classes into `ComplaintSummary` and `ListedComplaint`, separating complaint information from follow and ownership attributes. |
| 12 | Pylint | `consider-using-with` for temporary-folder handling in photo tests | `complaint_base.py` | Fixed by using `mkdtemp()` and `addCleanup(shutil.rmtree, ...)` for cleanup. |
| 13 | Pylint | Duplicate code caused by repeated location values in four test files | F3/F4 tests | Fixed by introducing shared `PLACE` and `OTHER_PLACE` constants in `complaint_base.py`. |
| 14 | flake8 | Two lines exceeded 88 characters and unused imports were present | `services.py`, tests | Fixed by correcting line lengths and removing unused imports. |
| 15 | Test | The Following tab test expected the complaint ID to appear nowhere, including HTML button attributes | `test_views_complaint.py` | Fixed by checking visible page text instead of searching the entire HTML response. |
| 16 | Coverage | `views.py` had 98% coverage because missing-photo and non-owner reopening cases were not tested | `test_views_complaint.py` | Fixed by adding two tests, bringing coverage to 100%. |
| 17 | Manual testing | The form allowed impossible location combinations, such as Block B, 2nd floor, Room 302 | `complaint_submit.html`, `views.py` | Fixed by adding dependent floor and room dropdowns, with server-side validation retained. |
| 18 | Teammate review | AI prompts and responses were missing from the pull request | `docs/ai-prompts/` | Fixed by adding the F3/F4 prompt and response files. |
| 19 | Teammate review | The branch was based on an outdated `main`, causing unrelated files to appear as additions and creating merge conflicts | Branch | Fixed by rebuilding `feature/F3-F4-rebased` from `origin/main`, applying source changes with `git apply --3way`, and resolving the `constants.py` conflict while preserving `MEMBER_NAME_MAX_LENGTH` and `COMPLAINANT_ROLES`. The old PR was closed with a link to PR #16. |
| 20 | Author review | Safety Hazard notifications (FR-08) are not sent because notifications (FR-05) are not implemented | `services.py` | Accepted as a known limitation. The hazard flag is saved and displayed. A `HOOK` comment marks future notification integration. No false notification message is shown. |
| 21 | Author review | Simultaneous submissions could generate the same complaint ID. The unique database constraint rejects duplicates, but the second submission may show an error | `services.py` | Accepted as a known limitation. Automatic retry is not implemented. |
| 22 | Author review | Photo validation checks extension, size, and initial bytes, but a damaged file with a valid header may pass | `forms.py` | Accepted as a known limitation. Full image validation was not added because Pillow is not a project dependency. |
| 23 | Author review | `LOCATIONS` and `CATEGORY_CHOICES` contain example values rather than official university lists | `constants.py` | Accepted under SRS Assumption 4. The lists can be replaced when the university provides the final values. |
| 24 | Author review | Only the complaint owner can view complaint photos | `views.py`, `services.py` | Accepted as a known limitation. Staff and supervisor access will be added in their respective features. |

## 3. Teammate Review

Abdullah Al Zubair reviewed the original F3/F4 pull request [#12](https://github.com/aalzubair/fixit-campus/pull/12) and requested two changes:

1. Add the AI prompts and responses used during implementation.
2. Rebuild the branch on the current `main` branch while preserving the CR-03 member name change.

Both changes were completed.

The new branch, `feature/F3-F4-rebased`, was submitted through [pull request #16](https://github.com/aalzubair/fixit-campus/pull/16) and approved by Abdullah.

Supporting evidence includes:
- [Original pull request #12](https://github.com/aalzubair/fixit-campus/pull/12)
- [Replacement pull request #16](https://github.com/aalzubair/fixit-campus/pull/16)
- Related commits and review comments.
- AI prompts and responses in `docs/ai-prompts/`.

## 4. Limits of the Tools

**Coverage does not guarantee correctness.**

All reviewed modules reached 100% coverage, but impossible location combinations were discovered only through manual browser testing.

**Passing tests do not guarantee a correct merge.**

The `constants.py` merge conflict could have removed the CR-03 change while all tests still passed. The conflict therefore required manual inspection.

**JavaScript is not covered by the automated Python tests.**

The dependent location dropdowns and the "Already reported?" panel were checked manually in the browser.

**Static analysis has limitations.**

Pylint identified duplicated values and temporary-folder handling issues in test code. These findings improved maintainability but did not directly indicate application bugs.

## 5. Evidence for Findings 11–16

The evidence for these findings should demonstrate the original issue, the corresponding code correction, and the final verification result.

**Finding 11 — Pylint: Too many instance attributes**

- Original Pylint warning showing the nine attributes.
- Corrected `ComplaintSummary` and `ListedComplaint` class definitions.

**Finding 12 — Pylint: Temporary-folder handling**

- Original Pylint warning in the photo tests.
- Updated `mkdtemp()` and `addCleanup()` implementation.

**Finding 13 — Pylint: Duplicate code**

- Original duplicate-code warning.
- Shared `PLACE` and `OTHER_PLACE` constants in `complaint_base.py`.

**Finding 14 — flake8 violations**

- Original flake8 output showing the line-length and unused-import violations.
- Corrected code and final flake8 output.

**Finding 15 — Incorrect test assertion**

- Original failing test or assertion.
- Updated assertion checking visible page text.

**Finding 16 — Coverage improvement**

- Original coverage report showing 98% coverage for `views.py`.
- The two additional tests.
- Final coverage report showing 100%.

**Final static-analysis evidence**

Figure 1. Pylint final result showing a score of 10.00/10 after fixes.

![Pylint final result](https://github.com/user-attachments/assets/95334fca-ac0a-4112-8c01-7ef52498d9c1)

Additional screenshots:


![Additional evidence screenshot 2](https://github.com/user-attachments/assets/dd5ccc2e-29af-4c52-ba57-b7f6da4c0a39)


## 6. Evidence for Finding 17

The evidence should show:

1. The original form allowing an invalid location combination, such as Block B, 2nd floor, Room 302.
2. The corrected form showing dependent floor and room dropdowns.
3. The corresponding server-side validation or test.

## 7. Evidence for Findings 18–19

The evidence should show:

1. Abdullah's review comments on the original pull request #12.
2. The closure of the original pull request.
3. The new pull request #16 and its approval.
4. The updated branch and relevant commits.

![Pull request review evidence](https://github.com/user-attachments/assets/eeccddc9-d9df-4a2e-aba2-f9b23b7b92e0)
<img width="925" alt="image" src="https://github.com/user-attachments/assets/645e33f4-6516-48f1-b7d0-857c71c6640c" />
