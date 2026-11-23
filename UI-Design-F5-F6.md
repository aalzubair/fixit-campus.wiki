# UI Design F5 F6

Wireframes by **Puja Sur** for Feature 5 (Staff actions) and Feature 6 (Supervisor).

- **Figma (view only):** https://www.figma.com/design/7rvyD75rzQQeqDnFvZbsOH/Campus-Complaint-UI---F5-Staff---F6-Supervisor--Puja-
- **PNG files in the repo:** `docs/ui-design/F5-*.png` and `docs/ui-design/F6-*.png` (PR #9)
- **Requirements covered:** FR-11, FR-12, FR-13, FR-14, FR-20 (F5) and FR-15, FR-16, FR-17 (F6)

## 1. F5 – Staff actions (FR-11 to 14, FR-20)

**Complaint list**

<img width="1280" alt="F5 Staff Complaint List" src="https://github.com/user-attachments/assets/2ae5cca2-ab70-4631-9eb3-bad160627cd6" />

*Staff complaint list: filter by status, category, location and assignee; Safety Hazard complaints always appear first, Overdue complaints are flagged.*

**Complaint detail and actions**

<img width="1280" alt="F5 Accept Complaint" src="https://github.com/user-attachments/assets/fb651f13-fd6a-496d-b961-d5f8ece9d391" />

*Open complaint: the staff member accepts it, it moves to In Progress and is assigned to them.*

<img width="1280" alt="F5 Accepted Success" src="https://github.com/user-attachments/assets/767621c4-c2fe-417b-a430-b4b0d60794b6" />

*Success message after accepting a complaint.*

<img width="1280" alt="F5 Complaint Detail" src="https://github.com/user-attachments/assets/75811718-7c2a-41e1-a6a0-04649ccae333" />

*In Progress complaint assigned to me: I can mark it as Resolved or reject it.*

<img width="1280" alt="F5 Resolved Success" src="https://github.com/user-attachments/assets/083e5b7e-2df0-4979-8394-d401b90693df" />

*Success message after resolving; the complainant and followers are notified.*

<img width="1280" alt="F5 Not Assigned Error" src="https://github.com/user-attachments/assets/d2fcf614-e92f-4d0c-bb88-a242083bc94d" />

*Error state: the complaint belongs to another staff member, so Resolve and Reject are disabled.*

**Reject**

<img width="1280" alt="F5 Reject Complaint" src="https://github.com/user-attachments/assets/7949ee1b-5a9c-4b41-8646-20a21da0c934" />

*Reject popup: a reason is required and the user is told the complainant will see it.*

<img width="1280" alt="F5 Reject Reason Missing" src="https://github.com/user-attachments/assets/afb34646-1697-43dc-ab29-f61c1ef1be7a" />

*Error state: the reason box is empty, so the complaint cannot be rejected.*

<img width="1280" alt="F5 Rejected Success" src="https://github.com/user-attachments/assets/3452c9a5-4663-4a3e-93ea-9008718d3330" />

*Success message after rejecting; the complaint shows the Rejected status and the reason.*

**Location history**

<img width="1280" alt="F5 Location History" src="https://github.com/user-attachments/assets/f2bbcf25-118d-421c-aebb-51b065c54bf4" />

*All past complaints at one location, including rejected ones, so staff can see what was already checked.*

## 2. F6 – Supervisor (FR-15 to 17)

<img width="1280" alt="F6 Supervisor Dashboard" src="https://github.com/user-attachments/assets/39583568-cc39-4d56-b097-16b345d934b5" />

*Supervisor dashboard: counts of Open, In Progress, Overdue (48h+) and Safety Hazard complaints, filters, Overdue only, and pagination.*

<img width="1280" alt="F6 Overdue Notification" src="https://github.com/user-attachments/assets/30df549e-b04f-4693-a7d0-0a6b830bbea5" />

*Notifications panel: the supervisor is alerted about Safety Hazard and Overdue complaints.*

<img width="1280" alt="F6 Assign Complaint" src="https://github.com/user-attachments/assets/89a5fd74-fd59-433e-8f85-c9a5ac66ee80" />

*Assign popup: the supervisor picks a staff member and sees how many active complaints each one already has.*

<img width="1280" alt="F6 Assign Error" src="https://github.com/user-attachments/assets/1e957de2-0357-405f-bda4-7b3f3b43e398" />

*Error state: no staff member was selected.*

<img width="1280" alt="F6 Reassign Complaint" src="https://github.com/user-attachments/assets/4d34b694-d85b-4b80-81ba-c8f1e3747444" />

*Reassign popup: shows the current assignee; both staff members are notified.*

## 3. Nielsen heuristics evaluation (F5 and F6 designs)

**Method:** manual review of the Figma screens against Nielsen's 10 usability heuristics, done with AI assistance (Claude) and checked by me. Lighthouse and WAVE need a running web page, so they will be run after F5 and F6 are coded. The screens above are the evidence.

| # | Heuristic | Evidence in F5 / F6 screens | Result |
|---|---|---|---|
| 1 | Visibility of system status | Status badges (Open, In Progress, Resolved, Rejected), Overdue and Safety Hazard flags, success messages after Accept, Resolve and Reject, counts on the dashboard. | Good |
| 2 | Match between system and real world | Plain words: "Mark as Resolved", "Reason for rejecting", "Location history", "Assign to". | Good |
| 3 | User control and freedom | Cancel on every popup, "Back to complaints", Reassign lets the supervisor correct a wrong assignment. Gap: no undo after Resolve (N-1). | Minor issue |
| 4 | Consistency and standards | Same top bar, badges, buttons and tables on staff and supervisor screens; Assign and Reassign use the same popup. | Good |
| 5 | Error prevention | Reject needs a reason; Resolve/Reject are disabled when the complaint is not mine; Assign needs a staff member. Gap: no confirmation before Resolve (N-2). | Minor issue |
| 6 | Recognition rather than recall | Visible filter labels, "Assigned to" column, each staff member's active count shown in the Assign list. | Good |
| 7 | Flexibility and efficiency of use | Filters, "Overdue only", pagination. Gap: no bulk assign (N-3). | Minor issue |
| 8 | Aesthetic and minimalist design | One main action per card, clean tables, red only for errors and Safety Hazard. | Good |
| 9 | Help users recognize, diagnose, and recover from errors | Inline red messages: "Please enter a reason", "Please select a staff member", "Only the assigned staff member can resolve or reject this complaint". | Good |
| 10 | Help and documentation | Short hints in the Actions card and under fields. Gap: no separate help page (N-4). | Minor issue |

**Findings**

| ID | Finding | Heuristic | Severity | Status |
|---|---|---|---|---|
| N-1 | No undo after "Mark as Resolved" | User control and freedom | Low | Not fixed (complainant can reopen) |
| N-2 | No confirmation step before Resolve | Error prevention | Low | Not fixed |
| N-3 | Supervisor cannot assign several complaints at once | Flexibility and efficiency | Low | Not fixed |
| N-4 | No help page for staff and supervisors | Help and documentation | Low | Not fixed |

**Fixed during the review (before export):** added the "Assigned to" column and filter, disabled actions when the complaint is not mine, success messages for Accept/Resolve/Reject, a Reassign popup, pagination on the dashboard, and active counts in the Assign list.

**Limits:** done by a team member, not by real users; Lighthouse and WAVE will be added after the pages are implemented.
