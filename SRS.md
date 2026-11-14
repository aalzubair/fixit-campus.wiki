<html><head></head><body><h1>Software Requirements Specification (SRS)</h1>
<p><strong>Project:</strong> FixIt Campus (Campus Complaint &amp; Maintenance System)
<strong>Version:</strong> 1.1 (12 November 2026)
<strong>Course:</strong> CSC545 (CSE451), Section 2, Autumn 2026
<strong>Source files (PDF and LaTeX):</strong> <a href="https://github.com/aalzubair/fixit-campus/tree/main/docs/srs">docs/srs</a>
<strong>Changes to this document:</strong> [[Change Log]]</p>
<p>The requirements are written as user stories with Given-When-Then confirmations. This Wiki holds the full SRS in three pages:</p>

Page | Contents
-- | --
SRS (this page) | 1 Introduction, 2 Overall Description
[[SRS Functional Requirements]] | 3.1 Functional requirements FR-01 to FR-21
[[SRS Non-Functional Requirements]] | 3.2 Non-functional requirements, 4 Glossary


<hr>
<h1>1 Introduction</h1>
<h2>1.1 Purpose</h2>
<p>This SRS specifies the requirements of FixIt Campus (the Campus Complaint &amp; Maintenance System), a web-based system that lets students, faculty members, and administrators report campus facility problems and lets maintenance staff handle them, so that every complaint is tracked from report to resolution. It is the basis for design, development, and testing.</p>
<h2>1.2 Intended Audience</h2>
<p>This SRS is written for the following readers:</p>
<ul>
<li>
<p><strong>Developers</strong>, who build the system from the requirements.</p>
</li>
<li>
<p><strong>Testers</strong>, who write test cases from the confirmation part of each functional requirement.</p>
</li>
<li>
<p><strong>The project manager (team lead)</strong>, who uses it to plan and track the work.</p>
</li>
<li>
<p><strong>The course instructor</strong>, who evaluates the document.</p>
</li>
<li>
<p><strong>The university administration</strong>, who is the buyer of the system and can adopt and sponsor it.</p>
</li>
</ul>
<h2>1.3 Intended Use</h2>
<ul>
<li>
<p><strong>Developers</strong> build each functional requirement (FR-01 to FR-21) as written and follow the constraints (Section 2.4) and the non-functional requirements (Section 3.2). For example, FR-12 Confirmation 2 defines what happens when a second staff member tries to accept a complaint that is already assigned.</p>
</li>
<li>
<p><strong>Testers</strong> write one test case from each Confirmation, because Given-When-Then maps directly to a test. For example, FR-02 Confirmation 3 is tested by entering a wrong password 5 times. They verify the non-functional requirements with the verification method given in Section 3.2.</p>
</li>
<li>
<p><strong>The project manager</strong> uses the product scope (Section 1.4) and the list of functional requirements to plan and track tasks.</p>
</li>
<li>
<p><strong>The course instructor</strong> checks that the SRS is complete and follows the SRS guideline.</p>
</li>
<li>
<p><strong>The university administration</strong> checks that the user needs (Section 2.2) and the product scope (Section 1.4) match its expectations, and then decides whether to adopt and fund the system.</p>
</li>
</ul>
<h2>1.4 Product Scope</h2>
<p>FixIt Campus (the Campus Complaint &amp; Maintenance System) is a web-based maintenance complaint management system for university campuses. It replaces in-person visits and informal reporting with one system where students, faculty members, and administrators report facility problems (broken fans, leaking taps, faulty wiring, damaged furniture), maintenance staff handle them, supervisors monitor delays, and the administration reviews complaint data to plan maintenance spending. It runs in a browser on desktop, tablet, or mobile, with no separate app to install. The system is developed as a course project within the semester schedule.</p>
<p><strong>What the system will do</strong></p>
<ul>
<li>
<p>Register only verified campus members using their IUB ID number and an OTP, and give each user the role stored in the university records (Student, Faculty Member, Maintenance Staff, Maintenance Supervisor, University Administration).</p>
</li>
<li>
<p>Control access by role, with login by IUB ID number and password, log out, password reset with an OTP, and an account lock after repeated failed login attempts.</p>
</li>
<li>
<p>Let students, faculty members, and administrators submit complaints with a category, location, description, and optional photo, track the status of their own and followed complaints (Open, In Progress, Resolved, Rejected), and reopen a Resolved complaint within a limited time.</p>
</li>
<li>
<p>Let users browse the existing Open and In Progress complaints (category, location, and status only), and follow one instead of creating a duplicate.</p>
</li>
<li>
<p>Let students, faculty members, and administrators flag Safety Hazards, which appear at the top of the staff list.</p>
</li>
<li>
<p>Let staff filter complaints, accept one so no one else duplicates the work, mark it Resolved or reject it if it is invalid or out of scope (supervisors can do both for any complaint), and view previous complaints from the same location.</p>
</li>
<li>
<p>Show each user their on-screen notifications in one place, and notify the person who submitted a complaint when it is Resolved or Rejected.</p>
</li>
<li>
<p>Notify the supervisor and mark a complaint Overdue if it stays Open for too long.</p>
</li>
<li>
<p>Alert the supervisor by email or SMS when a Safety Hazard is reported.</p>
</li>
<li>
<p>Let supervisors see all complaints with their assigned staff and assign an Open or In Progress complaint to a maintenance staff member.</p>
</li>
<li>
<p>Give the administration reports on complaints and average resolution time per category, and complaint counts per building and category.</p>
</li>
</ul>
<p><strong>Out of scope</strong></p>
<ul>
<li>
<p>It is not an emergency service and does not replace contacting campus security.</p>
</li>
<li>
<p>It does not manage inventory, procurement, budgets, or staff schedules.</p>
</li>
<li>
<p>It does not create or edit university records (IDs, roles, contact details).</p>
</li>
<li>
<p>It does not provide chat between users, automatic assignment of complaints, or a native mobile app.</p>
</li>
<li>
<p>It does not provide access for visitors or guests without an IUB ID.</p>
</li>
<li>
<p>It does not let users delete notifications, and notifications do not expire.</p>
</li>
<li>
<p>It does not delete or anonymize the complaint history of members who have left the university.</p>
</li>
</ul>
<p><strong>Objectives and goals</strong></p>
<ul>
<li>
<p>Remove the need to visit the maintenance office to report a problem or ask about its progress.</p>
</li>
<li>
<p>Reduce duplicate reports and duplicate work.</p>
</li>
<li>
<p>Make sure dangerous problems are seen first.</p>
</li>
<li>
<p>Alert the supervisor when a complaint waits too long without being taken.</p>
</li>
<li>
<p>Give users clear status updates.</p>
</li>
<li>
<p>Help the administration decide where to spend the maintenance budget using real complaint data.</p>
</li>
<li>
<p>Protect privacy: users can see the details of only their own complaints.</p>
</li>
</ul>
<p><strong>Relation to university goals</strong></p>
<p>The system supports a safe, well-maintained campus and efficient use of maintenance resources. For readers outside the development team, it turns scattered complaints into a traceable record of who reported what, who handled it, how long it took, and where problems keep recurring.</p>
<h2>1.5 Risk Definition</h2>
<p>Risk 1: Leak of personal data<br>
The system holds IUB ID numbers, contact details, complaint descriptions, and photos. If unauthorized people access them, users’ privacy is lost and trust in the system is damaged. <em>Addressed by:</em> FR-02, FR-03, FR-07 and FR-09 (access, privacy and log out rules) and the security requirements in Section 3.2.</p>
<p>Risk 2: A safety hazard is not seen in time<br>
If a dangerous problem stays unnoticed, a person may be injured. <em>Addressed by:</em> FR-05, FR-08, FR-11, FR-15, and the safety requirement in Section 3.2.</p>
<p>Risk 3: Eligible users cannot register<br>
Users without an IUB record or a registered email or mobile number (for example new students or contract staff) cannot use the system, so problems may go unreported. <em>Addressed by:</em> FR-01 Confirmation 4 and 7 (clear messages) and Assumptions 1 and 3 in Section 2.5.</p>
<p>Risk 4: Former members keep access<br>
People who have left the university (graduated students, and staff or faculty who resigned, retired, or whose contract ended) could still log in with an old account and see or file complaints. <em>Addressed by:</em> FR-02 Confirmation 7 and 8 (the IUB records are checked at every login) and Assumption 6 in Section 2.5.</p>
<h1>2 Overall Description</h1>
<h2>2.1 User Classes and Characteristics</h2>
<p>Primary users use the system regularly. Secondary users use it occasionally or benefit from it indirectly. A buyer decides whether the product is adopted and may not use it daily. Registration (FR-01), login (FR-02), log out (FR-03) and password reset (FR-04) apply to all user classes. A complainant is a student, faculty member, or administrator who submits a complaint. A maintenance supervisor can see everything that maintenance staff can see.</p>
<h4>Student (Primary user)</h4>
<p>Description<br>
Students of the university who report campus problems such as electrical, plumbing, or IT faults and follow their progress.</p>
<p>Frequency of use<br>
Frequent. Submits a complaint whenever a problem appears and checks its status regularly.</p>
<p>Technical expertise<br>
Basic to moderate. Comfortable with common mobile and web applications.</p>
<p>Access device<br>
Mostly smartphone, sometimes laptop.</p>
<p>Main goals<br>
Report a problem without visiting the maintenance office, avoid duplicate reports, track the status, and reopen a complaint when the fix did not work.</p>
<p>Related functional requirements<br>
FR-05, FR-06 to FR-10, FR-21</p>
<h4>Faculty Member (Primary user)</h4>
<p>Description<br>
Faculty members of the university who report problems in their offices, labs, and classrooms and follow their progress.</p>
<p>Frequency of use<br>
Occasional. Submits a complaint when a problem appears and checks its status.</p>
<p>Technical expertise<br>
Moderate. Comfortable with common web applications.</p>
<p>Access device<br>
Desktop or laptop computer in the office, sometimes a smartphone.</p>
<p>Main goals<br>
Report a problem without visiting the maintenance office, avoid duplicate reports, track the status, and reopen a complaint when the fix did not work.</p>
<p>Related functional requirements<br>
FR-05, FR-06 to FR-10, FR-21</p>
<h4>Maintenance Staff (Primary user)</h4>
<p>Description<br>
Technicians who receive complaints, repair the problems, and mark them as Resolved.</p>
<p>Frequency of use<br>
Daily. Reviews the complaint list and updates complaints throughout the working day.</p>
<p>Technical expertise<br>
Basic. Needs a simple interface with few steps.</p>
<p>Access device<br>
Smartphone while on site, desktop computer in the maintenance office.</p>
<p>Main goals<br>
Find complaints that need attention first, accept work without duplication, resolve or reject complaints, and review the history of a location.</p>
<p>Related functional requirements<br>
FR-05, FR-11 to FR-14, FR-20</p>
<h4>Maintenance Supervisor (Primary user)</h4>
<p>Description<br>
Staff who oversee the maintenance team and make sure complaints do not wait too long.</p>
<p>Frequency of use<br>
Regular. Monitors complaints at least once a day.</p>
<p>Technical expertise<br>
Moderate.</p>
<p>Access device<br>
Desktop computer or smartphone.</p>
<p>Main goals<br>
Be alerted when a complaint stays Open too long, tell overdue complaints apart from those already being worked on, hand over or resolve work when a staff member is unavailable, and close invalid complaints.</p>
<p>Related functional requirements<br>
FR-05, FR-08, FR-11, FR-13, FR-14, FR-15 to FR-17, FR-20</p>
<h4>University Administration (Secondary user and Buyer)</h4>
<p>Description<br>
The university office that decides to adopt and fund the system and uses its reports to plan maintenance spending. It is a buyer of the product and uses the system only occasionally. It may also submit complaints like a student.</p>
<p>Frequency of use<br>
Occasional. Generates reports for a chosen period and submits a complaint when a problem appears.</p>
<p>Technical expertise<br>
Moderate.</p>
<p>Access device<br>
Mostly desktop computer.</p>
<p>Main goals<br>
Decide where to spend the maintenance budget and identify buildings that need permanent repairs.</p>
<p>Related functional requirements<br>
FR-05, FR-06 to FR-10, FR-18, FR-19, FR-21</p>
<h2>2.2 User Needs</h2>
<p>The needs below describe what each user class must be able to achieve. Each need is traced to the functional requirements (FR, Section 3.1) that satisfy it.</p>
<h4>All users (Student, Faculty Member, Maintenance Staff, Maintenance Supervisor, University Administration)</h4>
<ul>
<li>
<p>needs to be sure that only verified university members can use the system <em>(FR-01)</em></p>
</li>
<li>
<p>needs to access only what matches their role <em>(FR-02)</em></p>
</li>
<li>
<p>needs to leave the system without exposing their account on a shared device <em>(FR-03)</em></p>
</li>
<li>
<p>needs to regain access when they forget their password <em>(FR-04)</em></p>
</li>
</ul>
<h4>Complainants (Student, Faculty Member, University Administration)</h4>
<ul>
<li>
<p>needs to report a problem without visiting the maintenance office <em>(FR-06)</em></p>
</li>
<li>
<p>needs to see what has already been reported before writing a new complaint <em>(FR-21)</em></p>
</li>
<li>
<p>needs to avoid reporting a problem that someone else has already reported <em>(FR-07, FR-21)</em></p>
</li>
<li>
<p>needs to alert maintenance staff quickly about a dangerous problem <em>(FR-08)</em></p>
</li>
<li>
<p>needs to know whether the problem is being fixed <em>(FR-09, FR-13)</em></p>
</li>
<li>
<p>needs to be told when a complaint they care about is Resolved or Rejected <em>(FR-05, FR-07, FR-13, FR-20)</em></p>
</li>
<li>
<p>needs to stop following a complaint they no longer care about <em>(FR-07, FR-09)</em></p>
</li>
<li>
<p>needs to get a problem looked at again when the fix did not work <em>(FR-10)</em></p>
</li>
<li>
<p>needs to be sure that other people cannot see the details of their complaints <em>(FR-09)</em></p>
</li>
</ul>
<h4>Maintenance Staff</h4>
<ul>
<li>
<p>needs to know what the problem is and exactly where it is before going to fix it <em>(FR-06)</em></p>
</li>
<li>
<p>needs to deal with each problem once instead of handling repeated reports of it <em>(FR-07)</em></p>
</li>
<li>
<p>needs to attend to dangerous problems before ordinary ones <em>(FR-08, FR-11)</em></p>
</li>
<li>
<p>needs to be told when a dangerous problem needs attention <em>(FR-05, FR-08)</em></p>
</li>
<li>
<p>needs to quickly find the complaints that need their attention first <em>(FR-11)</em></p>
</li>
<li>
<p>needs to avoid doing work that another staff member has already taken <em>(FR-12)</em></p>
</li>
<li>
<p>needs to let the person who reported it know when a problem is fixed <em>(FR-13)</em></p>
</li>
<li>
<p>needs to close complaints that are invalid or out of scope instead of leaving them open <em>(FR-20)</em></p>
</li>
<li>
<p>needs to learn why a complainant says a fix did not work <em>(FR-10)</em></p>
</li>
<li>
<p>needs to recognize recurring problems at a location so their cause can be investigated <em>(FR-14)</em></p>
</li>
</ul>
<h4>Maintenance Supervisor</h4>
<ul>
<li>
<p>needs to be told at once when a dangerous problem is reported <em>(FR-05, FR-08)</em></p>
</li>
<li>
<p>needs to make sure that no complaint is left waiting without anyone taking it <em>(FR-05, FR-15)</em></p>
</li>
<li>
<p>needs to tell overdue complaints apart from the ones already being worked on <em>(FR-15, FR-16)</em></p>
</li>
<li>
<p>needs to see how the team’s work is spread across staff members <em>(FR-16)</em></p>
</li>
<li>
<p>needs to quickly find the complaints that need attention first <em>(FR-11)</em></p>
</li>
<li>
<p>needs to recognize recurring problems at a location so their cause can be investigated <em>(FR-14)</em></p>
</li>
<li>
<p>needs to give a complaint to a staff member when no one has taken it or the assigned staff member is unavailable <em>(FR-13, FR-17)</em></p>
</li>
<li>
<p>needs to close invalid or out-of-scope complaints so that they do not stay open <em>(FR-20)</em></p>
</li>
</ul>
<h4>University Administration</h4>
<ul>
<li>
<p>needs to decide where to spend the maintenance budget based on actual complaint data <em>(FR-18)</em></p>
</li>
<li>
<p>needs to know which kinds of problems take the longest to fix <em>(FR-18)</em></p>
</li>
<li>
<p>needs to identify buildings and problem types that need permanent repairs instead of repeated fixes <em>(FR-19)</em></p>
</li>
</ul>
<h2>2.3 Operating Environment</h2>
<ul>
<li>
<p><strong>Access:</strong> The system is a web application used through a web browser. No app needs to be installed.</p>
</li>
<li>
<p><strong>Devices and operating systems:</strong> Smartphones and tablets (Android, iOS) and desktop or laptop computers (Windows, macOS, Linux).</p>
</li>
<li>
<p><strong>Browsers:</strong> The latest two versions of Google Chrome, Microsoft Edge, Mozilla Firefox, and Apple Safari.</p>
</li>
<li>
<p><strong>Network:</strong> Requires an internet or campus network connection. There is no offline mode.</p>
</li>
<li>
<p><strong>Server side:</strong> A web server and a relational database that store users, complaints, and uploaded photos. The hosting platform will be decided during the design phase.</p>
</li>
<li>
<p><strong>External interfaces:</strong> The IUB university records (ID number, role, email, mobile number) and a message delivery service (email or SMS) for sending one-time passwords (OTP) and Safety Hazard alerts.</p>
</li>
</ul>
<h2>2.4 Constraints</h2>
<ol>
<li>
<p>The system is developed as a course project by a team of four students within the semester schedule.</p>
</li>
<li>
<p>User accounts, roles, and contact details come from the IUB university records. The system cannot create or edit them.</p>
</li>
<li>
<p>Sending OTPs and Safety Hazard alerts depends on an external message delivery service (email or SMS).</p>
</li>
<li>
<p>The system is web-based only. There is no native mobile app.</p>
</li>
<li>
<p>The solution must follow the course requirements: an architectural pattern, unit tests, and Nielsen’s usability heuristics for the user interface.</p>
</li>
</ol>
<h2>2.5 Assumptions</h2>
<ol>
<li>
<p>The IUB records (ID number, role, email, mobile number) are accurate and available to the system, and include faculty members and administrators. <em>If false: users cannot register or receive the wrong role.</em></p>
</li>
<li>
<p>Every user has an internet-connected device with a supported browser. <em>If false: they cannot use the system.</em></p>
</li>
<li>
<p>Every user has at least one registered email address or mobile number for receiving the OTP. <em>If false: they cannot complete registration (FR-01) or reset a password (FR-04).</em></p>
</li>
<li>
<p>The university provides a standard list of buildings, floors, rooms or areas, and complaint categories, which is loaded into the system before use. Users select a location from this list. <em>If false: duplicate detection (FR-07) and location history (FR-14) become unreliable.</em></p>
</li>
<li>
<p>Maintenance staff check the complaint list during working hours. <em>If false: complaints stay Open and trigger overdue alerts (FR-15).</em></p>
</li>
<li>
<p>Members who leave the university (students who graduate, and staff or faculty who resign, retire, or finish a contract) are removed from, or marked inactive in, the IUB records. <em>If false: former members keep access (FR-02).</em></p>
</li>
</ol></body></html># Software Requirements Specification (SRS)

