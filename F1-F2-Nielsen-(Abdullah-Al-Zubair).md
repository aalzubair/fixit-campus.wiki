# Nielsen Heuristics Evaluation (F1 and F2)
 
Part of the UI design work in [[F1 F2 (Abdullah Al Zubair)]]. Evaluation of the implemented pages of Feature 1 and Feature 2: Login, Register (step 1 and OTP step 2), Password reset, and the Faculty home page (a placeholder). Method: [[Nielsen's Usability Heuristics]].
 
## 1. Automated audit (Lighthouse and WAVE)
 
| Page | Lighthouse Accessibility | Lighthouse Best Practices | WAVE errors | WAVE alerts |
|---|---|---|---|---|
| Login | 100 | 96 | 0 | 2 |
| Register | 100 | 96 | not run | not run |
 
<img width="1421" height="653" alt="8-1-lighthouse-login" src="https://github.com/user-attachments/assets/febfd1db-ba66-4ea4-9d1d-bfc96fb23c68" />
<img width="1432" height="616" alt="8-2-lighthouse-register" src="https://github.com/user-attachments/assets/42f6859f-3fc5-45ab-b1ab-3e18de30a414" />
<img width="1435" height="704" alt="8-3-wave-login" src="https://github.com/user-attachments/assets/b848715b-d3a4-499b-8476-469f32dfeb21" />
Lighthouse gave 100 for accessibility, but WAVE still found two alerts. The tools check different rules, so one tool alone is not enough. This is why we also did the manual review.
 
## 2. Manual evaluation (10 heuristics)
 
| # | Heuristic | Evidence in our pages | Result |
|---|---|---|---|
| 1 | Visibility of system status | "Step 1 of 2" and "Step 2 of 2" on Register and Reset. After login, the navbar shows the ID and role. | Good |
| 2 | Match between system and real world | Plain words: "IUB ID number", "one-time password (OTP)". Hint: "the ID issued by the university, not your email address". | Good |
| 3 | User control and freedom | "Back to registration", "Back to log in", and "Log out" are always available. | Good |
| 4 | Consistency and standards | Register and Reset share the same layout and buttons. Gap: the Reset page has no ID hint (F-5). | Minor issue |
| 5 | Error prevention | Password hint "At least 8 characters". The OTP rules are shown before the user acts: a new OTP cancels the old one, 5 OTPs in 15 minutes. Account locks after 5 wrong passwords. | Good |
| 6 | Recognition rather than recall | Every field has a visible label. The ID stays in the box after a wrong password. | Good |
| 7 | Flexibility and efficiency of use | No "Show password" button and no shortcuts. Acceptable for a first release. | Minor issue |
| 8 | Aesthetic and minimalist design | Clean cards, one main action per page. Gaps: missing favicon (F-1), redundant link (F-3). | Minor issue |
| 9 | Help users recognize, diagnose, and recover from errors | Error is shown in red next to the form, with "Forgot password?" nearby. The message is the same for a wrong ID and a wrong password (a security choice). Gap: no OTP countdown (F-4). | Good, with trade-off |
| 10 | Help and documentation | Short hints inside the forms. There is no separate help page. | Minor issue |
 
<img width="936" height="392" alt="8-4-login-wrong-password" src="https://github.com/user-attachments/assets/d566aa61-3fb0-4457-9520-ea09412acd1f" />
<img width="1161" height="431" alt="8-5-register-otp" src="https://github.com/user-attachments/assets/27f9c7fb-859c-4bd3-ab6e-24ddadbf56df" />
<img width="1024" height="399" alt="8-6-password-reset" src="https://github.com/user-attachments/assets/226afc7b-dcd2-4924-a1d7-28cdd886e37d" />
<img width="1430" height="655" alt="8-7-home" src="https://github.com/user-attachments/assets/85c2cedf-8e50-4101-b4b5-5df1d8bf154d" />

## 3. Findings
 
| ID | Finding | Tool | Heuristic | Severity | Status |
|---|---|---|---|---|---|
| F-1 | `/favicon.ico` returns 404, an error appears in the console | Lighthouse | Aesthetic and minimalist design | Low | Not fixed |
| F-2 | Login page has no `<h1>`; the title is an `<h2>` | WAVE | Consistency and standards | Low | Not fixed |
| F-3 | Redundant link: the brand link and the "Log in" button go to the same page (WCAG 2.4.4) | WAVE | Aesthetic and minimalist design | Low | Not fixed |
| F-4 | OTP page does not show how long the code is valid (no countdown) | Manual | Visibility of system status | Low | Not fixed |
| F-5 | Reset page has no hint that the ID is the university ID, not an email | Manual | Consistency and standards | Low | Not fixed |
| F-6 | Input boxes keep a normal border when an error is shown | Manual | Help users recognize errors | Low | Not fixed |
 
## 4. Design decision (not a defect)
 
The login error says "Invalid ID or password" for both a wrong ID and a wrong password. This goes against "diagnose errors" on purpose: (1) it stops an attacker from learning which IDs are registered, and (2) the attacker must guess both values together, which works with the 5-attempt lock. We accept this trade-off for security.
 
## 5. Limits
 
- Done by a team member, not by real users, so it can miss problems that real users would find.
- Only the pages of F1 and F2 were evaluated here: Login, Register (step 1 and OTP step 2), Password reset, and the Faculty home page (a placeholder).
- All findings are Low severity and were not fixed, because the time was used for core features.
 