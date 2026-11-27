# Nielsen Heuristics Evaluation (F3 and F4)

Part of the UI design work in [F3 F4 (Jannatun Naim)](https://github.com/aalzubair/fixit-campus/wiki/F3-F4-%28Jannatun-Naim%29). Evaluation of the implemented pages of Feature 3 and Feature 4: Student home, Submit complaint, Existing complaints and My Complaints. Method: [Nielsen's Usability Heuristics](https://github.com/aalzubair/fixit-campus/wiki/Nielsen%27s-Usability-Heuristics).

## 1. Automated audit (Lighthouse and WAVE)

| Page | Lighthouse Accessibility | Lighthouse Best Practices | WAVE errors | WAVE contrast errors | WAVE alerts | AIM score |
| --- | --- | --- | --- | --- | --- | --- |
| Submit complaint | 93 | 96 | 0 | 2 | 1 | 9.1 / 10 |
| Existing complaints | 93 | 96 | 1 | 2 | 1 | 7.9 / 10 |
| My Complaints | 93 | 96 | 1 | 3 | 1 | 7.3 / 10 |

<img width="1880" height="974" alt="image" src="https://github.com/user-attachments/assets/2babe18b-ea6f-4efa-8d0d-9a2f6a6b1fb7" /> 

<img width="1889" height="903" alt="image" src="https://github.com/user-attachments/assets/e8b636b0-0695-4fda-88ec-a02b2b1b84fc" />

<img width="1890" height="957" alt="image" src="https://github.com/user-attachments/assets/c0b37761-fac2-49f4-92d3-b1dbdd26efa5" /> 

<img width="1875" height="960" alt="image" src="https://github.com/user-attachments/assets/b7b7e08e-252b-4909-b4bd-bd6e42c319c1" />
<img width="1865" height="886" alt="image" src="https://github.com/user-attachments/assets/e15d85c7-6027-487f-b71a-47803ff8492f" />


<img width="1878" height="953" alt="image" src="https://github.com/user-attachments/assets/636acbc8-55c1-4de7-bf9a-97662c2cc281" /> 
<img width="1910" height="965" alt="image" src="https://github.com/user-attachments/assets/1e3676d9-0b7a-453c-a2c9-0751659a9d43" />

The one WAVE error on Existing complaints and My Complaints is an empty table header. The alert on every page is a missing first-level heading. The contrast errors are on grey helper text. The Submit complaint page scored best on WAVE because it has no table. The tools check different rules, so one tool alone is not enough. This is why we also did the manual review.

## 2. Manual evaluation (10 heuristics)

| # | Heuristic | Evidence in our pages | Result |
| --- | --- | --- | --- |
| 1 | Visibility of system status | My Complaints shows a status badge and the date and time of the last status change. The tabs show counts, "My complaints (1)", and Existing complaints shows "Showing 1 complaint". The active page is highlighted in the navbar. | Good |
| 2 | Match between system and real world | Plain campus words: Block, floor, room. The Safety Hazard box gives examples: "exposed wiring, broken stairs or a gas smell". | Good |
| 3 | User control and freedom | "Cancel" sits next to "Submit complaint". "Clear filters" resets the Existing complaints page. "Log out" is always available. | Good |
| 4 | Consistency and standards | The navbar, blue buttons and status badges look the same on the complaint pages. Gaps: Student Home has no page links in the middle (F-4), the last column of both tables has no header (F-1), and the page title is an h2, not an h1 (F-3). | Minor issue |
| 5 | Error prevention | Location is chosen in three steps (Building, Floor, Room or area). The photo hint says "JPG or PNG, up to 5 MB". The "Already reported?" panel helps avoid duplicates. Gap: after a validation error, Floor and Room can show values while Building is empty (F-5). | Minor issue |
| 6 | Recognition rather than recall | Every field has a visible label. Lists show the complaint ID, category, location and status, so the user does not have to open each complaint. The filters keep their selection after "Apply". | Good |
| 7 | Flexibility and efficiency of use | Existing complaints can be filtered by building, category and status. There is no text search and no shortcuts. Acceptable for a first release. | Minor issue |
| 8 | Aesthetic and minimalist design | Clean cards, one main action per page, and a short privacy note. Gaps: grey helper text has very low contrast (F-2), and on a phone the My Complaints table gets cramped (F-6) and the navbar takes three rows (F-7). | Minor issue |
| 9 | Help users recognize, diagnose, and recover from errors | A red banner, red field borders and the message "Please select a location." show what is wrong. An empty search says "No complaints match your filters." with "Clear filters" next to it. | Good |
| 10 | Help and documentation | Short hints inside the forms, for example "Keep it short and specific. Do not include personal details." and "Resolved complaints can be reopened within 7 days of being resolved." There is no separate help page. | Minor issue |

![8-4-submit-complaint-errors](IMAGE-LINK) ![8-5-existing-complaints](IMAGE-LINK) ![8-7-my-complaints](IMAGE-LINK) ![8-8-my-complaints-mobile](IMAGE-LINK)

## 3. Findings

| ID | Finding | Tool | Heuristic | Severity | Status |
| --- | --- | --- | --- | --- | --- |
| F-1 | The last column of the Existing complaints and My Complaints tables (the "View" button and the "Your complaint" badge) has an empty table header | WAVE | Consistency and standards | Medium | Not fixed |
| F-2 | Very low contrast on grey helper text: the page subtitles, "Showing 1 complaint", the note about reopening, the "Following (0)" tab and the text in the "Already reported?" panel | WAVE | Aesthetic and minimalist design | Medium | Not fixed |
| F-3 | The pages have no `<h1>`; the page title is an `<h2>` | WAVE | Consistency and standards | Low | Not fixed |
| F-4 | Student Home has no Submit Complaint, Existing Complaints and My Complaints links in the navbar, unlike the other pages | Manual | Consistency and standards | Low | Not fixed |
| F-5 | After a validation error, Floor and Room show values while Building is empty | Manual | Error prevention | Low | Not fixed |
| F-6 | On a phone, the My Complaints table columns are narrow, so the complaint ID and the headings wrap onto several lines, and the "Submit a complaint" button wraps onto two lines | Manual | Aesthetic and minimalist design | Low | Not fixed |
| F-7 | On a phone, the navbar stacks into three rows and pushes the page content down | Manual | Aesthetic and minimalist design | Low | Not fixed |

## 4. Design decision (not a defect)

The Existing complaints page shows only category, location, status and date. Reporter names, descriptions and photos are hidden on purpose, and a note on the page says so. This protects the privacy of other students, and it still lets a student see whether a problem has already been reported before writing a new complaint.

## 5. Limits

- Done by a team member, not by real users, so it can miss problems that real users would find.
- Only these pages were evaluated: Student home, Submit complaint (with validation errors), Existing complaints (with and without results) and My Complaints. The "Following" tab and the Confirmation, Resolved, Reopen, Empty state, In Progress and Expired screens were not evaluated.
- Lighthouse and WAVE were run on Submit complaint, Existing complaints and My Complaints, not on Student home.
- All findings are Low or Medium severity and were not fixed.