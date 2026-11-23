# Coding Standards

These rules apply to all code in FixIt Campus (the Campus Complaint & Maintenance System, written in Python and Django). Every team member follows them, and AI-generated code must follow them too.

## 1. Style

- Follow **PEP 8**. Check with `flake8` and format with `black`.

## 2. Documentation in code

- Follow **PEP 257**: every module, class, and function has a docstring.
- The first line of a docstring is a short summary of what the code does.
- Every function has type hints (parameters and return value).

## 3. Naming

- `snake_case` for functions and variables, `PascalCase` for classes, `UPPER_CASE` for constants.
- Names must describe their purpose (for example `otp_expiry_minutes`, not `t`).

## 4. Clean code

- No magic numbers. Use named constants, and every constant must be used.
- No unused imports, variables or function parameters.
- No duplicated code (DRY). Repeated logic goes into one function.

## 5. Architecture

- We follow the MVC idea. Django implements it as MVT:

| MVC | Django | File |
|---|---|---|
| Model | Model | models.py |
| Controller | View | views.py |
| View | Template | templates/*.html |

- CQRS and ECB are not used (too heavy for this project).
- The layer rules (which file may import which) are in the [[Architecture]] page.

## 6. Code review

- Run **Pylint** (with `pylint-django`), **flake8** and `black --check` before opening a pull request.
- Every pull request is reviewed by one teammate using this checklist: Design, Functionality, Complexity, Tests, Naming, Comments, Documentation.
- Review comments are written as questions, for example: "I do not understand this name, can you explain?"
- Results are recorded on the [[Code Review]] page.

## 7. Tools and results

| Rule | Checked by |
|---|---|
| PEP 8, line length 88 | flake8 |
| Formatting | black --check |
| Docstring on every module, class and function | interrogate (100%) |
| Naming style, unused imports, variables and parameters | pylint, flake8 |
| Layer import rules | test_architecture.py (see [[Architecture]]) |
| Magic numbers, meaningful names, DRY, type hints, comments | code review |

Settings: flake8 and black use line length 88 and skip `migrations`; pylint uses the `pylint_django` plugin (files `.flake8` and `pyproject.toml`).

On 23 Nov 2026, after the Register and Login/Logout/Reset password features were merged, all three tools found no problems:

<img width="992" height="135" alt="07-1-lint-checks" src="https://github.com/user-attachments/assets/775deb72-aaf2-44fd-b28c-5e2816ba263b" />

| Tool | Result |
|---|---|
| flake8 | no messages |
| black --check | 31 files unchanged |
| pylint | 10.00/10 |

Limit: the tools check style and common code smells, not meaning. A score of 10/10 cannot tell whether a name is meaningful, whether logic is duplicated in a different form, or whether a message matches the SRS. Those rules are checked by people in the code review (see [[Code Review]]).

## 8. Tests

- Each Given-When-Then confirmation in the [[SRS Functional Requirements]] becomes at least one test.

## 9. Git

- Code goes on its own branch, named `feature/F1-register`.
- A pull request describes the change and ends with `Closes #n`.
- No direct push to `main` for code.
- Documentation is kept in this Wiki.

## 10. AI-assisted coding

- Every prompt includes the standards on this page.
- AI-generated code is checked with Pylint and flake8, then reviewed in a second chat and in the pull request.
- Prompts, bugs found and fixes are logged on the [[AI Usage Log]] page.