**Project:** FixIt Campus (Campus Complaint & Maintenance System)
**Version:** 1.1 (12 November 2026)
**Course:** CSC545 (CSE451), Section 2, Autumn 2026
**Source files (PDF and LaTeX):** [[docs/srs](https://github.com/aalzubair/fixit-campus/tree/main/docs/srs)](https://github.com/aalzubair/fixit-campus/tree/main/docs/srs)
**Changes to this document:** [[Change Log]]

The requirements are written as user stories with Given-When-Then confirmations. This Wiki holds the full SRS in three pages:

| Page | Contents |
|---|---|
| **SRS** (this page) | 1 Introduction, 2 Overall Description |
| [[SRS Functional Requirements]] | 3.1 Functional requirements FR-01 to FR-21 |
| [[SRS Non-Functional Requirements]] | 3.2 Non-functional requirements, 4 Glossary |

---

# 1 Introduction

## 1.1 Purpose

This SRS specifies the requirements of FixIt Campus (the Campus Complaint & Maintenance System), a web-based system that lets students, faculty members, and administrators report campus facility problems and lets maintenance staff handle them, so that every complaint is tracked from report to resolution. It is the basis for design, development, and testing.

## 1.2 Intended Audience

This SRS is written for the following readers:

- **Developers**, who build the system from the requirements.

- **Testers**, who write test cases from the confirmation part of each functional requirement.

- **The project manager (team lead)**, who uses it to plan and track the work.

- **The course instructor**, who evaluates the document.

- **The university administration**, who is the buyer of the system and can adopt and sponsor it.

## 1.3 Intended Use

- **Developers** build each functional requirement (FR-01 to FR-21) as written and follow the constraints (Section 2.4) and the non-functional requirements (Section 3.2). For example, FR-12 Confirmation 2 defines what happens when a second staff member tries to accept a complaint that is already assigned.

- **Testers** write one test case from each Confirmation, because Given-When-Then maps directly to a test. For example, FR-02 Confirmation 3 is tested by entering a wrong password 5 times. They verify the non-functional requirements with the verification method given in Section 3.2.

- **The project manager** uses the product scope (Section 1.4) and the list of functional requirements to plan and track tasks.

- **The course instructor** checks that the SRS is complete and follows the SRS guideline.

- **The university administration** checks that the user needs (Section 2.2) and the product scope (Section 1.4) match its expectations, and then decides whether to adopt and fund the system.

## 1.4 Product Scope

FixIt Campus (the Campus Complaint & Maintenance System) is a web-based maintenance complaint management system for university campuses. It replaces in-person visits and informal reporting with one system where students, faculty members, and administrators report facility problems (broken fans, leaking taps, faulty wiring, damaged furniture), maintenance staff handle them, supervisors monitor delays, and the administration reviews complaint data to plan maintenance spending. It runs in a browser on desktop, tablet, or mobile, with no separate app to install. The system is developed as a course project within the semester schedule.

**What the system will do**

- Register only verified campus members using their IUB ID number and an OTP, and give each user the role stored in the university records (Student, Faculty Member, Maintenance Staff, Maintenance Supervisor, University Administration).

- Control access by role, with login by IUB ID number and password, log out, password reset with an OTP, and an account lock after repeated failed login attempts.

- Let students, faculty members, and administrators submit complaints with a category, location, description, and optional photo, track the status of their own and followed complaints (Open, In Progress, Resolved, Rejected), and reopen a Resolved complaint within a limited time.

- Let users browse the existing Open and In Progress complaints (category, location, and status only), and follow one instead of creating a duplicate.

- Let students, faculty members, and administrators flag Safety Hazards, which appear at the top of the staff list.

- Let staff filter complaints, accept one so no one else duplicates the work, mark it Resolved or reject it if it is invalid or out of scope (supervisors can do both for any complaint), and view previous complaints from the same location.

- Show each user their on-screen notifications in one place, and notify the person who submitted a complaint when it is Resolved or Rejected.

- Notify the supervisor and mark a complaint Overdue if it stays Open for too long.

- Alert the supervisor by email or SMS when a Safety Hazard is reported.

- Let supervisors see all complaints with their assigned staff and assign an Open or In Progress complaint to a maintenance staff member.

- Give the administration reports on complaints and average resolution time per category, and complaint counts per building and category.

**Out of scope**

- It is not an emergency service and does not replace contacting campus security.

- It does not manage inventory, procurement, budgets, or staff schedules.

- It does not create or edit university records (IDs, roles, contact details).

- It does not provide chat between users, automatic assignment of complaints, or a native mobile app.

- It does not provide access for visitors or guests without an IUB ID.

- It does not let users delete notifications, and notifications do not expire.

- It does not delete or anonymize the complaint history of members who have left the university.

**Objectives and goals**

- Remove the need to visit the maintenance office to report a problem or ask about its progress.

- Reduce duplicate reports and duplicate work.

- Make sure dangerous problems are seen first.

- Alert the supervisor when a complaint waits too long without being taken.

- Give users clear status updates.

- Help the administration decide where to spend the maintenance budget using real complaint data.

- Protect privacy: users can see the details of only their own complaints.

**Relation to university goals**

The system supports a safe, well-maintained campus and efficient use of maintenance resources. For readers outside the development team, it turns scattered complaints into a traceable record of who reported what, who handled it, how long it took, and where problems keep recurring.

## 1.5 Risk Definition

Risk 1: Leak of personal data  
The system holds IUB ID numbers, contact details, complaint descriptions, and photos. If unauthorized people access them, users’ privacy is lost and trust in the system is damaged. *Addressed by:* FR-02, FR-03, FR-07 and FR-09 (access, privacy and log out rules) and the security requirements in Section 3.2.

Risk 2: A safety hazard is not seen in time  
If a dangerous problem stays unnoticed, a person may be injured. *Addressed by:* FR-05, FR-08, FR-11, FR-15, and the safety requirement in Section 3.2.

Risk 3: Eligible users cannot register  
Users without an IUB record or a registered email or mobile number (for example new students or contract staff) cannot use the system, so problems may go unreported. *Addressed by:* FR-01 Confirmation 4 and 7 (clear messages) and Assumptions 1 and 3 in Section 2.5.

Risk 4: Former members keep access  
People who have left the university (graduated students, and staff or faculty who resigned, retired, or whose contract ended) could still log in with an old account and see or file complaints. *Addressed by:* FR-02 Confirmation 7 and 8 (the IUB records are checked at every login) and Assumption 6 in Section 2.5.

# 2 Overall Description

## 2.1 User Classes and Characteristics

Primary users use the system regularly. Secondary users use it occasionally or benefit from it indirectly. A buyer decides whether the product is adopted and may not use it daily. Registration (FR-01), login (FR-02), log out (FR-03) and password reset (FR-04) apply to all user classes. A complainant is a student, faculty member, or administrator who submits a complaint. A maintenance supervisor can see everything that maintenance staff can see.

#### Student (Primary user)

Description  
Students of the university who report campus problems such as electrical, plumbing, or IT faults and follow their progress.

Frequency of use  
Frequent. Submits a complaint whenever a problem appears and checks its status regularly.

Technical expertise  
Basic to moderate. Comfortable with common mobile and web applications.

Access device  
Mostly smartphone, sometimes laptop.

Main goals  
Report a problem without visiting the maintenance office, avoid duplicate reports, track the status, and reopen a complaint when the fix did not work.

Related functional requirements  
FR-05, FR-06 to FR-10, FR-21

#### Faculty Member (Primary user)

Description  
Faculty members of the university who report problems in their offices, labs, and classrooms and follow their progress.

Frequency of use  
Occasional. Submits a complaint when a problem appears and checks its status.

Technical expertise  
Moderate. Comfortable with common web applications.

Access device  
Desktop or laptop computer in the office, sometimes a smartphone.

Main goals  
Report a problem without visiting the maintenance office, avoid duplicate reports, track the status, and reopen a complaint when the fix did not work.

Related functional requirements  
FR-05, FR-06 to FR-10, FR-21

#### Maintenance Staff (Primary user)

Description  
Technicians who receive complaints, repair the problems, and mark them as Resolved.

Frequency of use  
Daily. Reviews the complaint list and updates complaints throughout the working day.

Technical expertise  
Basic. Needs a simple interface with few steps.

Access device  
Smartphone while on site, desktop computer in the maintenance office.

Main goals  
Find complaints that need attention first, accept work without duplication, resolve or reject complaints, and review the history of a location.

Related functional requirements  
FR-05, FR-11 to FR-14, FR-20

#### Maintenance Supervisor (Primary user)

Description  
Staff who oversee the maintenance team and make sure complaints do not wait too long.

Frequency of use  
Regular. Monitors complaints at least once a day.

Technical expertise  
Moderate.

Access device  
Desktop computer or smartphone.

Main goals  
Be alerted when a complaint stays Open too long, tell overdue complaints apart from those already being worked on, hand over or resolve work when a staff member is unavailable, and close invalid complaints.

Related functional requirements  
FR-05, FR-08, FR-11, FR-13, FR-14, FR-15 to FR-17, FR-20

#### University Administration (Secondary user and Buyer)

Description  
The university office that decides to adopt and fund the system and uses its reports to plan maintenance spending. It is a buyer of the product and uses the system only occasionally. It may also submit complaints like a student.

Frequency of use  
Occasional. Generates reports for a chosen period and submits a complaint when a problem appears.

Technical expertise  
Moderate.

Access device  
Mostly desktop computer.

Main goals  
Decide where to spend the maintenance budget and identify buildings that need permanent repairs.

Related functional requirements  
FR-05, FR-06 to FR-10, FR-18, FR-19, FR-21

## 2.2 User Needs

The needs below describe what each user class must be able to achieve. Each need is traced to the functional requirements (FR, Section 3.1) that satisfy it.

#### All users (Student, Faculty Member, Maintenance Staff, Maintenance Supervisor, University Administration)

- needs to be sure that only verified university members can use the system *(FR-01)*

- needs to access only what matches their role *(FR-02)*

- needs to leave the system without exposing their account on a shared device *(FR-03)*

- needs to regain access when they forget their password *(FR-04)*

#### Complainants (Student, Faculty Member, University Administration)

- needs to report a problem without visiting the maintenance office *(FR-06)*

- needs to see what has already been reported before writing a new complaint *(FR-21)*

- needs to avoid reporting a problem that someone else has already reported *(FR-07, FR-21)*

- needs to alert maintenance staff quickly about a dangerous problem *(FR-08)*

- needs to know whether the problem is being fixed *(FR-09, FR-13)*

- needs to be told when a complaint they care about is Resolved or Rejected *(FR-05, FR-07, FR-13, FR-20)*

- needs to stop following a complaint they no longer care about *(FR-07, FR-09)*

- needs to get a problem looked at again when the fix did not work *(FR-10)*

- needs to be sure that other people cannot see the details of their complaints *(FR-09)*

#### Maintenance Staff

- needs to know what the problem is and exactly where it is before going to fix it *(FR-06)*

- needs to deal with each problem once instead of handling repeated reports of it *(FR-07)*

- needs to attend to dangerous problems before ordinary ones *(FR-08, FR-11)*

- needs to be told when a dangerous problem needs attention *(FR-05, FR-08)*

- needs to quickly find the complaints that need their attention first *(FR-11)*

- needs to avoid doing work that another staff member has already taken *(FR-12)*

- needs to let the person who reported it know when a problem is fixed *(FR-13)*

- needs to close complaints that are invalid or out of scope instead of leaving them open *(FR-20)*

- needs to learn why a complainant says a fix did not work *(FR-10)*

- needs to recognize recurring problems at a location so their cause can be investigated *(FR-14)*

#### Maintenance Supervisor

- needs to be told at once when a dangerous problem is reported *(FR-05, FR-08)*

- needs to make sure that no complaint is left waiting without anyone taking it *(FR-05, FR-15)*

- needs to tell overdue complaints apart from the ones already being worked on *(FR-15, FR-16)*

- needs to see how the team’s work is spread across staff members *(FR-16)*

- needs to quickly find the complaints that need attention first *(FR-11)*

- needs to recognize recurring problems at a location so their cause can be investigated *(FR-14)*

- needs to give a complaint to a staff member when no one has taken it or the assigned staff member is unavailable *(FR-13, FR-17)*

- needs to close invalid or out-of-scope complaints so that they do not stay open *(FR-20)*

#### University Administration

- needs to decide where to spend the maintenance budget based on actual complaint data *(FR-18)*

- needs to know which kinds of problems take the longest to fix *(FR-18)*

- needs to identify buildings and problem types that need permanent repairs instead of repeated fixes *(FR-19)*

## 2.3 Operating Environment

- **Access:** The system is a web application used through a web browser. No app needs to be installed.

- **Devices and operating systems:** Smartphones and tablets (Android, iOS) and desktop or laptop computers (Windows, macOS, Linux).

- **Browsers:** The latest two versions of Google Chrome, Microsoft Edge, Mozilla Firefox, and Apple Safari.

- **Network:** Requires an internet or campus network connection. There is no offline mode.

- **Server side:** A web server and a relational database that store users, complaints, and uploaded photos. The hosting platform will be decided during the design phase.

- **External interfaces:** The IUB university records (ID number, role, email, mobile number) and a message delivery service (email or SMS) for sending one-time passwords (OTP) and Safety Hazard alerts.

## 2.4 Constraints

1.  The system is developed as a course project by a team of four students within the semester schedule.

2.  User accounts, roles, and contact details come from the IUB university records. The system cannot create or edit them.

3.  Sending OTPs and Safety Hazard alerts depends on an external message delivery service (email or SMS).

4.  The system is web-based only. There is no native mobile app.

5.  The solution must follow the course requirements: an architectural pattern, unit tests, and Nielsen’s usability heuristics for the user interface.

## 2.5 Assumptions

1.  The IUB records (ID number, role, email, mobile number) are accurate and available to the system, and include faculty members and administrators. *If false: users cannot register or receive the wrong role.*

2.  Every user has an internet-connected device with a supported browser. *If false: they cannot use the system.*

3.  Every user has at least one registered email address or mobile number for receiving the OTP. *If false: they cannot complete registration (FR-01) or reset a password (FR-04).*

4.  The university provides a standard list of buildings, floors, rooms or areas, and complaint categories, which is loaded into the system before use. Users select a location from this list. *If false: duplicate detection (FR-07) and location history (FR-14) become unreliable.*

5.  Maintenance staff check the complaint list during working hours. *If false: complaints stay Open and trigger overdue alerts (FR-15).*

6.  Members who leave the university (students who graduate, and staff or faculty who resign, retire, or finish a contract) are removed from, or marked inactive in, the IUB records. *If false: former members keep access (FR-02).*