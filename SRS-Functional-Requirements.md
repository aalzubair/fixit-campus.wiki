[[SRS]] | **Functional requirements** | [[SRS Non-Functional Requirements]]

# 3.1 Functional Requirements

Functional requirements are written as user stories, each with a confirmation part.

## Priority (MoSCoW)

The team set these priorities after the SRS was written. The SRS itself has no priority field. A feature takes the priority of its highest-priority requirement.

| Priority | Requirements |
|---|---|
| Must | FR-01 Register account, FR-02 Log in, FR-03 Log out, FR-06 Submit complaint, FR-09 Track complaint status, FR-11 Filter complaint list, FR-12 Accept complaint, FR-13 Mark complaint as Resolved |
| Should | FR-04 Reset password, FR-05 View notifications, FR-07 Duplicate detection, FR-08 Flag safety hazard, FR-16 Monitor complaints, FR-17 Assign complaint, FR-18 Resolution-time report, FR-20 Reject complaint, FR-21 Browse existing complaints |
| Could | FR-10 Reopen a Resolved complaint, FR-14 View location history, FR-15 Overdue escalation, FR-19 Complaint frequency by building |

| Feature | Requirements | Owner | Priority |
|---|---|---|---|
| F1 Register + OTP | FR-01 | Abdullah | Must |
| F2 Login, Logout, Reset | FR-02 to FR-04 | Abdullah | Must |
| F3 Submit complaint | FR-06 to FR-08 | Jannatun | Must |
| F4 Track, Reopen, Browse | FR-09, FR-10, FR-21 | Jannatun | Must |
| F5 Staff actions | FR-11 to FR-14, FR-20 | Puja | Must |
| F6 Supervisor | FR-15 to FR-17 | Puja | Should |
| F7 Reports | FR-18, FR-19 | Asiful | Should |
| F8 Notifications | FR-05 | Asiful | Should |

Features F1 to F5 are part of version v1.0.0. F6 to F8 are not.

## All users

### FR-01: Register account

**User Story**

As an IUB community member (student, faculty member, maintenance staff, supervisor, or administrator), I want to register an account using my IUB ID number, so that only verified university members can use the system and each person automatically gets the permissions of their role.

*The IUB ID number is the identification number issued by the university. It is not an email address. The one-time password is sent to the email address or mobile number registered for that ID in the university records.*

**Confirmation**

1.  **Given** I am not registered and my IUB ID number exists in the university records, **When** I enter my IUB ID number and a password and submit, **Then** the system sends a one-time password (OTP) to my registered university email or, if no email is on record, to my registered mobile number.

2.  **Given** I received the OTP, **When** I enter the correct OTP within 5 minutes, **Then** my account is activated with the role stored in the university records and I can log in.

3.  **Given** I enter a wrong OTP, **When** I submit, **Then** the system rejects it and lets me enter the OTP again.

4.  **Given** I have entered a wrong OTP 3 times for the same OTP, **When** I submit the third wrong OTP, **Then** the system marks that OTP invalid and I must request a new OTP.

5.  **Given** I enter an expired OTP, **When** I submit, **Then** the system rejects it and lets me request a new OTP.

6.  **Given** I have a valid OTP, **When** I request a new OTP, **Then** the system cancels the earlier OTP immediately and sends the new one, so that only one OTP is valid at a time.

7.  **Given** my IUB ID number is not in the university records, **When** I try to register, **Then** the system rejects the request and displays “IUB ID number not found. Please contact the university administration.”

8.  **Given** an IUB ID number is already registered and activated, **When** I try to register with it again, **Then** the system rejects the request and displays “This ID is already registered.”

9.  **Given** I enter a password shorter than 8 characters, **When** I submit, **Then** the system rejects it and displays “Password must be at least 8 characters.”

10. **Given** my IUB ID number exists in the university records but has no registered email or mobile number, **When** I try to register, **Then** the system rejects the request and displays “No contact details are registered for this ID. Please contact the university administration.”

11. **Given** I have requested a new OTP 5 times in 15 minutes, **When** I request another OTP, **Then** the system rejects the request and displays “Too many requests. Please try again in 15 minutes.”

