# Individual Team Member Contributions

This page describes what each team member actually did in the project. Each claim has evidence (pull request, commit, Wiki page, Trello card, or Discord channel). AI assistants were used for the AI-assisted parts of the project (architecture draft, code, code review); all prompts and responses are saved in `docs/ai-prompts` in the repository.

| Member | Main areas |
|---|---|
| Abdullah Al Zubair | SRS, SDS, Git and team-tool setup, GitHub Wiki, architecture, coding standards, Feature 1 (Register + OTP), Feature 2 (Login, Logout, Reset password) |
| Jannatun Naim | UI design (Figma), Features 3 and 4 |
| Puja Sur | Features 5 and 6 |
| Asiful Islam | Features 7 and 8 |

---

## Abdullah Al Zubair

### Responsibilities
Early project phase (requirements, design, repository and tool setup, Wiki), and two features end to end: Feature 1 (Register + OTP, FR-01) and Feature 2 (Login, Logout, Reset password, FR-02 to FR-04).

### Contributions
1. **Requirements (SRS):** set up the Overleaf SRS project from the template and wrote SRS 1.1-1.3 (Purpose, Audience, Intended Use), 1.5 (Risk Definitions), 2.3-2.5 (Operating Environment, Constraints, Assumptions) and Appendix A (Glossary); co-wrote 2.1-2.2 (User Classes and User Needs) with Puja, and 3.1 (Functional Requirements) and 3.2 (Non-Functional Requirements) with Naim; reviewed and submitted the SRS.
2. **Design (SDS):** drew the UML use case diagram (PlantUML) and DFD level 0; wrote the use case narratives UC-01 to UC-10 and, with Naim, UC-11 to UC-21; drew the state diagrams User Account and Complaint, and with Naim the Notification and OTP state diagrams.
3. **Team tools:** set up the Discord server and the Trello board (57 cards, 530 recorded activities from 8 Oct to 20 Nov 2026), and integrated GitHub and Trello with Discord (29 Oct 2026).
4. **Git and Wiki:** set up the GitHub repository workflow (feature branches, pull requests, peer review, merge commits) and the project Wiki.
5. **Architecture and standards:** proposed the Layered Architecture (Presentation, Application, Storage, with MVC inside Presentation) and the coding standards (PEP 8, PEP 257, flake8, black, pylint); wrote `CLAUDE.md` with the rules for AI coding assistants.
6. **Feature 1 (Register + OTP):** UI wireframes (Figma), AI-assisted implementation in four stages, 97 unit tests, tool checks (flake8, black, pylint), a separate AI review session, manual browser tests, and pull request #6.
7. Feature 2: AI-assisted implementation, unit tests, manual browser tests, a fix for the back-button problem found in them, and PR #7.
8. Reviewed Naim's UI design PR #5 against the SRS, Puja's wireframe PR #9, Naim's Feature 3 and 4 code PR #12, and Naim's UI update PR #14.
9. Source code documentation: Sphinx pages and docstrings for the code, PR #8.
10. Change request CR-03 (member name in the university records): code in PR #10, documents (SRS version 1.2, SDS version 1.3, DFD) in PR #11, and two fixes after the reviewer's comments.
11. Checks on main on 25 November 2026: 243 tests, 100% coverage, and 100% docstring coverage.

### Evidence
- PR #5, #6, #7, #8, #10 and #11 (reviews: #9, #12, #14), AI prompts in docs/ai-prompts/
- AI prompts and responses: `docs/ai-prompts/`
- Wiki pages (SRS, SDS, Architecture, Coding Standards, Unit Testing, Source Code Documentation, AI Usage Log)
- Trello cards and Discord channels (see the Trello and Discord evidence page)

---
## Jannatun Naim
- SRS 1.4 (Product Scope); co-wrote 3.1 (Functional Requirements) and 3.2 (Non-Functional Requirements) with Abdullah.
- Co-wrote use case narratives UC-11 to UC-21 and the Notification and OTP state diagrams with Abdullah.
- UI design for Features 3 and 4 (Submit Complaint; Track, Reopen, Browse) in Figma, pull request #5.

## Puja Sur
### Responsibilities
Two features end to end: Feature 5 (Staff actions: FR-11 Filter complaint list, FR-12 Accept, FR-13 Mark as Resolved, FR-14 View location history, FR-20 Reject) and Feature 6 (Supervisor: FR-15 Overdue escalation, FR-16 Monitor complaints, FR-17 Assign complaint).

### Contributions
1. **Requirements (SRS):** co-wrote SRS 2.1-2.2 (User Classes and User Needs) with Abdullah.
2. **SRS alignment:** synchronised the SRS confirmations and non-functional constraints with the staff and supervisor features (30 Oct 2026).
3. **Use cases:** reviewed and refined the use case narratives and state transitions UC-11 to UC-17 (4 Nov 2026).
4. **UI design:** wireframes for Features 5 and 6 (staff list, complaint actions, supervisor dashboard, assign) in Figma (10 Nov 2026).
5. **Feature 5 and Feature 6:** implementation, tests and review (in progress; update this line when finished).

### Evidence
- [Meeting 2026-10-30 (feature split)](https://github.com/aalzubair/fixit-campus/wiki/Meeting-2026-10-30)
- Wiki pages: [SRS](https://github.com/aalzubair/fixit-campus/wiki/SRS), [SRS Functional Requirements](https://github.com/aalzubair/fixit-campus/wiki/SRS-Functional-Requirements)
- Pull requests for the F5/F6 wireframes and code (to be added)

## Asiful Islam
*To be written by Asif: responsibilities, assigned features, actual contributions, evidence links.*