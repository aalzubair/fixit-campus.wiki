# Individual Team Member Contributions

This page describes what each team member actually did in the project. Each claim has evidence (pull request, commit, Wiki page, Trello card, or Discord channel). AI assistants were used for the AI-assisted parts of the project (architecture draft, code, code review); all prompts and responses are saved in `docs/ai-prompts` in the repository.

| Member | Main areas |
|---|---|
| Abdullah Al Zubair | Parts of the SRS and SDS (see below), Git and team-tool setup, GitHub Wiki, architecture, coding standards, Feature 1 (Register + OTP) and Feature 2 (Login, Logout, Reset password), each with its own Figma wireframes |
| Jannatun Naim | Parts of the SRS and SDS (see below), Features 3 and 4 with their Figma designs, shared UI components (Figma) |
| Puja Sur | Part of SRS 2 (see below), Feature 5 (code), Feature 6 (UI design only) |
| Asiful Islam | Features 7 and 8 (not in version v1.0.0) |

---

## Abdullah Al Zubair

### Responsibilities
Early project phase (requirements, design, repository and tool setup, Wiki), and two features end to end: Feature 1 (Register + OTP, FR-01) and Feature 2 (Login, Logout, Reset password, FR-02 to FR-04).

### Contributions
1. **Requirements (SRS):** set up the Overleaf SRS project from the template and wrote SRS 1.1-1.3 (Purpose, Audience, Intended Use), 1.5 (Risk Definitions), 2.3-2.5 (Operating Environment, Constraints, Assumptions) and Appendix A (Glossary); co-wrote 2.1-2.2 (User Classes and User Needs) with Puja, and 3.1 (Functional Requirements) and 3.2 (Non-Functional Requirements) with Jannatun; reviewed and submitted the SRS.
2. **Design (SDS):** drew the UML use case diagram (PlantUML) and DFD level 0; wrote the use case narratives UC-01 to UC-10 and, with Jannatun, UC-11 to UC-21; drew the state diagrams User Account and Complaint, and with Jannatun the Notification and OTP state diagrams.
3. **Team tools:** set up the Discord server and the Trello board, and connected GitHub and Trello to Discord (Zapier and the GitHub app; see the Trello and Discord evidence page).
4. **Git and Wiki:** set up the GitHub repository workflow (feature branches, pull requests, peer review, merge commits) and the project Wiki.
5. **Architecture and standards:** proposed the Layered Architecture (Presentation, Application, Storage, with MVC inside Presentation) and the coding standards (PEP 8, PEP 257, flake8, black, pylint); wrote `CLAUDE.md` with the rules for AI coding assistants.
6. **Feature 1 (Register + OTP):** UI wireframes (Figma), AI-assisted implementation in four stages, 97 unit tests, tool checks (flake8, black, pylint), a separate AI review session, manual browser tests, and pull request #6.
7. Feature 2: Figma wireframes, AI-assisted implementation, unit tests, manual browser tests, a fix for the back-button problem found in them, and PR #7.
8. Reviewed Jannatun's UI design PR #5 against the SRS, Puja's wireframe PR #9, Jannatun's Feature 3 and 4 code PR #12, and Jannatun's UI update PR #14.
9. Source code documentation: Sphinx pages and docstrings for the code, PR #8.
10. Change request CR-03 (member name in the university records): code in PR #10, documents (SRS version 1.2, SDS version 1.3, DFD) in PR #11, and two fixes after the reviewer's comments.
11. Checks on `main` at tag `v1.0.0` (28 November 2026): 425 tests, 100% coverage, and 100% docstring coverage.
12. Later pull requests: #15 (architecture test: `urls` may import only views and constants), #18 (README) and #19 (generated Sphinx HTML).
13. **Project report:** wrote the project report, which summarises each Wiki page and links to it.

