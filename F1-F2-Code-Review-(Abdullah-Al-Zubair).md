# F1 F2 Code Review (Abdullah Al Zubair)

This page records the code reviews of features F1 and F2 and the member name change CR-03, up to 25 November 2026. The method and the tools are described on [[Code Review]].

## 1. Findings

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

## 2. Teammate review

A teammate reviewed the pull request for change CR-03 (the member name in the IUB records) and approved it after two comments. Both comments were correct, and both were fixed in the same pull request.

| # | Reviewer | Comment | Where | Result |
|---|---|---|---|---|
| 9 | Jannatun Naim | An empty or whitespace-only name in the IUB records is accepted. Could we validate that the name is not empty? | `records.py` | Fixed in `b53de2c`: `UniversityMember` rejects it with `ValueError` |
| 10 | Jannatun Naim | How will an existing account with a `last_name` behave when its `first_name` is updated? | `services.py` | Fixed in `b53de2c`: the helper clears `last_name` and strips the name |

Evidence: pull request #10 (review comments, the fix commit `b53de2c`, 9 new tests, 243 in total). The prompts for the fix are `NAME-prompt-05` to `07` in `docs/ai-prompts/`.