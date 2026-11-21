# Trello and Discord Evidence

We plan and track work in **Trello**, talk in **Discord**, and keep code in **GitHub**. Zapier and the GitHub app post Trello and GitHub activity into Discord, so the whole team sees every change in one place.

## 1. Discord server and channels
<img width="1374" height="626" alt="3-1-discord-channels-and-team-chat" src="https://github.com/user-attachments/assets/14d98835-869b-4cce-a735-8bb2bb911f53" />

The "FixIt Campus" server has one channel per kind of work: `srs`, `uml-diagrams`, `use-case-narratives`, `dfd`, `ui-design`, `code`, `pr-review`, `sprint-planning` and `meeting-notes`. The `trello` and `git-github` channels receive automatic updates.

## 2. Team discussion
[IMAGE 1, same screenshot]

On 13 to 15 November, the team agreed on the review rule: one branch per task, the reviewer approves, and the author merges and deletes the branch. Members confirmed the rule in the channel and asked about naming.

## 3. Trello updates in Discord
<img width="1369" height="610" alt="3-2-discord-trello-channel" src="https://github.com/user-attachments/assets/0d9a82bc-bd3e-4afd-89f6-607a3c6c147c" />

Each message shows the card, the list it moved to, and who moved it. For example, "F1: Register + OTP (code)" moved to In Review, and "F2: Login/Logout/Reset password (code)" moved to In Progress.

## 4. Zapier connection (Trello to Discord)
<img width="1422" height="666" alt="3-4-zapier-zap-history" src="https://github.com/user-attachments/assets/78917e9d-9de8-4a09-9ae1-61c9fa4708f7" />

A Zap with the trigger "New Trello activity" posts to the `trello` channel. The history (23 Oct to 21 Nov 2026) shows the runs as Successful.

## 5. GitHub updates in Discord
<img width="1368" height="611" alt="3-3-discord-github-channel" src="https://github.com/user-attachments/assets/ec40d6a3-69ce-47dc-9d44-2403e0147269" />

New commits and pull request comments appear automatically. The screenshot shows the review comment on pull request #5 and new commits.

## 6. Trello board
<img width="1434" height="656" alt="3-5-trello-board" src="https://github.com/user-attachments/assets/43d4ed3c-8bd6-44f1-989e-508a2e46d428" />

The board has five lists: Backlog, Sprint To Do, In Progress, In Review, and Done. On 21 November 2026, it had 0, 9, 2, 5, and 32 cards. Cards are named by feature (F1 to F6) and type (US, UI, Code, Test, Review). Cards carry members, GitHub pull request links, and a "merged" badge.