<html><head></head><body><h1>Software Design Specification (SDS)</h1>
<p><strong>Project:</strong> FixIt Campus (Campus Complaint &amp; Maintenance System)
<strong>Version:</strong> 1.2 (November 2026)
<strong>Full document (PDF):</strong> <a href="https://github.com/aalzubair/fixit-campus/blob/main/docs/sds/SDS.pdf">SDS.pdf</a>
<strong>LaTeX source:</strong> <a href="https://github.com/aalzubair/fixit-campus/blob/main/docs/sds/sds.tex">sds.tex</a>
<strong>Diagram sources (PlantUML):</strong> <a href="https://github.com/aalzubair/fixit-campus/tree/main/docs/diagrams">docs/diagrams</a>
<strong>Changes to this document:</strong> [[Change Log]]</p>
<p>The SDS describes how the system behaves, based on the requirements in the [[SRS]]. It has four parts: use case narratives, the use case diagram, state diagrams, and the data flow diagram.</p>
<h2>1. Use case narratives</h2>
<p>One narrative per functional requirement, with a main success scenario and alternate flows.</p>

UC | Name | FR
-- | -- | --
UC-01 | Register Account | FR-01
UC-02 | Log In | FR-02
UC-03 | Log Out | FR-03
UC-04 | Reset Password | FR-04
UC-05 | View Notifications | FR-05
UC-06 | Submit Complaint | FR-06
UC-07 | Detect Duplicate Complaints | FR-07
UC-08 | Flag Safety Hazard | FR-08
UC-09 | Track Complaint Status | FR-09
UC-10 | Reopen Complaint | FR-10
UC-11 | Filter Complaint List | FR-11
UC-12 | Accept Complaint | FR-12
UC-13 | Resolve Complaint | FR-13
UC-14 | View Location History | FR-14
UC-15 | Escalate Overdue Complaint | FR-15
UC-16 | Monitor Complaints | FR-16
UC-17 | Assign Complaint | FR-17
UC-18 | Generate Resolution-Time Report | FR-18
UC-19 | Generate Frequency Report | FR-19
UC-20 | Reject Complaint | FR-20
UC-21 | Browse Existing Complaints | FR-21


<p>Limit: 5 OTP requests in 15 minutes. Only one OTP is valid at a time.</p>
<h3>3.4 Notification</h3>
<p><a href="https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/NotificationState.png?raw=true">Notification state diagram</a></p>
<p>A notification is created by an event (safety hazard flag, resolved, rejected, overdue, assigned, reassigned). It moves from Unread to Read when the user opens it. Notifications cannot be deleted and do not expire.</p>
<h2>4. Data flow diagram (Level 0)</h2>
<p><a href="https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/DfdLevel0.png?raw=true">DFD Level 0</a></p>
<p>The system is one process. It exchanges data with six external entities: Complainant, Maintenance Staff, Maintenance Supervisor, IUB Records, Message Delivery Service, and University Administration.</p>
<h2>Change log</h2>
<p>See the [[Change Log]] page.</p></body></html># Software Design Specification (SDS)