### Evidence
- PR #6, #7, #8, #10, #11, #15, #18 and #19 (reviews: #5, #9, #12, #14), AI prompts in docs/ai-prompts/
- AI prompts and responses: `docs/ai-prompts/`
- Wiki pages (SRS, SDS, Architecture, Coding Standards, Unit Testing, Source Code Documentation, AI Usage Log)
- Wiki pages for F1 and F2: [[F1 F2 (Abdullah Al Zubair)]], [[F1 F2 Nielsen (Abdullah Al Zubair)]], [[F1 F2 Code Review (Abdullah Al Zubair)]], [[F1 F2 Unit Testing (Abdullah Al Zubair)]], [[F1 F2 Source Code Documentation (Abdullah Al Zubair)]]
- The project report (Overleaf project and printed copy)
- Trello cards and Discord channels (see the Trello and Discord evidence page)

---
## Jannatun Naim
- SRS 1.4 (Product Scope); co-wrote 3.1 (Functional Requirements) and 3.2 (Non-Functional Requirements) with Abdullah.
- Co-wrote use case narratives UC-11 to UC-21 and the Notification and OTP state diagrams with Abdullah.
- UI design for Features 3 and 4 (Submit Complaint; Track, Reopen, Browse) in Figma, and the shared components and status badges (screen 06 Components) that all pages follow, in pull request #5, and a UI update in pull request #14.
- Features 3 and 4 code (AI-assisted): pull request #12 was closed after review (changes requested) and replaced by pull request #16, which was merged. The features added 128 tests.
- Wiki pages for F3 and F4: [[F3 F4 (Jannatun Naim)]], [[F3 F4 Nielsen (Jannatun Naim)]], [[F3 F4 Code Review (Jannatun Naim)]], [[F3 F4 Unit Testing (Jannatun Naim)]], [[F3 F4 Source Code Documentation (Jannatun Naim)]]

## Puja Sur
### Responsibilities
Two features end to end: Feature 5 (Staff actions: FR-11 Filter complaint list, FR-12 Accept, FR-13 Mark as Resolved, FR-14 View location history, FR-20 Reject) and Feature 6 (Supervisor: FR-15 Overdue escalation, FR-16 Monitor complaints, FR-17 Assign complaint).

### Contributions
1. **Requirements (SRS):** co-wrote SRS 2.1-2.2 (User Classes and User Needs) with Abdullah.
2. **UI design:** wireframes for Features 5 and 6 (staff list, complaint actions, supervisor dashboard, assign) in Figma, based on the requirements FR-11 to FR-17 and FR-20 and the matching use cases UC-11 to UC-17, and reviewed against the SRS in pull request #9. At the 23 November meeting she agreed to share her Figma styles with Jannatun, so that both UI designs are consistent.
3. **Feature 5 (Staff actions):** implementation and tests, merged in pull request #17 (pull request #13 was closed and replaced by #17). **Feature 6 (Supervisor):** UI screens only; it was not coded for version v1.0.0.

### Evidence
- [Meeting 2026-10-30 (feature split)](https://github.com/aalzubair/fixit-campus/wiki/Meeting-2026-10-30) and [Meeting 2026-11-23 (consistent UI designs)](https://github.com/aalzubair/fixit-campus/wiki/Meeting-2026-11-23)
- Wiki pages: [SRS](https://github.com/aalzubair/fixit-campus/wiki/SRS), [SRS Functional Requirements](https://github.com/aalzubair/fixit-campus/wiki/SRS-Functional-Requirements), [SDS](https://github.com/aalzubair/fixit-campus/wiki/SDS)
- Pull requests: [#9 (UI screens F5 and F6)](https://github.com/aalzubair/fixit-campus/pull/9), [#17 (F5 code)](https://github.com/aalzubair/fixit-campus/pull/17); [#13](https://github.com/aalzubair/fixit-campus/pull/13) was closed and replaced by #17
- Wiki pages: [[F5 F6 (Puja Sur)]], [[F5 F6 Unit Testing (Puja Sur)]], [[F5 F6 Code Review (Puja Sur)]], [[F5 F6 Source Code Documentation (Puja Sur)]]

## Asiful Islam
Features 7 (Reports) and 8 (Notifications) were assigned to Asiful. They are not part of version v1.0.0, so no contributions are recorded here.