# Git Usage

All work is done in branches and merged into `main` through pull requests (PRs). `main` is protected.

## 1. Rules we follow
- One branch per task, not per person (for example, `feature/F1-register`, `ui/screens`).
- Every PR is reviewed by another member. The reviewer approves, then the author merges and deletes the branch. The only exception is PR #1 (see section 2).
- We merge with a merge commit and never rewrite history. Two early pull requests (#6 and #7) were squash-merged before we fixed this setting.
- Commit messages should follow the Conventional Commits format `type(scope): summary`, for example `feat(F1): add registration service with OTP rules (Stage 2)`. Section 7 shows how well we followed it.

## 2. Pull requests

<img width="477" height="499" alt="Screenshot 2026-11-28 at 6 43 12 pm" src="https://github.com/user-attachments/assets/5e9ce5f1-224f-4a93-9c0f-17d0802ae440" />

_Closed pull requests (as of 28 November 2026): 19 in total, 17 merged and 2 closed without merging_

| # | Pull request title | Author | Status |
|---|---|---|---|
| #1 | Add files via upload | aalzubair | Merged (no review, see note) |
| #2 | CR-02: login checks IUB records (SRS v1.1, SDS v1.2, use case diagram) | aalzubair | Merged |
| #3 | UI: Register, OTP, Login and Reset frames for F1 and F2 | aalzubair | Merged |
| #4 | docs: add architecture diagram and AI prompts | aalzubair | Merged |
| #5 | docs(ui):Add F3,F4 component & status badge. | Yeonali | Merged |
| #6 | feat(F1): Register with OTP verification (FR-01) | aalzubair | Merged (squash) |
| #7 | feat(F2): Login, logout and password reset (FR-02, FR-03, FR-04) | aalzubair | Merged (squash) |
| #8 | docs(sphinx): add Sphinx source documentation setup | aalzubair | Merged |
| #9 | docs(ui): F5 Staff and F6 Supervisor UI screens | pujasur | Merged |
| #10 | feat(records): add the member name to the university records | aalzubair | Merged |
| #11 | docs(cr-03): add the member name to the SRS, SDS and DFD | aalzubair | Merged |
| #12 | Implement F3 and F4 complaint features | Yeonali | Closed, not merged (changes requested; replaced by #16) |
| #13 | feat(F5): Staff actions - filter, accept, resolve, location history, reject (FR-11 to 14, FR-20) | pujasur | Closed, not merged (replaced by #17) |
| #14 | UI/screens | Yeonali | Merged |
| #15 | test(architecture): restrict urls to views and constants as in CLAUDE.md | aalzubair | Merged |
| #16 | Feature/f3 f4 rebased | Yeonali | Merged |
| #17 | feat(F5): Staff actions - filter, accept, resolve, location history, reject (FR-11 to FR-14, FR-20) | pujasur | Merged |
| #18 | docs: add README with features, setup and project links | aalzubair | Merged |
| #19 | docs(sphinx): add generated HTML documentation | aalzubair | Merged |

GitHub names: aalzubair is Abdullah Al Zubair, Yeonali is Jannatun Naim, pujasur is Puja Sur.

Note on PR #1: This pull request was merged without a review. It added our initial project files by upload: the SRS and SDS documents, the PlantUML (.puml) diagrams, and related files. We did this by mistake, before we followed the review rule, and we informed the instructor. Every merged pull request after #1 has an approval. We checked this with the GitHub search `is:pr is:merged -review:approved`, which returns only #1.

## 3. A review in practice

<img width="616" height="661" alt="10-3-pr5-review-conversation" src="https://github.com/user-attachments/assets/fabb12da-9a07-4372-8ce1-905eb6460147" />

On PR #5, the reviewer grouped the comments into A (fix before approval), B (important suggestions), and C (suggestions, not mandatory). The PR also links its Trello card.

## 4. Branches

<img width="982" height="183" alt="Screenshot 2026-11-28 at 6 43 28 pm" src="https://github.com/user-attachments/assets/f915cffa-1d14-4dc1-8295-b1d7d24da4c6" />

_Branches (as of 28 November 2026)_

| Branch | Owner | Status |
|---|---|---|
| main | team | Protected. Changes reach it only through a pull request with an approval. |

`main` is the only branch left. Every task branch was deleted after its pull request was merged, for example `feature/F1-register` (PR #6), `feature/F2-login` (PR #7), `ui/screens` (PR #5 and #14), `feature/F3-F4-rebased` (PR #16) and `feature/F5-staff-actions` (PR #17). The branches of the two pull requests closed without merging (#12 and #13) are also gone.

## 5. Commit history

<img width="903" height="417" alt="10-4-git-log-graph" src="https://github.com/user-attachments/assets/ed79a783-83f4-4c1c-a110-b23f8ab648f3" />

_Example from F1 (as of 23 November 2026)_

The F1 code was built in four stages, each stage one commit, followed by a review-fix commit and a documentation commit. PRs #2 and #4 appear as merge commits.

## 6. Branch protection

<img width="459" height="626" alt="10-6-main-ruleset" src="https://github.com/user-attachments/assets/d0d2a99b-c649-457b-a267-167de3e569d9" />

The `protect-main` ruleset is active for everyone, with no one on the bypass list. A change can reach `main` only through a pull request that has 1 approval. It also blocks force pushes and deleting `main`.

## 7. Conventional Commits check

We checked the history of `main` at tag `v1.0.0` (commit `e70d5ec`) on 28 November 2026. Merge commits are not counted.

| Commits | Total | Follow the format |
|---|---|---|
| All non-merge commits | 92 | 36 |
| Commits that change Python files | 17 | 16 |

The commits that do not follow the format are early setup commits, some documentation commits (for example `docs(ui):Add ...` without a space, and "Delete ..." commits made on the GitHub website), and one code commit ("Fix navbar user name and manage.py permission").

To repeat the check, run these commands in a clone:

    git log --no-merges --format=%s | wc -l
    git log --no-merges --format=%s | grep -Ec '^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([^)]+\))?!?: [^ ]'
    git log --no-merges --format=%s -- '*.py' | wc -l
    git log --no-merges --format=%s -- '*.py' | grep -Ec '^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([^)]+\))?!?: [^ ]'

## 8. Submitted version

The submitted version is the annotated tag `v1.0.0`, which points to commit `e70d5ec` on `main`. To check it, run `git rev-list -n 1 v1.0.0` in a clone. Changes to the Wiki are not part of the tag, because the Wiki is a separate repository.