# Code Review Tools and Findings

## 1. How we review
- **Pull request review by a teammate.** The reviewer approves, the author merges.
- **AI-assisted review.** A separate, read-only AI session reviewed the Feature 1 branch with the seven-point checklist from the course slides: Design, Functionality, Complexity, Tests, Naming, Comments, Documentation. Its comments are written as questions ("What does a user see if...?"), as the slides recommend. Prompts and responses are in `docs/ai-prompts/`.
- **Static analysis on every change.** flake8 (style), black (formatting) and pylint with pylint-django (bugs, complexity). All three are clean and pylint scores 10.00/10.

| | Code review | Static analysis |
|---|---|---|
| Who | Teammate or AI reviewer | Tools |
| Finds | Design and logic problems | Style and common bugs |
| Our tools | GitHub pull requests | flake8, black, pylint |

<img width="691" height="362" alt="9-7-tools-all-clean" src="https://github.com/user-attachments/assets/e79326e5-3e2b-493a-942a-d36b65380c73" />

## 2. Findings

The AI review produced 13 findings with a checklist verdict for each of the seven areas:
<img width="1219" height="676" alt="9-5-review-findings-file" src="https://github.com/user-attachments/assets/da7ce632-3fd7-4a87-a683-8ac07c777291" />

We fixed or accepted them as follows:

| # | Source | Finding | Where | Result |
|---|---|---|---|---|
| 1 | AI review | A second Verify after expiry showed "Too many wrong attempts" instead of "expired" | `services.py` | Fixed in `43fa2e7` |
| 2 | AI review | `_check_otp` saved the OTP in some paths but not on success, easy to misuse in FR-04 | `services.py` | Fixed in `43fa2e7` (verify is now atomic) |
| 3 | AI review | `RegistrationError` also used by password reset | `services.py` | Renamed to `ServiceError` in `43fa2e7` |
| 4 | AI review | If email or SMS fails, the user sees a 500 page | `views.py`, `services.py` | Accepted as a known limitation (not fixed in this project) |
| 5 | AI review | Many wrong OTPs sent at the same moment can exceed 3 guesses | `services.py` | Accepted as a known limitation (not fixed in this project) |
| 6 | AI review | The registration OTP counts as the first of 5 requests | `services.py` | Accepted as a known limitation (not fixed in this project) |
| 7 | pylint | `too-many-public-methods` (26 tests in one class, limit 20) | Feature 2 tests | Fixed, class split by acceptance criterion |
| 8 | pylint | `line-too-long` (score 9.99/10) on a 124-character line that Django generated itself | `settings.py` line 89 | Silenced with one comment in `4379ee5`, pylint 10.00/10 |

### Evidence for findings 1 to 3
This is one diff from commit `43fa2e7`. It shows the new `_missing_otp_message` helper (finding 1), `_check_otp` no longer marking the OTP used (finding 2), and `RegistrationError` renamed to `ServiceError` (finding 3).

<img width="1268" height="649" alt="9-1-finding-expired-otp-fix" src="https://github.com/user-attachments/assets/2fc0f5df-9948-4782-b8ed-fb9e1e4cbf6c" />

### Evidence for finding 7
<img width="1169" height="632" alt="9-6-pylint-too-many-methods" src="https://github.com/user-attachments/assets/aedf6d3c-8190-4a00-a4bb-895102eea838" />

### Evidence for finding 8
<img width="1281" height="473" alt="9-4-pylint-line-too-long" src="https://github.com/user-attachments/assets/6fa6f264-623a-4756-8419-92d4a2a67f97" />

(Teammate review comments from PR #6 and the Feature 2 PR will be added here [if any])

## 3. Limits of the tools
- **Tools disagree / not our code:** pylint flagged a line that Django generated itself (finding 8). flake8 did not, because our `.flake8` ignores long lines in `settings.py`, and black never splits text inside quotes.
- **Limited context:** pylint could not see `.url` on a plain `HttpResponse`, so a test was rewritten to read the `Location` header.
- **False negative:** after logout the browser Back button still showed the old page. All 219 tests and all three tools passed at that time. We found it only by testing by hand in Chrome, then fixed it and added 5 tests (224 in total).