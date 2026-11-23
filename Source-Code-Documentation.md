# Source Code Documentation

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
`build/` folder is not committed because it can be rebuilt at any time.

<img width="879" height="652" alt="12-1-sphinx-index" src="https://github.com/user-attachments/assets/465a476c-414d-4d1b-b550-6ff244c0a932" />

## 3. Quality example

The page for `log_in_user` shows the description, the Parameters, the
Returns and the Raises sections.

<img width="604" height="571" alt="12-2-sphinx-log-in-user" src="https://github.com/user-attachments/assets/c8c32522-eef4-4722-84de-9034b27e8118" />

## 4. Coverage

We measured docstring coverage with `interrogate`:

    interrogate -v --exclude src/campus/migrations src/campus

Result on `main` on 23 November 2026: 407 of 407 modules, classes and
functions have a docstring (100%). This figure covers the code that was on
`main` on that date (features F1 and F2).

<img width="886" height="387" alt="12-3-interrogate-100" src="https://github.com/user-attachments/assets/663239b6-9e2e-4219-a623-2412408259b7" />

## 5. How to rebuild

    pip install -r requirements.txt
    sphinx-build -b html docs/sphinx/source docs/sphinx/build/html

Open `docs/sphinx/build/html/index.html`.

## 6. AI assistance

The assessment sheet marks this item as AI-assisted. We used an AI coding
assistant (Claude Code) to help write the code and its docstrings. The
instructions we gave it are in `CLAUDE.md`, and the prompts we used are
saved in `docs/ai-prompts/`.

The team standard applies to every author. For the code that was on `main`
on 23 November 2026 (features F1 and F2, written by Abdullah Al Zubair), the author
skimmed the docstrings and checked the result by running the 224 tests and
building the Sphinx pages. The docstrings were not reviewed line by line.

## 7. Limits

- `interrogate` checks that a docstring exists, not that it is good. Quality
  was checked by reading the generated pages.
- Private functions (names starting with `_`) are not shown by Sphinx by
  default.
- Only the code written so far is documented. New code from other features
  must follow the same standard.