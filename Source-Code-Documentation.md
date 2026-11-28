# Source Code Documentation

This page describes the documentation of the code on `main` at tag `v1.0.0` (28 November 2026, features F1 to F5, and the member name change CR-03). Each team member describes the docstrings of their own features on their own page (table in section 7).

## 1. Standard

Our team standard is that every module, class, and function in `src/campus`
has a docstring in Google style. A docstring says what the code does, then
lists **Parameters**, **Returns** and **Raises** where they apply. Docstrings
also record design decisions, for example why `log_in_user` does not use
`transaction.atomic()`.

## 2. Tool: Sphinx

Sphinx reads the docstrings and builds HTML pages.

| Part | Use |
|---|---|
| `sphinx.ext.autodoc` | takes the text from the docstrings |
| `sphinx.ext.napoleon` | understands the Google style sections |
| `sphinx.ext.viewcode` | adds a [source] link to each item |

The Sphinx project is in `docs/sphinx/` (pull request #8). The generated
`build/` folder is not committed because it can be rebuilt at any time. A built copy of the HTML is kept in `docs/sphinx-html/` (pull request #19). GitHub shows HTML files as source, so download it and open `index.html` in a browser.

<img width="879" alt="12-1-sphinx-index" src="https://github.com/user-attachments/assets/465a476c-414d-4d1b-b550-6ff244c0a932" />

## 3. Coverage

We measured docstring coverage with `interrogate`:

    interrogate -v --exclude src/campus/migrations src/campus

Result on `main` at tag `v1.0.0` (28 November 2026): 747 of 747 modules, classes and functions have a docstring (100%). The figure includes the test files.

<img width="1041" height="420" alt="Screenshot 2026-11-28 at 8 18 29 pm" src="https://github.com/user-attachments/assets/8a693326-b5da-46f4-9b0a-857724225e95" />

## 4. How to rebuild

    pip install -r requirements.txt
    sphinx-build -b html docs/sphinx/source docs/sphinx/build/html

Open `docs/sphinx/build/html/index.html`.

## 5. AI assistance

The assessment sheet marks this item as AI-assisted. We used an AI coding
assistant (Claude Code) to help write the code and its docstrings. The
instructions we gave it are in `CLAUDE.md`, and the prompts we used are
saved in `docs/ai-prompts/`.

The team standard applies to every author. How each author checked the result is on their own page.

## 6. Limits

- `interrogate` checks that a docstring exists, not that it is good. Quality
  was checked by reading the generated pages.
- Private functions (names starting with `_`) are not shown by Sphinx by
  default.
- Only merged code is documented (F1 to F5). F6 to F8 are not in version v1.0.0.

## 7. Documentation by team member

| Owner | Page | Features |
|---|---|---|
| Abdullah Al Zubair | [[F1 F2 Source Code Documentation (Abdullah Al Zubair)]] | F1 Register + OTP, F2 Login, Logout, Reset password |
| Jannatun Naim | [[F3 F4 Source Code Documentation (Jannatun Naim)]] | F3 Submit complaint, F4 Track, Reopen, Browse |
| Puja Sur | [[F5 F6 Source Code Documentation (Puja Sur)]] | F5 Staff actions (documented in the Sphinx output); F6 Supervisor (not coded, nothing to document) |
| Asiful Islam | No page (F7 and F8 are not in version v1.0.0) | F7 Reports, F8 Notifications |