# Git Usage

All work is done in branches and merged into `main` through pull requests (PRs). `main` is protected.

## 1. Rules we follow
- One branch per task, not per person (for example, `feature/F1-register`, `ui/screens`).
- Every PR is reviewed by another member. The reviewer approves, then the author merges and deletes the branch.
- We merge with a merge commit and never rewrite history.
- Commit messages follow `type(scope): summary`, for example `feat(F1): add registration service with OTP rules (Stage 2)`, `fix(F1): ...`, `test(F1): ...`, `docs(ui): ...`.

## 2. Pull requests

<img width="1013" height="453" alt="10-1-pr-closed-merged" src="https://github.com/user-attachments/assets/5e7fb300-727e-4e7e-ab4b-0eaa63335111" />
<img width="1431" height="555" alt="10-1-pull-requests-open" src="https://github.com/user-attachments/assets/b2e13fb1-8ccc-4210-a9d7-e086139aff0b" />


| # | Pull request title | Author | Status |
|---|---|---|---|
| #1 | Add files via upload | aalzubair | Merged (no review, see note) |
| #2 | CR-02: login checks IUB records (SRS v1.1, SDS v1.2, use case diagram) | aalzubair | Merged |
| #3 | UI: Register, OTP, Login and Reset frames for F1 and F2 | aalzubair | Merged |
| #4 | docs: add architecture diagram and AI prompts | aalzubair | Merged |
| #5 | docs(ui):Add F3,F4 component & status badge. | Yeonali | Merged |
| #6 | feat(F1): Register with OTP verification (FR-01) | aalzubair | Merged |
| #7 | feat(F2): Login, logout and password reset (FR-02, FR-03, FR-04) | aalzubair | Merged |
| #8 | docs(sphinx): add Sphinx source documentation setup | aalzubair | Merged |
| #10 | feat(records): add the member name to the university records | aalzubair | Merged |
| #11 | docs(cr-03): add the member name to the SRS, SDS and DFD | aalzubair | Merged |

Note on PR #1: This pull request was merged without a review. It added our
initial project files by upload: the SRS and SDS documents, the PlantUML
(.puml) diagrams, and related files. We did this by mistake, before we
followed the review rule, and we informed the instructor. Every pull request
after #1 (#2 to #7) was reviewed and approved before merge.

## 3. A review in practice

<img width="616" height="661" alt="10-3-pr5-review-conversation" src="https://github.com/user-attachments/assets/fabb12da-9a07-4372-8ce1-905eb6460147" />

On PR #5, the reviewer grouped the comments into A (fix before approval), B (important suggestions), and C (suggestions, not mandatory). The PR also links its Trello card.

## 4. Branches

<img width="851" height="265" alt="10-4-branches" src="https://github.com/user-attachments/assets/173aa2f6-18da-40a5-ae2c-2d27c66e05a3" />

Branches (as of 23 November 2026)
| Branch | Owner | Status |
|---|---|---|
| main | team | Protected. Changes reach it only through a reviewed pull request. |
| feature/F3-Submit-Complaint,F4-Track/Reopen/Browse | Jannatun Naim | Active task branch for F3 and F4. |
| puja | Puja Sur | Created in the first week, before the rule "one branch per task"
  was agreed on 13 November. It still has one commit that isn't on main. |

Our own task branches feature/F1-register (PR #6), feature/F2-login (PR #7)
and ui/screens (PR #5) were deleted after their pull requests were merged.

## 5. Commit history

<img width="903" height="417" alt="10-4-git-log-graph" src="https://github.com/user-attachments/assets/ed79a783-83f4-4c1c-a110-b23f8ab648f3" />

The F1 code was built in four stages, each stage one commit, followed by a review-fix commit and a documentation commit. PRs #2 and #4 appear as merge commits.

## 6. Branch protection

<img width="459" height="626" alt="10-6-main-ruleset" src="https://github.com/user-attachments/assets/d0d2a99b-c649-457b-a267-167de3e569d9" />

The `protect-main` ruleset is active for everyone, with no one on the bypass list. A change can reach `main` only through a pull request that has 1 approval. It also blocks force pushes and deleting `main`.