12. **Given** my account is waiting for activation, **When** I register again with my IUB ID number and a new password, **Then** the system sends a new OTP and replaces my earlier password with the new one.

### FR-02: Log in

**User Story**

As a registered user (student, faculty member, maintenance staff, supervisor, or administrator), I want to log in with my IUB ID number and password, so that the system knows who I am and shows only the complaints and actions I am allowed to use.

**Confirmation**

1.  **Given** I have a registered account, **When** I enter my correct IUB ID number and password, **Then** I am logged in and see the home page for my role.

2.  **Given** I have a registered account, **When** I enter a wrong password, **Then** the system rejects the login and displays “Invalid ID or password”, without saying which one is wrong.

3.  **Given** I have entered a wrong password 5 times in a row, **When** I try again, **Then** the system locks my account for 15 minutes.

4.  **Given** I am logged in, **When** I try to open a page that my role is not allowed to use, **Then** the system denies access and displays “You are not authorized to view this page.”

5.  **Given** my account is locked, **When** I enter my IUB ID number and the correct password, **Then** the system rejects the login and displays “Your account is locked. Please try again later.”

6.  **Given** my account was locked 15 minutes ago, **When** I enter my correct IUB ID number and password, **Then** I am logged in and see the home page for my role.

7.  **Given** my IUB ID number is no longer in the university records, **When** I try to log in, **Then** the system rejects the login and displays “Your account is no longer active. Please contact the university administration.”

8.  **Given** my role in the university records has changed since I registered, **When** I log in, **Then** I see the home page for my current role.

### FR-03: Log out

**User Story**

As a logged-in user (student, faculty member, maintenance staff, supervisor, or administrator), I want to log out, so that nobody else using the same device can see or change my information.

**Confirmation**

1.  **Given** I am logged in, **When** I choose Log out, **Then** my session ends and the login page is shown.

2.  **Given** I have logged out, **When** I use the browser’s back button or open the address of a protected page, **Then** the system does not show the page and asks me to log in first.

3.  **Given** I have been inactive for 15 minutes, **When** I try to continue, **Then** the system ends my session, shows the login page, and displays “Your session has expired. Please log in again.”

### FR-04: Reset password

**User Story**

As a registered user (student, faculty member, maintenance staff, supervisor, or administrator), I want to reset a forgotten password using a one-time password sent to my registered contact, so that I can regain access to my account on my own, and no one else can reset my password without access to my registered email or mobile number.

**Confirmation**

1.  **Given** I have a registered account, **When** I choose Forgot password and enter my IUB ID number, **Then** the system sends a one-time password (OTP) to my registered university email or, if no email is on record, to my registered mobile number.

2.  **Given** I received the OTP, **When** I enter the correct OTP within 5 minutes and a new password of at least 8 characters, **Then** my password is changed and I can log in with it.

3.  **Given** I enter a wrong OTP, **When** I submit, **Then** the system rejects it and lets me enter the OTP again.

4.  **Given** I have entered a wrong OTP 3 times for the same OTP, **When** I submit the third wrong OTP, **Then** the system marks that OTP invalid and I must request a new OTP.

5.  **Given** I enter an expired OTP, **When** I submit, **Then** the system rejects it and lets me request a new OTP.

6.  **Given** I have a valid OTP, **When** I request a new OTP, **Then** the system cancels the earlier OTP immediately and sends the new one, so that only one OTP is valid at a time.

7.  **Given** my password was changed, **When** I try to log in with the old password, **Then** the system rejects the login.

8.  **Given** I enter an IUB ID number that is not registered or is no longer in the university records, **When** I ask for a password reset, **Then** the system displays “If this ID is registered, a one-time password has been sent.”

9.  **Given** I received the OTP, **When** I enter the correct OTP and a new password shorter than 8 characters, **Then** the system rejects it and displays “Password must be at least 8 characters.”

10. **Given** I have requested a new OTP 5 times in 15 minutes, **When** I request another OTP, **Then** the system rejects the request and displays “Too many requests. Please try again in 15 minutes.”

