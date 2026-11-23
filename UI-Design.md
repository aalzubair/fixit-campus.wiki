# UI Design

## 1. Interface analysis

Based on the course lecture on user interface design (users, tasks, content, environment) and our SRS.

| Aspect | Our system |
|---|---|
| Users | IUB students, faculty members, administrators (report problems), maintenance staff, and supervisors (handle them). Everyone signs in with an IUB ID. |
| Tasks | Register with OTP, log in and log out, reset a password. Later: submit a complaint and follow its progress. |
| Content | Short forms with labelled fields, hints under fields, and clear messages. Later: complaint lists. |
| Environment | A web browser on desktop, tablet, or phone (latest two versions of Chrome, Edge, Firefox, Safari). No app to install. |

## 2. Wireframes (made in Figma)

We designed the screens before coding. Each flow has its normal screen and its error screens. Each team member adds their own wireframes under their own name. There is no wireframe for the home page yet, because it is only a placeholder.

### 2.1 Wireframes by Abdullah Al Zubair

**Register**

<img width="1280" height="832" alt="01 Register" src="https://github.com/user-attachments/assets/b9bda6e4-2ac7-44c4-a542-d1c69fec3c51" />

*01 Register, step 1*

<img width="1280" height="832" alt="01b Register error" src="https://github.com/user-attachments/assets/9a3eaf6a-32ca-4cf1-b589-5db40105d00f" />

*01b Register, ID number not found*

**OTP verification**

<img width="1280" height="832" alt="02 Verify OTP" src="https://github.com/user-attachments/assets/c1bb5758-a055-4d47-9ab2-8533c81729cf" />

*02 Verify account, with a countdown timer*

<img width="1280" height="832" alt="02b OTP error" src="https://github.com/user-attachments/assets/5a6602fe-9d54-4c01-a14b-4076068c49a7" />

*02b Incorrect OTP*

<img width="1280" height="832" alt="02c OTP invalid" src="https://github.com/user-attachments/assets/14e47d41-d79b-4407-bb2a-28963996dc09" />

*02c Too many wrong attempts: Verify is disabled and "Request a new OTP" becomes the main button*

**Login**

<img width="1280" height="832" alt="03 Login" src="https://github.com/user-attachments/assets/0d9d9f1e-e798-4844-b00b-b70c2164dc71" />

*03 Login*

<img width="1280" height="832" alt="03b Login error" src="https://github.com/user-attachments/assets/6892d69e-3d2a-42d8-b721-5b4e2fe4adfd" />

*03b Invalid ID or password*

<img width="1280" height="832" alt="03c Login locked" src="https://github.com/user-attachments/assets/0aa78b10-1e7a-46ba-846a-48f396c00389" />

*03c Account locked*

<img width="1280" height="832" alt="03d Login session expired" src="https://github.com/user-attachments/assets/c4e7ea8b-0d63-4a7d-ba1d-936fbffc3af6" />

*03d Session expired*

<img width="1280" height="832" alt="03e Login inactive" src="https://github.com/user-attachments/assets/5fe04744-415a-4f6f-97a9-81f08505c764" />

*03e Account no longer active*

**Password reset**

<img width="1280" height="832" alt="04 Reset password" src="https://github.com/user-attachments/assets/ca0afc92-2054-424d-a21f-9e8b552c42ea" />

*04 Reset password, step 1*

<img width="1280" height="832" alt="04b Reset OTP sent" src="https://github.com/user-attachments/assets/54b1b40e-2907-4208-974c-5a38c2679569" />

*04b Message after sending the OTP*

<img width="1280" height="932" alt="05 New password" src="https://github.com/user-attachments/assets/0c6101bc-8094-432d-9c9a-fcf39dc5b994" />

*05 Choose a new password*

<img width="1280" height="932" alt="05b New password error" src="https://github.com/user-attachments/assets/9fe59676-50bf-474d-b40c-6c646f934d40" />

*05b New password too short*


### 2.2 Wireframes by Jannatun Naim

**06. Components**

![06 Components](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/06%20Components.png)

* Components: Reusable UI components and status badges.

**07. Submit Complaint**

<img width="1017" height="815" alt="07 Submit Complaint" src="https://github.com/user-attachments/assets/f8444ad1-145b-4264-a2e8-62d8f4304fa0" />

* Submit Complaint: Complaint submission form.

**08. Validation Errors**

![08 Validation Errors](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/08%20Validation%20Errors.png)

* Validation Errors: Form validation error states.

**09. Submission Confirmation**

![09 Submission Confirmation](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/09%20Submission%20-Confirmation.png)

* Submission Confirmation: Successful complaint submission.

**10. My Complaints**

![10 My Complaints](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/10%20My%20Complaints.png)

* My Complaints: List of complaints submitted by the user.

**11. Following Complaints**

![11 Following Complaints](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/11%20Following%20Complaints.png)

* Following Complaints: List of complaints followed by the user.

**12. Browse Existing Complaints**

![12 Browse Existing Complaints](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/12%20Browse%20existing%20complaints.png)

* Browse Existing Complaints: Browse and search existing complaints.*

**13. Existing Complaints – No Matches**

