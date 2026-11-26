## Nielsen heuristics evaluation (F5 and F6 designs)

**Method:** manual review of the Figma screens against Nielsen's 10 usability heuristics, done with AI assistance (Claude) and checked by me. Lighthouse and WAVE need a running web page, so they will be run after F5 and F6 are coded. The screens above are the evidence.

| # | Heuristic | Evidence in F5 / F6 screens | Result |
|---|---|---|---|
| 1 | Visibility of system status | Status badges (Open, In Progress, Resolved, Rejected), Overdue and Safety Hazard flags, success messages after Accept, Resolve and Reject, counts on the dashboard. | Good |
| 2 | Match between system and real world | Plain words: "Mark as Resolved", "Reason for rejecting", "Location history", "Assign to". | Good |
| 3 | User control and freedom | Cancel on every popup, "Back to complaints", Reassign lets the supervisor correct a wrong assignment. Gap: no undo after Resolve (N-1). | Minor issue |
| 4 | Consistency and standards | Same navbar, badges and buttons as 06 Components; error messages use the SRS wording; Assign and Reassign share one popup. | Good |
| 5 | Error prevention | Reject needs a reason; Assign needs a staff member; the current assignee cannot be picked again in Reassign. Gap: no confirmation before Resolve (N-2). | Minor issue |
| 6 | Recognition rather than recall | Visible filter labels, "Assigned to" column, each staff member's active count in the Assign list. | Good |
| 7 | Flexibility and efficiency of use | Filters, "Overdue only", Rejected filter, pagination. Gap: no bulk assign (N-3). | Minor issue |
| 8 | Aesthetic and minimalist design | One main action per card, clean tables, red only for errors, Rejected and Safety Hazard. | Good |
| 9 | Help users recognize, diagnose, and recover from errors | Inline red messages: "Please enter a reason", "Please select a staff member", the SRS messages for resolve and reject, and "No complaints match your filters." | Good |
| 10 | Help and documentation | Short hints in the Actions card and under fields. Gap: no separate help page (N-4). | Minor issue |

**Findings**

| ID | Finding | Heuristic | Severity | Status |
|---|---|---|---|---|
| N-1 | No undo after "Mark as Resolved" | User control and freedom | Low | Not fixed (the complainant can reopen) |
| N-2 | No confirmation step before Resolve | Error prevention | Low | Not fixed |
| N-3 | Supervisor cannot assign several complaints at once | Flexibility and efficiency | Low | Not fixed |
| N-4 | No help page for staff and supervisors | Help and documentation | Low | Not fixed |

**Changed after the PR #9 review:** SRS wording for the resolve and reject errors, 06 Components badges and navbar, a better reject reason example, Safety Hazard badge spacing, current assignee disabled in Reassign, new Rejected and No matches screens, numbered file names.

**Still open:** the Safety Hazard badge colour waits for a team decision (06 Components vs 10 My Complaints).

**Limits:** done by a team member, not by real users; Lighthouse and WAVE will be added after the pages are implemented.