11. **Given** my account is locked, **When** I ask for a password reset, **Then** the system rejects the request and displays “Your account is locked. Please try again later.”

### FR-05: View notifications

**User Story**

As a registered user, I want to see my on-screen notifications in one place, so that I do not miss updates on complaints that matter to me.

**Confirmation**

1.  **Given** I have received notifications, **When** I open Notifications, **Then** they are listed newest first and the unread ones are marked.

2.  **Given** I have an unread notification, **When** I open it, **Then** it is marked as read and I am taken to the related complaint.

3.  **Given** I have unread notifications, **When** I am logged in, **Then** the number of unread notifications is shown next to the Notifications link.

4.  **Given** I have no notifications, **When** I open Notifications, **Then** the system displays “You have no notifications.”

## Complainants (Student, Faculty Member, University Administration)

### FR-06: Submit complaint

**User Story**

As a complainant (student, faculty member, or administrator), I want to submit a complaint with a category, a location, and a short description, so that the right maintenance team can find and fix the problem without me contacting them in person.

**Confirmation**

1.  **Given** I am logged in, **When** I select a category, select a location from the list (building, floor, room or area), add a description, and submit, **Then** the complaint is saved with status Open and I see a confirmation message with a unique complaint ID.

2.  **Given** I am filling in the form, **When** I attach a photo, **Then** the photo is saved with the complaint and visible to maintenance staff and supervisors.

3.  **Given** I am filling in the form, **When** I submit without a category or location, **Then** the complaint is not saved and the missing fields are highlighted.

4.  **Given** I am not logged in, **When** I try to open the form, **Then** the system asks me to log in first.

5.  **Given** I am filling in the form, **When** I attach a file that is not a JPG or PNG image or is larger than 5 MB, **Then** the system rejects the file and displays “Photo must be a JPG or PNG file of up to 5 MB.”

### FR-07: Duplicate detection

**User Story**

As a complainant (student, faculty member, or administrator), I want to see existing Open or In Progress complaints for the same location and category before I submit, so that I do not waste time on a problem already reported and staff are not flooded with duplicates.

**Confirmation**

1.  **Given** I am submitting a complaint, **When** I have selected both a category and a location, or I change either of them, **Then** the system shows every Open or In Progress complaint with the same category and the same location (see the location rule in FR-14) before I submit.

2.  **Given** a matching complaint is shown, **When** I choose to follow it, **Then** I receive an on-screen notification when it is marked Resolved or Rejected, and no new complaint is created.

3.  **Given** no Open or In Progress complaint matches, **When** I submit, **Then** the system accepts my complaint as normal.

4.  **Given** an existing complaint is shown to me, **When** the system displays it, **Then** it shows only the category, location, and status, not the reporter’s name or description.

5.  **Given** I am following a complaint, **When** I choose to stop following it, **Then** I no longer receive notifications about it.

6.  **Given** matching complaints are shown, **When** I submit my complaint without following any of them, **Then** the system accepts it as a new complaint.

### FR-08: Flag safety hazard

**User Story**

As a complainant (student, faculty member, or administrator), I want to flag a complaint as a safety hazard, so that dangerous problems reach maintenance staff before someone gets hurt.

**Confirmation**

1.  **Given** I am submitting a complaint, **When** I tick “Safety Hazard” and submit, **Then** the complaint is saved as Open with a Safety Hazard flag.

2.  **Given** a complaint is flagged, **When** it is submitted, **Then** maintenance staff and supervisors receive an on-screen notification.

3.  **Given** a complaint is flagged, **When** it is submitted, **Then** each maintenance supervisor also receives an email or SMS message at their registered email address or mobile number.

4.  **Given** a complaint is flagged, **When** the notification or the email or SMS message cannot be delivered, **Then** the complaint is still saved as Open with the Safety Hazard flag and appears at the top of the staff and supervisor lists.

### FR-09: Track complaint status

**User Story**

As a complainant (student, faculty member, or administrator), I want to view the current status of my own complaints and the complaints I follow, so that I know whether work has started and do not need to visit the maintenance office to ask.