![13 Existing Complaints – No Matches](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/13%20Existing%20Complaints-No%20Matches.png)

* Existing Complaints – No Matches: Empty search results when no complaints match.

**14. Resolved**

![14 Resolved](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/14%20Resolved.png)

* Resolved: Details of a resolved complaint.

**15. Reopen Complaint**

![15 Reopen Complaint](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/15%20Reopen%20Complaint.png)

* Reopen Complaint: Reopening a previously resolved complaint.

**16. Empty State**

![16 Empty State](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/16%20Empty%20State.png)

* Empty State: Display when no complaints are available.

**17. In Progress**

![17 In Progress](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/17%20In%20Progress.png)

* In Progress: Details of a complaint currently being handled.

**18. Expired**

![18 Expired](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/18%20Expired.png)

* Expired: Display of an expired complaint.

**19. Reopen Complaint – Missing**

![19 Reopen Complaint – Missing](https://github.com/aalzubair/fixit-campus/blob/feature/F3-Submit-Complaint%2CF4-Track/Reopen/Browse/docs/ui-design/19%20Reopen%20Complaint-Missing.png)

* Reopen Complaint – Missing: Error state when required information is missing while reopening a complaint.


### 2.3 Wireframes by Puja Sur

Feature 5 (Staff actions, FR-11 to 14, FR-20) and Feature 6 (Supervisor, FR-15 to 17): 15 screens, each with a one-line explanation, plus a Nielsen heuristics review, are on the page **[UI Design F5 F6](https://github.com/aalzubair/fixit-campus/wiki/UI-Design-F5-F6)**.

- Figma (view only): https://www.figma.com/design/7rvyD75rzQQeqDnFvZbsOH/Campus-Complaint-UI---F5-Staff---F6-Supervisor--Puja-
- PNG files: `docs/ui-design/F5-*.png` and `docs/ui-design/F6-*.png` (PR #9)

## 3. Implemented screens

<img width="936" height="392" alt="8-4-login-wrong-password" src="https://github.com/user-attachments/assets/cc8039d9-8d99-4941-bad6-2eecec01dbb8" />

*Login with an error message*

<img width="1161" height="431" alt="8-5-register-otp" src="https://github.com/user-attachments/assets/4a582701-4dce-4cec-ac57-f76d0772abf3" />

*Register, step 2: OTP verification*

<img width="1024" height="399" alt="8-6-password-reset" src="https://github.com/user-attachments/assets/9c9f765a-8ff4-4f3c-b233-4c31ada1defa" />

*Password reset, step 1*

<img width="1430" height="655" alt="8-7-home" src="https://github.com/user-attachments/assets/e5cc3c61-7458-4526-831f-49c123f57574" />

*Faculty home after login*

<img width="314" height="618" alt="7-2-login-mobile" src="https://github.com/user-attachments/assets/f18a5aca-c2fa-4eb0-aacc-c54f15a34f34" />

*Login page on a phone (Chrome device toolbar, iPhone 12 Pro)*

## 4. Design versus implementation

We compared the wireframes with the running pages by eye. These are the differences.

| # | Topic | Wireframe | Implemented |
|---|---|---|---|
| 1 | Password "Show" button | Yes (01, 03, 05) | Not yet |
| 2 | OTP countdown ("Time left") | Yes (02, 05) | Not yet |
| 3 | Red border on a field with an error | Yes (01b, 02b, 03b, 05b) | Not yet |
| 4 | ID hint on the reset page | Yes (04) | Not yet |
| 5 | After too many wrong OTPs | Verify is disabled (02c) | Verify stays enabled |
| 6 | Page frame | Centered brand, no navbar | Top navbar with Log in and Register |
| 7 | Link text | "Create an account", "Already registered? Log in" | "Register" in the navbar |
| 8 | Position of the login error | Under the ID field | Between "Forgot password?" and the button |
| 9 | "Step 1 of 2" on the reset page | Not shown | Shown, which matches step 2 |
| 10 | Blue color | Darker blue | A brighter blue |

Rows 1 to 5 are known gaps and are listed as limitations. Row 9 is a small improvement over the design.

## 5. Display content checklist (from the lecture)

| # | Check | Our result |
|---|---|---|
| 1 | Consistent location | The brand is always top-left, actions top-right. "Step X of 2" is always above the title. |
| 2 | Partition large reports | Not applicable yet, no long lists so far. |
| 3 | Jump to summary | Not applicable yet. |
| 4 | Scale to the device | Checked the login page in the Chrome device toolbar (iPhone 12 Pro). The layout fits the narrow screen without sideways scrolling, and the fields and button use the full width. Other pages were not checked on a phone. |
| 5 | Meaningful color | Errors are red text. In the wireframes the field border also turns red, but the implementation does not do this yet (finding F-6). |
| 6 | Clear errors and warnings | "Invalid ID or password" plus a "Forgot password?" link. The message is intentionally not specific, for security. |

## 6. Tools used

Figma (wireframes), Google Lighthouse, WAVE, and the Chrome device toolbar. See the [Nielsen Heuristics](Nielsen-Heuristics) page for the audit results.