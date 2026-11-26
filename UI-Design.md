<html><head></head><body><h1>UI Design</h1>
<p>This page holds what is <strong>common</strong> to all screens. Each team member documents their own wireframes, implemented screens and checks on their own page (table in section 3).</p>
<h2>1. Interface analysis</h2>
<p>Based on the course lecture on user interface design (users, tasks, content, environment) and our SRS.</p>

Aspect | Our system
-- | --
Users | IUB students, faculty members, administrators (report problems), maintenance staff, and supervisors (handle them). Everyone signs in with an IUB ID.
Tasks | Register with OTP, log in and log out, reset a password; submit, track, reopen and browse complaints; staff accept, resolve and reject complaints; supervisors monitor, assign and reassign; reports; notifications.
Content | Short forms with labelled fields, hints under fields, clear messages, complaint lists with status badges, complaint detail pages.
Environment | A web browser on desktop, tablet, or phone (latest two versions of Chrome, Edge, Firefox, Safari). No app to install.


<p>Each owner page has: wireframes, implemented screens, and a check of the design (Nielsen heuristics or design versus implementation).</p></body></html># UI Design

This page holds what is **common** to all screens. Each team member documents their own wireframes, implemented screens and checks on their own page (table in section 3).

## 1. Interface analysis

Based on the course lecture on user interface design (users, tasks, content, environment) and our SRS.

| Aspect | Our system |
|---|---|
| Users | IUB students, faculty members, administrators (report problems), maintenance staff, and supervisors (handle them). Everyone signs in with an IUB ID. |
| Tasks | Register with OTP, log in and log out, reset a password; submit, track, reopen and browse complaints; staff accept, resolve and reject complaints; supervisors monitor, assign and reassign; reports; notifications. |
| Content | Short forms with labelled fields, hints under fields, clear messages, complaint lists with status badges, complaint detail pages. |
| Environment | A web browser on desktop, tablet, or phone (latest two versions of Chrome, Edge, Firefox, Safari). No app to install. |

## 2. Common design rules

- Screens were designed in **Figma before coding**. Each flow has its normal screen and its error screens.
- **06 Components** (made by Jannatun Naim) is the team reference for the navbar, buttons and status badges. All pages follow it, so the screens look the same.
- Error messages use the wording of the SRS confirmations.
- Brand top-left, actions top-right; "Step X of 2" above the title in two-step flows.
- Layout fits narrow screens (checked on the login page in the Chrome device toolbar, iPhone 12 Pro).
- Tools: Figma (wireframes), Google Lighthouse, WAVE, Chrome device toolbar. Audit results: [[Nielsen's Usability Heuristics]](Nielsen-Heuristics).

## 3. Pages by team member

| Page | Owner | Features |
|---|---|---|
| [[UI Design F1 F2]](UI-Design-F1-F2) | Abdullah Al Zubair | F1 Register + OTP (FR-01); F2 Login, Logout, Reset password (FR-02 to FR-04) |
| [[UI Design F3 F4]](UI-Design-F3-F4) | Jannatun Naim | F3 Submit complaint (FR-06 to FR-08); F4 Track, Reopen, Browse (FR-09, FR-10, FR-21) |
| [[UI Design F5 F6]](UI-Design-F5-F6) | Puja Sur | F5 Staff actions (FR-11, FR-12, FR-13, FR-20); F6 Supervisor (FR-14 to FR-17) |
| [[UI Design F7 F8]](UI-Design-F7-F8) | Asiful Islam | F7 Reports (FR-18, FR-19); F8 Notifications (FR-05) |

Each owner page has: wireframes, implemented screens, and a check of the design (Nielsen heuristics or design versus implementation).