**Confirmation**

1.  **Given** I have submitted a complaint, **When** I open My Complaints, **Then** I see its status (Open, In Progress, Resolved, or Rejected), the date and time of the last status change, and the reason if it is Rejected.

2.  **Given** staff changes my complaint’s status, **When** I open My Complaints again, **Then** the new status is displayed.

3.  **Given** I have not submitted or followed any complaint, **When** I open My Complaints, **Then** the system displays “You have no complaints to show.”

4.  **Given** a complaint belongs to another user, **When** I try to open its details, **Then** the system denies access and displays “You are not allowed to view this complaint.”

5.  **Given** I am following a complaint submitted by another user, **When** I open My Complaints, **Then** it is listed under Following with only its category, location, status, and the date and time of the last status change, and I can stop following it.

6.  **Given** I have submitted a complaint, **When** I open it from My Complaints, **Then** I see its category, location, description, photo (if one was attached), status, and the reason if it is Rejected.

### FR-10: Reopen a Resolved complaint

**User Story**

As a complainant (student, faculty member, or administrator), I want to reopen a Resolved complaint with a reason, so that a problem that was not really fixed gets attention again without me submitting a new complaint.

**Confirmation**

1.  **Given** my complaint is Resolved, **When** I reopen it and enter a short reason, **Then** its status changes to Open, its previous assignment is cleared, and maintenance staff and supervisors can see my reason.

2.  **Given** my complaint is Open, In Progress, or Rejected, **When** I try to reopen it, **Then** the system rejects the action and displays “Only Resolved complaints can be reopened.”

3.  **Given** my complaint was marked Resolved more than 7 days ago, **When** I try to reopen it, **Then** the system rejects the action and asks me to submit a new complaint.

4.  **Given** I am reopening a complaint, **When** I submit without a reason, **Then** the complaint is not reopened and the system displays “Please enter a reason.”

### FR-21: Browse existing complaints

**User Story**

As a complainant (student, faculty member, or administrator), I want to browse the existing Open and In Progress complaints before I write a new one, so that I can see what has already been reported and avoid duplicates.

**Confirmation**

1.  **Given** I am logged in, **When** I open Existing Complaints, **Then** I see each Open or In Progress complaint’s category, location, status, and date submitted.

2.  **Given** Existing Complaints is open, **When** I filter by building, category, or status, **Then** only matching complaints are shown.

3.  **Given** Existing Complaints is open, **When** I view an entry, **Then** it does not show the reporter’s name, the description, or any photo.

4.  **Given** I see a complaint that matches my problem, **When** I choose to follow it, **Then** the follow works as described in FR-07 Confirmation 2.

5.  **Given** Existing Complaints is open, **When** I apply filters that match no complaint, **Then** the system displays “No complaints match your filters.”

## Maintenance Staff

### FR-11: Filter complaint list

**User Story**

As a maintenance staff member or maintenance supervisor, I want to filter the complaint list by status, category, location, and safety hazard, so that I can quickly find the complaints that need my attention first.

**Confirmation**

1.  **Given** I am logged in as maintenance staff or as a supervisor, **When** I open the complaint list, **Then** I see each complaint’s ID, category, location, status, and submission date, with Safety Hazard complaints at the top.

2.  **Given** the complaint list is open, **When** I select one or more filters (status, category, location), **Then** only complaints matching all selected filters are shown.

3.  **Given** the complaint list is open, **When** I filter by “Safety Hazard”, **Then** only flagged complaints are shown.

4.  **Given** the complaint list is open, **When** I apply filters that match no complaint, **Then** the system displays “No complaints match your filters.”

### FR-12: Accept complaint

**User Story**

As a maintenance staff member, I want to accept an Open complaint, so that no other staff member duplicates the work and the complainant can see that work has started.

**Confirmation**

1.  **Given** a complaint is Open and unassigned, **When** I accept it, **Then** its status changes to In Progress and it is assigned to me.

2.  **Given** a complaint is In Progress and assigned to another staff member, **When** I try to accept it, **Then** the system rejects the action, displays “Complaint already assigned”, and the assignment stays unchanged.

