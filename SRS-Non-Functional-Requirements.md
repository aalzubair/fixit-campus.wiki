[[SRS]] | [[SRS Functional Requirements]] | **Non-functional requirements and glossary**

# 3.2 Non-Functional Requirements

Non-functional requirements are written as measurable statements, each with a verification method. The target values are proposed by the team and can be revised.

## Performance

NFR-01  
The system shall display any page or complaint detail within 2 seconds for at least 95% of requests with up to 200 concurrent users. *Verification:* Load test. *Related FR:* All.

NFR-02  
The system shall generate administrative reports within 5 seconds for datasets containing up to 10,000 complaint records. *Verification:* Performance test. *Related FR:* FR-18, FR-19.

NFR-03  
The system shall deliver an on-screen notification to the person who submitted a complaint, and to everyone following it, within 1 minute of the complaint being marked Resolved or Rejected, in at least 95% of cases with up to 200 concurrent users. *Verification:* Timed test. *Related FR:* FR-07, FR-13, FR-20, FR-21.

## Safety

NFR-04  
The system shall deliver an on-screen notification to maintenance staff and supervisors, and an email or SMS message to supervisors, within 5 minutes of a complaint being submitted with a Safety Hazard flag, in at least 99% of cases with up to 200 concurrent users. *Verification:* Timed notification delivery test. *Related FR:* FR-05, FR-08.

## Security

NFR-05  
The system shall prevent unauthorized users from accessing complaint details and uploaded photographs, including through direct URLs. *Verification:* Access control test. *Related FR:* FR-02, FR-06, FR-09.

NFR-06  
The system shall encrypt all data transmitted between the user’s device and the server using HTTPS with TLS 1.2 or higher. *Verification:* Security configuration test. *Related FR:* FR-01, FR-02, FR-04.

NFR-07  
The system shall terminate inactive user sessions after 15 minutes. *Verification:* Session timeout test. *Related FR:* FR-02, FR-03.

NFR-08  
The system shall store passwords only as salted hashes. *Verification:* Inspection of the stored data in a test database. *Related FR:* FR-01, FR-02, FR-04.

## Quality

NFR-09  
The system shall display safety hazard indicators with a text label in addition to any color, so that they remain distinguishable without relying on color alone. *Verification:* Accessibility and interface test. *Related FR:* FR-08, FR-11, FR-16.

NFR-10  
The system shall not create an incomplete complaint record when a submission fails. *Verification:* Submission failure test. *Related FR:* FR-06.

NFR-11  
The system shall not create a duplicate complaint record when a user retries a failed submission. *Verification:* Submission retry test. *Related FR:* FR-06.

NFR-12  
The system shall ensure that administrative report totals match the complaint records that meet the selected filters. *Verification:* Report results compared against the database records. *Related FR:* FR-18, FR-19.

NFR-13  
The system shall create a database backup at least once every 24 hours. *Verification:* Backup schedule check. *Related FR:* All.

NFR-14  
The system shall restore data from the latest backup within 4 hours. *Verification:* Recovery test. *Related FR:* All.

NFR-15  
The system shall be available at least 99% of the time between 8:00 am and 9:30 pm on working days. *Verification:* Uptime monitoring over a test period. *Related FR:* All.

NFR-16  
The system shall allow a new student or faculty member to submit a complaint within 2 minutes without training. *Verification:* Usability test with new users. *Related FR:* FR-06.

NFR-17  
The system shall accept a photo of up to 5 MB in JPG or PNG format and reject any other file with a clear message. *Verification:* File upload test. *Related FR:* FR-06.

<div class="appendices">

---

# 4 Glossary

Complaint  
A report of a campus facility problem submitted by a student, faculty member, or administrator.

Complainant  
A student, faculty member, or administrator who submits a complaint.

Open, In Progress, Resolved, Rejected  
The four states of a complaint.

Rejected  
A complaint that a maintenance staff member or supervisor has closed as invalid or out of scope, with a reason (FR-20).

Overdue  
A complaint that has stayed in the Open state for 48 hours (counted from submission or from the latest reopening) without being accepted by any maintenance staff member (FR-15). It is a mark on an Open complaint, not a separate state, and it is removed when the complaint is accepted, assigned, or rejected.

Safety Hazard  
A complaint flagged by a complainant as a danger to people (FR-08).

Follow  
Choosing to receive a notification when an existing complaint is Resolved or Rejected, instead of submitting a duplicate (FR-07). A user can stop following at any time.

Notification  
An on-screen message shown to a user about a complaint (FR-05).

IUB ID number  
The identification number issued by the university. It is not an email address.

OTP (one-time password)  
A password sent to a registered email address or mobile number to verify an account or reset a password. An OTP is valid for 5 minutes, becomes invalid after 3 wrong entries, and is cancelled when a new OTP is requested, so only one OTP is valid at a time (FR-01, FR-04).

Resolution time  
The time from when a complaint was first submitted to when it was last marked Resolved (FR-18).

Message Delivery Service  
An external service that sends email or SMS messages (one-time passwords and Safety Hazard alerts).

Maintenance Staff  
Technicians who accept, resolve, and reject complaints.

Maintenance Supervisor  
Staff who monitor all complaints, receive overdue alerts, assign work, and resolve or reject complaints. A supervisor can see everything that maintenance staff can see.

University Administration  
The office that adopts and funds the system and reviews its reports.

Functional Requirement (FR)  
What the system does, written as a user story.

Non-functional Requirement (NFR)  
A measurable quality of the system, such as speed or security.

Confirmation  
The Given-When-Then conditions that show a requirement is met.

</div>