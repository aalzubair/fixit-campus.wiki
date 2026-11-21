# Git Usage

All work is done in branches and merged into `main` through pull requests (PRs). `main` is protected.

## 1. Rules we follow
- One branch per task, not per person (for example `feature/F1-register`, `ui/screens`).
- Every PR is reviewed by another member. The reviewer approves, then the author merges and deletes the branch.
- We merge with a merge commit and never rewrite history.
- Commit messages follow `type(scope): summary`, for example `feat(F1): add registration service with OTP rules (Stage 2)`, `fix(F1): ...`, `test(F1): ...`, `docs(ui): ...`.

## 2. Pull requests
<img width="1438" height="590" alt="10-2-pull-requests-closed" src="https://github.com/user-attachments/assets/08372bed-e77c-4b5f-a8e7-a291017c88ec" />
<img width="1431" height="555" alt="10-1-pull-requests-open" src="https://github.com/user-attachments/assets/b2e13fb1-8ccc-4210-a9d7-e086139aff0b" />


| PR | Title | Author | Status |
|---|---|---|---|
| #1 | Add files via upload | aalzubair | Merged (first upload, before the review rule) |
| #2 | CR-02: login checks IUB records (SRS v1.1, SDS v1.2, use case diagram) | aalzubair | Merged, approved |
| #3 | UI: Register, OTP, Login and Reset frames for F1 and F2 | aalzubair | Merged, approved |
| #4 | docs: add architecture diagram and AI prompts | aalzubair | Merged, approved |
| #5 | docs(ui): Add F6 component & status badge | Yeonali | [STATUS] |
| #6 | feat(F1): Register with OTP verification (FR-01) | aalzubair | [STATUS] |

## 3. A review in practice
<img width="1102" height="672" alt="10-3-pr5-review-conversation" src="https://github.com/user-attachments/assets/3ff26ca3-0d37-4a8c-aada-166fcc5fb289" />

On PR #5 the reviewer grouped the comments into A (fix before approval), B (important suggestions) and C (suggestions, not mandatory). The PR also links its Trello card.

## 4. Branches
<img width="1413" height="582" alt="10-4-branches" src="https://github.com/user-attachments/assets/9552b98e-63a6-43ba-aa99-d3237569ca7c" />

`feature/F1-register` (PR #6) and `ui/screens` (PR #5) are active task branches. The `naim` and `puja` branches were created in the first week, before the rule "one branch per task" was agreed on 13 November. They are no longer used.

## 5. Commit history
<img width="1415" height="358" alt="10-5-git-log-graph" src="https://github.com/user-attachments/assets/2fe315ed-21c6-4763-88bf-87f9ece49ff1" />

The F1 code was built in four stages, each stage one commit, followed by a review-fix commit and a documentation commit. PRs #2 and #4 appear as merge commits.

## 6. Branch protection
<img width="459" height="626" alt="10-6-main-ruleset" src="https://github.com/user-attachments/assets/d0d2a99b-c649-457b-a267-167de3e569d9" />

The ruleset `protect-main` is active on `main` and has no bypass users, so even the repository owner cannot skip it. It requires a pull request before merging, blocks force pushes and blocks deletion of `main`. Merge commits are allowed.