3.  **Given** a complaint is Resolved or Rejected, **When** I try to accept it, **Then** the system rejects the action and displays “Only Open complaints can be accepted.”

### FR-13: Mark complaint as Resolved

**User Story**

As a maintenance staff member or maintenance supervisor, I want to mark an In Progress complaint as Resolved, so that the person who reported it stops waiting for updates and the complaint is counted as completed in the reports.

**Confirmation**

1.  **Given** a complaint is In Progress and I am the assigned staff member or a maintenance supervisor, **When** I mark it as Resolved, **Then** its status changes to Resolved and shows the date and time of resolution.

2.  **Given** a complaint has just been marked Resolved, **When** the status changes, **Then** the person who submitted it and everyone following it receive an on-screen notification.

3.  **Given** a complaint is Open, **When** I try to mark it as Resolved, **Then** the system rejects the action and asks me to accept the complaint first.

4.  **Given** a complaint is In Progress and assigned to another staff member, **When** I try to mark it as Resolved and I am not a supervisor, **Then** the system rejects the action and displays “Only the assigned staff member or a supervisor can resolve this complaint.”

5.  **Given** a complaint is Resolved or Rejected, **When** I try to mark it as Resolved, **Then** the system rejects the action and displays “Only In Progress complaints can be marked as Resolved.”

6.  **Given** a supervisor marks an In Progress complaint as Resolved, **When** the status changes, **Then** the assigned staff member receives an on-screen notification.

### FR-14: View location history

**User Story**

As a maintenance staff member or maintenance supervisor, I want to view previous complaints from the same location, so that I can identify recurring problems and investigate their causes.

*Location rule: two complaints match when building, floor, and room or area match. Shared areas (hallways, restrooms) have their own location entries.*

**Confirmation**

1.  **Given** previous complaints exist for the same location, **When** I open a complaint, **Then** the system lists them, including Rejected ones, with category, submission date, and current status (Open, In Progress, Resolved, or Rejected).

2.  **Given** no previous complaints match the location, **When** I open a complaint, **Then** the system displays “No complaint history available.”

### FR-20: Reject complaint

**User Story**

As a maintenance staff member or maintenance supervisor, I want to reject an Open or In Progress complaint that is invalid or out of scope, with a reason, so that it does not stay open and wrongly become overdue.

**Confirmation**

1.  **Given** a complaint is Open, **When** I reject it and enter a reason, **Then** its status changes to Rejected, and the reason, my name, and the date and time are saved.

2.  **Given** a complaint is In Progress and I am the assigned staff member or a maintenance supervisor, **When** I reject it and enter a reason, **Then** its status changes to Rejected, and the reason, my name, and the date and time are saved.

3.  **Given** a complaint is In Progress and assigned to another staff member, **When** I try to reject it and I am not a supervisor, **Then** the system does not change it and displays “Only the assigned staff member or a supervisor can reject this complaint.”

4.  **Given** a complaint has just been rejected, **When** the status changes, **Then** the person who submitted it and everyone following it receive an on-screen notification that shows the reason.

5.  **Given** I am rejecting a complaint, **When** I submit without a reason, **Then** the complaint is not rejected and the system displays “Please enter a reason.”

6.  **Given** a complaint is Resolved or Rejected, **When** I try to reject it, **Then** the system does not change it and displays “Only Open or In Progress complaints can be rejected.”

7.  **Given** I am logged in as a student, a faculty member, or an administrator, **When** I try to reject a complaint, **Then** the system denies access and displays “Only maintenance staff and supervisors can reject complaints.”

## Maintenance Supervisor

### FR-15: Overdue escalation

**User Story**

As a maintenance supervisor, I want to be notified when a complaint stays Open for 48 hours, so that urgent problems do not get ignored.

**Confirmation**

1.  **Given** a complaint has stayed Open for 48 hours (counted from when it became Open, by submission or by reopening), **When** the 48th hour passes, **Then** every supervisor receives one notification and the complaint shows an Overdue mark.