**Project:** FixIt Campus (Campus Complaint & Maintenance System)
**Version:** 1.2 (November 2026)
**Full document (PDF):** [[SDS.pdf](https://github.com/aalzubair/fixit-campus/blob/main/docs/sds/SDS.pdf)](https://github.com/aalzubair/fixit-campus/blob/main/docs/sds/SDS.pdf)
**LaTeX source:** [[sds.tex](https://github.com/aalzubair/fixit-campus/blob/main/docs/sds/sds.tex)](https://github.com/aalzubair/fixit-campus/blob/main/docs/sds/sds.tex)
**Diagram sources (PlantUML):** [[docs/diagrams](https://github.com/aalzubair/fixit-campus/tree/main/docs/diagrams)](https://github.com/aalzubair/fixit-campus/tree/main/docs/diagrams)
**Changes to this document:** [[Change Log]]

The SDS describes how the system behaves, based on the requirements in the [[SRS]]. It has four parts: use case narratives, the use case diagram, state diagrams, and the data flow diagram.

## 1. Use case narratives
One narrative per functional requirement, with a main success scenario and alternate flows.

| UC | Name | FR |
|---|---|---|
| UC-01 | Register Account | FR-01 |
| UC-02 | Log In | FR-02 |
| UC-03 | Log Out | FR-03 |
| UC-04 | Reset Password | FR-04 |
| UC-05 | View Notifications | FR-05 |
| UC-06 | Submit Complaint | FR-06 |
| UC-07 | Detect Duplicate Complaints | FR-07 |
| UC-08 | Flag Safety Hazard | FR-08 |
| UC-09 | Track Complaint Status | FR-09 |
| UC-10 | Reopen Complaint | FR-10 |
| UC-11 | Filter Complaint List | FR-11 |
| UC-12 | Accept Complaint | FR-12 |
| UC-13 | Resolve Complaint | FR-13 |
| UC-14 | View Location History | FR-14 |
| UC-15 | Escalate Overdue Complaint | FR-15 |
| UC-16 | Monitor Complaints | FR-16 |
| UC-17 | Assign Complaint | FR-17 |
| UC-18 | Generate Resolution-Time Report | FR-18 |
| UC-19 | Generate Frequency Report | FR-19 |
| UC-20 | Reject Complaint | FR-20 |
| UC-21 | Browse Existing Complaints | FR-21 |

Every login also checks the IUB records: if the ID is no longer there, the login is rejected, and a changed role is applied (UC-02, change CR-02).

## 2. Use case diagram
The use case diagram is split into three parts.

**Part 1: account and notifications**
![[Use case diagram, part 1](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/UcAccountNotifications.png?raw=true)](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/UcAccountNotifications.png?raw=true)

**Part 2: complainants**
![[Use case diagram, part 2](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/UcComplainant.png?raw=true)](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/UcComplainant.png?raw=true)

**Part 3: maintenance and administration**
![[Use case diagram, part 3](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/UcMaintenanceAdministration.png?raw=true)](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/UcMaintenanceAdministration.png?raw=true)

Source of the whole diagram: [[UseCaseDiagram.puml](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/UseCaseDiagram.puml)](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/UseCaseDiagram.puml)

## 3. State diagrams

### 3.1 Complaint
![[Complaint state diagram](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/ComplaintStateDiagram.png?raw=true)](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/ComplaintStateDiagram.png?raw=true)

| From | To | Trigger and guard | FR |
|---|---|---|---|
| Start | Open | A complaint is submitted | FR-06 |
| Open | In Progress | Staff accepts it, or a supervisor assigns it | FR-12, FR-17 |
| In Progress | In Progress | A supervisor reassigns it | FR-17 |
| In Progress | Resolved | The assigned staff or a supervisor marks it Resolved | FR-13 |
| Resolved | Open | The complainant reopens it within 7 days, with a reason | FR-10 |
| Open / In Progress | Rejected | Staff or a supervisor rejects it with a reason | FR-20 |
| Resolved | End | 7 days pass without a reopening | FR-10 |
| Rejected | End | The complaint stays Rejected | FR-20 |

### 3.2 User account
![[User account state diagram](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/UserAccountState.png?raw=true)](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/UserAccountState.png?raw=true)

States: Pending Activation, Active, Locked. Five wrong passwords in a row lock the account for 15 minutes. Logging in and out changes the session, not the account state.

### 3.3 OTP
![[OTP state diagram](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/OtpState.png?raw=true)](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/OtpState.png?raw=true)

| From | To | Trigger and guard |
|---|---|---|
| Start | Valid | The system sends an OTP to the registered email or mobile number |
| Valid | Valid | Wrong OTP (attempt 1 or 2): rejected, the user can try again |
| Valid | Used | The correct OTP is entered within 5 minutes |
| Valid | Expired | 5 minutes pass without a correct OTP |
| Valid | Invalid | The 3rd wrong OTP, or a new OTP is requested (it cancels this one) |

Limit: 5 OTP requests in 15 minutes. Only one OTP is valid at a time.

### 3.4 Notification
![[Notification state diagram](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/NotificationState.png?raw=true)](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/NotificationState.png?raw=true)

A notification is created by an event (safety hazard flag, resolved, rejected, overdue, assigned, reassigned). It moves from Unread to Read when the user opens it. Notifications cannot be deleted and do not expire.

## 4. Data flow diagram (Level 0)
![[DFD Level 0](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/DfdLevel0.png?raw=true)](https://github.com/aalzubair/fixit-campus/blob/main/docs/diagrams/DfdLevel0.png?raw=true)

The system is one process. It exchanges data with six external entities: Complainant, Maintenance Staff, Maintenance Supervisor, IUB Records, Message Delivery Service, and University Administration.

## Change log
See the [[Change Log]] page.