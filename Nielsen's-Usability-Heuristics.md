# Nielsen Heuristics Evaluation
 
This page holds the **method** that all team members use. Each member evaluates their own features on their own page. Findings are not merged here, so every finding stays next to its screens.
 
## 1. Method (same for every member)
 
| Method | Tool | What it checks |
|---|---|---|
| Manual review | Nielsen's 10 usability heuristics | Usability of each screen, by hand |
| Automated audit | Google Lighthouse (Chrome DevTools) | Accessibility and best practices, on a running page |
| Automated audit | WAVE (WebAIM browser extension) | Accessibility errors, alerts, structure, on a running page |
 
Each member's page has: a table with the 10 heuristics (evidence in the screens and a result: Good, Minor issue, Major issue), a findings table (ID, finding, heuristic, severity, status), and limits. Wireframes are reviewed manually; Lighthouse and WAVE need a running page, so they are run on implemented screens.
 
The 10 heuristics: (1) Visibility of system status, (2) Match between system and real world, (3) User control and freedom, (4) Consistency and standards, (5) Error prevention, (6) Recognition rather than recall, (7) Flexibility and efficiency of use, (8) Aesthetic and minimalist design, (9) Help users recognize, diagnose, and recover from errors, (10) Help and documentation.
 
## 2. Evaluations by team member
 
| Owner | Page | Features | Evaluated | Status |
|---|---|---|---|---|
| Abdullah Al Zubair | [[F1 F2 Nielsen (Abdullah Al Zubair)]] | F1 Register + OTP, F2 Login, Logout, Reset | Implemented pages: manual, Lighthouse, WAVE | Done (findings F-1 to F-6) |
| Jannatun Naim | [[F3 F4 Nielsen (Jannatun Naim)]] | F3 Submit complaint, F4 Track, Reopen, Browse | Implemented pages: manual, Lighthouse, WAVE| Done |
| Puja Sur | [[F5 F6 Nielsen (Puja Sur)]] | F5 Staff actions, F6 Supervisor | Figma screens: manual (Lighthouse and WAVE after coding) | Done for wireframes (findings N-1 to N-4) |
| Asiful Islam | [[F7 F8 Nielsen (Asiful Islam)]] | F7 Reports, F8 Notifications | To be added | Open |
 
## 3. Shared limits
 
- Evaluations are done by team members, not by real users, so they can miss problems that real users would find.
- Manual review of wireframes checks the design, not the running system.
 