2.  **Given** a complaint moves to In Progress before 48 hours, **When** the 48th hour passes, **Then** no overdue notification is sent.

3.  **Given** a complaint shows an Overdue mark, **When** a maintenance staff member accepts it, a supervisor assigns it, or a maintenance staff member or supervisor rejects it, **Then** the Overdue mark is removed.

4.  **Given** a complaint moves to Rejected before 48 hours, **When** the 48th hour passes, **Then** no overdue notification is sent and no Overdue mark is shown.

### FR-16: Monitor complaints

**User Story**

As a maintenance supervisor, I want to view all complaints with their status and assigned staff member, so that I can tell overdue complaints apart from those already being worked on and see how the team’s work is spread.

**Confirmation**

1.  **Given** I am logged in as a maintenance supervisor, **When** I open the complaint overview, **Then** I see each complaint’s ID, category, location, status, assigned staff member, and an Overdue mark where it applies, with Safety Hazard complaints at the top.

2.  **Given** the complaint overview is open, **When** I filter by status, assigned staff member, or Overdue, **Then** only matching complaints are shown.

3.  **Given** the complaint overview is open, **When** I apply filters that match no complaint, **Then** the system displays “No complaints match your filters.”

4.  **Given** the complaint overview is open, **When** I filter by Rejected, **Then** I see each rejected complaint with its reason, the name of the staff member or supervisor who rejected it, and the date and time.

### FR-17: Assign complaint

**User Story**

As a maintenance supervisor, I want to assign an Open or In Progress complaint to a maintenance staff member, so that urgent or stalled work is done even when no one has accepted it or the assigned staff member is unavailable.

Selection rule: any maintenance staff member can be chosen. The system does not track staff availability; the supervisor decides.

**Confirmation**

1.  **Given** a complaint is Open, **When** I assign it to a maintenance staff member, **Then** its status changes to In Progress, the staff member is shown as assigned, any Overdue mark is removed, and the staff member receives an on-screen notification.

2.  **Given** a complaint is In Progress and assigned to a staff member, **When** I assign it to another maintenance staff member, **Then** it stays In Progress, the new staff member is shown as assigned, and both the previous and the new staff members receive an on-screen notification.

3.  **Given** a complaint is Resolved or Rejected, **When** I try to assign it, **Then** the system rejects the action and displays “Only Open or In Progress complaints can be assigned.”

4.  **Given** I am logged in as maintenance staff, a student, a faculty member, or an administrator, **When** I try to assign a complaint, **Then** the system denies access and displays “Only supervisors can assign complaints.”

## University Administration

### FR-18: Resolution-time report

**User Story**

As a university administrator, I want to view a summary of complaints by category and average resolution time, so that I can decide where to spend the maintenance budget.

Resolution time: the time from when a complaint was first submitted to when it was last marked Resolved. Only Resolved complaints are included in the average. Rejected complaints are never counted.

**Confirmation**

1.  **Given** complaints exist in the selected date range, **When** I generate the report, **Then** it shows, for each category, the number of complaints (Open, In Progress, and Resolved) in a column “Complaints” and the average resolution time in a column “Average resolution time (Resolved only)”.

2.  **Given** a complaint was submitted outside the date range, **When** I generate the report, **Then** it is not included.

3.  **Given** no complaints exist in the date range, **When** I generate the report, **Then** the system displays “No records found.”

4.  **Given** a complaint is Rejected, **When** I generate the report, **Then** it is not counted in the report.

### FR-19: Complaint frequency by building

**User Story**

As a university administrator, I want to compare complaint frequency across buildings and categories, so that I can identify facilities that may require permanent repairs.

**Confirmation**

1.  **Given** complaints exist in the selected date range, **When** I generate the report, **Then** it shows complaint counts (Open, In Progress, and Resolved) grouped by building and category.

2.  **Given** a complaint was submitted outside the date range, **When** I generate the report, **Then** it is not included.

3.  **Given** no complaints exist in the date range, **When** I generate the report, **Then** the system displays “No records found.”

4.  **Given** a complaint is Rejected, **When** I generate the report, **Then** it is not counted in the report.