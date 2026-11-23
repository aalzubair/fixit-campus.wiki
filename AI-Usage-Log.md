# AI Usage Log

This page records where the team used AI, which rules the AI had to follow, and how its output was checked.

## 1. Where AI was used

| Area | How AI was used |
|---|---|
| SRS and SDS | AI was used to polish the wording. |
| Source code | AI-assisted coding under the rules in `CLAUDE.md`. The developer reviewed and tested the code. |
| Source code documentation | AI-assisted docstrings and the Sphinx setup (see Source Code Documentation). |
| Architecture rules | AI-assisted `test_architecture.py`, which checks the layer rules (see Architecture). |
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

| Date | Prompt (short) | Problem found | Fix |
|---|---|---|---|
| 2026-11-22 | Fix the Login/Logout feature so that the back button after logout does not show a protected page. | After logging out, the browser back button showed a protected page from its cache. The server was correct. | Pages are sent with `never_cache`, and a small script reloads a page restored from the cache. Tests: `BackForwardCacheTests`. |