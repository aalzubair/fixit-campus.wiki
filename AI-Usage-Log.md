# AI Usage Log

This page records the AI assistance used in version v1.0.0 (28 November 2026): features F1 to F5 and the member name change CR-03. The prompt file names show which feature each prompt belongs to.

## 1. Where AI was used

| Area | How AI was used |
|---|---|
| SRS and SDS | The content was written by the team. AI was used to polish the wording. |
| Source code | AI-assisted coding under the rules in `CLAUDE.md`. The developer reviewed and tested the code. |
| Source code documentation | AI-assisted docstrings and the Sphinx setup (see Source Code Documentation). |
| Architecture rules | AI-assisted `test_architecture.py`, which checks the layer rules (see Architecture). |
| All writing | All writing in this project, including the prompts, was also checked for grammar and polished with AI to keep it professional. |
| Wiki pages | AI drafted the wording of Wiki text (for example, Git Usage, Source Code Documentation, Unit Testing, Architecture and Coding Standards). The author checked and edited it before saving. |

## 2. Rules the AI had to follow

The file `CLAUDE.md` in the repository holds the rules for every AI coding session:

- Follow the [[Coding Standards]] and the layer rules of the [[Architecture]] page.
- Ask for a plan first and wait for approval before writing code.
- Explain each file in simple words and list assumptions.
- Do not run `git commit`, `git push` or `git checkout`, and do not create branches. The developer does all Git work.
- Do not edit files under `docs/` unless asked.
- Do not add dependencies without asking.

## 3. How AI output was checked

- flake8, black and pylint (see [[Coding Standards]]).
- The automatic tests, including the architecture tests (see [[Unit Testing]]).
- Review of every pull request by a teammate (see [[Code Review]]).

## 4. Prompts, problems found and fixes

All prompts and responses are saved in the repository folder `docs/ai-prompts/`. The file names show the topic and the order.

| Files | Date | Tool | Purpose |
|---|---|---|---|
| ARCH-prompt-01, 02 and ARCH-response-01, 02 | 15 Nov 2026 | Claude | Architecture design, then a revision of the package diagram after team review |
| F1-prompt-01 to 08 and F1-response-01 to 08 | 19 to 20 Nov 2026 | Claude Code | Feature 1 (Register with OTP): plan, four approved stages (setup, services, forms and views, tests), a lint fix, and fixes after the review |
| F1-review-prompt-01 and F1-review-response-01 | Nov 2026 | Claude Code (read-only reviewer) | Independent review of the Feature 1 branch against the rules in `CLAUDE.md` |
| F2-prompt-01 to 06 and F2-response-01 to 06 | Nov 2026 | Claude Code | Feature 2 (Login, Logout, Reset password): plan, approved stages, tests, and a fix for the back-button problem |
| F3-F4-prompt-01 to 06 and F3-F4-response-01 to 05 | committed 26 Nov 2026 | Claude | Features 3 and 4 (Submit complaint; Track, Reopen, Browse). The folder has six prompts and five responses. |
| F5-prompt-01, 02 and F5-response-01, 02 | committed 24 Nov 2026 | Claude | Feature 5 (Staff actions) |
| NAME-prompt-01 to 07 and NAME-response-01 to 07 | 24 to 25 Nov 2026 | Claude Code | Adding the member name to the university records (CR-03): plan, approved stages, tests, and two review fixes (an empty name is rejected, and last_name is cleared) |

| Where the problem was found | Problem | Fix |
|---|---|---|
| Independent AI review of Feature 1 | 13 findings, for example, a second submit after an expired OTP showed the wrong message | Findings 1, 5, 6, 8, 13, and an ordering detail were fixed (97 tests pass). The other findings were deliberately left unchanged (see [[Code Review]]). |
| Manual browser test of Feature 2, 22 Nov 2026 | After logging out, the browser back button showed a protected page from its cache. The server was correct. | Pages are sent with `never_cache`, and a small script reloads a page restored from the cache (5 new tests, 224 in total). |
| Reviewer's comments on the name pull request, 25 Nov 2026 | Two edge cases: an empty member name was accepted, and an old last_name stayed on the account after login. | An empty name is rejected in UniversityMember, and last_name is cleared when the name is copied (commit b53de2c, 243 tests pass). |
| Running the tests and coverage for the member name change (CR-03), 25 Nov 2026 | Coverage showed 99% on the first run, because the command also counted manage.py. | The documented command is used, run from src/ with --source=campus and --omit for migrations and tests. It gives 100%. |
| Running pylint for the member name change (CR-03), 25 Nov 2026 | Pylint gave 9.99 after the new tests were added, because the test class had 21 public methods, above the limit. | The new tests were moved into a separate class. Pylint gives 10.00. |
| Review comments on the F5 pull request | Role checks in accept and resolve, and staff names | Changed in commit e433d37 (27 Nov 2026) |
