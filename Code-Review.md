# Code Review Tools and Findings

This page describes how the team reviews code. The findings of each team member are on their own page, listed in section 3.

## 1. How we review
- **Pull request review by a teammate.** The reviewer approves; the author merges.
- **AI-assisted review.** A separate, read-only AI session reviewed the Feature 1 branch with the seven-point checklist from the course slides: Design, Functionality, Complexity, Tests, Naming, Comments, Documentation. Its comments are written as questions ("What does a user see if...?"), as the slides recommend. Prompts and responses are in `docs/ai-prompts/`.
- **Static analysis on every change.** flake8 (style), black (formatting), and pylint with pylint-django (bugs, complexity). All three are clean, and pylint scores 10.00/10.

| | Code review | Static analysis |
|---|---|---|
| Who | Teammate or AI reviewer | Tools |
| Finds | Design and logic problems | Style and common bugs |
| Our tools | GitHub pull requests | flake8, black, pylint |

<img width="691" alt="9-7-tools-all-clean" src="https://github.com/user-attachments/assets/e79326e5-3e2b-493a-942a-d36b65380c73" />

## 2. Limits of the tools
- **Tools disagree / not our code:** pylint flagged a line that Django generated itself (finding 8 on the F1 F2 page). flake8 did not, because our `.flake8` ignores long lines in `settings.py`, and black never splits text inside quotes.
- **Limited context:** pylint could not see `.url` on a plain `HttpResponse`, so a test was rewritten to read the `Location` header.
- **False negative:** after logout the browser Back button still showed the old page. All 219 tests and all three tools passed at that time. We found it only by testing by hand in Chrome, then fixed it and added 5 tests (224 in total).

## 3. Reviews by team member

| Owner | Page | Features |
|---|---|---|
| Abdullah Al Zubair | [[F1 F2 Code Review (Abdullah Al Zubair)]] | F1 Register + OTP, F2 Login, Logout, Reset password |
| Jannatun Naim | [[F3 F4 Code Review (Jannatun Naim)]] | F3 Submit complaint, F4 Track, Reopen, Browse |
| Puja Sur | [[F5 F6 Code Review (Puja Sur)]] | F5 Staff actions (merged in PR #17 after review); F6 Supervisor (screens only, not coded) |
| Asiful Islam | No page (F7 and F8 are not in version v1.0.0) | F7 Reports, F8 Notifications |