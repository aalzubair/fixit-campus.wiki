# UI Design F5 F6

Wireframes by **Puja Sur** for Feature 5 (Staff actions) and Feature 6 (Supervisor). Badges, buttons and the navbar follow the team reference **06 Components**.

- **Figma (view only):** https://www.figma.com/design/7rvyD75rzQQeqDnFvZbsOH/Campus-Complaint-UI---F5-Staff---F6-Supervisor--Puja-
- **PNG files in the repo:** `docs/ui-design/20 ... 28` (PR #9)
- **Requirements covered:** FR-11, FR-12, FR-13, FR-14, FR-20 (F5) and FR-15, FR-16, FR-17 (F6)

## 1. F5 – Staff actions (FR-11 to 14, FR-20)

**Complaint list**

<img width="1280" alt="20 F5 Staff Complaint List" src="https://github.com/user-attachments/assets/f44d3f3a-9242-46b7-8e38-dba7361d75c7" />

*20 F5 Staff Complaint List: filter by status, category, location and assignee; Safety Hazard complaints always appear first and Overdue complaints are flagged.*

**Accept**

<img width="1280" alt="21 F5 Accept Complaint" src="https://github.com/user-attachments/assets/77d1fc03-38d8-49f4-9cc9-b104902661bf" />

*21 F5 Accept Complaint: an Open complaint; the staff member accepts it, it moves to In Progress and is assigned to them.*

<img width="1280" alt="21b F5 Accepted Success" src="https://github.com/user-attachments/assets/75f3b9db-1dd2-4539-8156-486e75277aae" />

*21b F5 Accepted Success: success message after accepting.*

**Resolve**

<img width="1280" alt="22 F5 Complaint Detail" src="https://github.com/user-attachments/assets/45c90ef0-1887-4c93-a943-3ef938f897f2" />

*22 F5 Complaint Detail: an In Progress complaint assigned to me: Mark as Resolved or Reject.*

<img width="1280" alt="22b F5 Resolve Not Assigned Error" src="https://github.com/user-attachments/assets/37575470-9a55-431d-a3c6-b19ad17266f2" />

*22b F5 Resolve Not Assigned Error: another staff member tries to resolve: "Only the assigned staff member or a supervisor can resolve this complaint." (FR-13)*

<img width="1280" alt="22c F5 Resolved Success" src="https://github.com/user-attachments/assets/7eebde49-ffc1-4d71-9bf3-1a1242913cc2" />

*22c F5 Resolved Success: success message after resolving; the complainant and followers are notified.*

**Reject**

<img width="1280" alt="23 F5 Reject Complaint" src="https://github.com/user-attachments/assets/f0d576a7-42c7-4d16-a19b-5d807b378892" />

*23 F5 Reject Complaint: reject popup; a reason is required and the complainant will see it.*

<img width="1280" alt="23b F5 Reject Reason Missing" src="https://github.com/user-attachments/assets/31583283-d264-4f0b-8713-4b0cc57a571a" />

*23b F5 Reject Reason Missing: error: the reason box is empty.*

<img width="1280" alt="23c F5 Reject Not Assigned Error" src="https://github.com/user-attachments/assets/176cff93-da80-4198-92cf-577e57e11f15" />

*23c F5 Reject Not Assigned Error: another staff member tries to reject: "Only the assigned staff member or a supervisor can reject this complaint."*

<img width="1280" alt="23d F5 Rejected Success" src="https://github.com/user-attachments/assets/ba319d8a-edd1-42c3-a69f-2d9830060422" />

*23d F5 Rejected Success: the complaint shows the Rejected status and the reason.*

**Location history**

<img width="1280" alt="24 F5 Location History" src="https://github.com/user-attachments/assets/5d3ccacf-1782-42fe-9f8b-b09d13469d15" />

*24 F5 Location History: all past complaints at one location, including rejected ones, so staff can see what was already checked.*

## 2. F6 – Supervisor (FR-15 to 17)

<img width="1280" alt="25 F6 Supervisor Dashboard" src="https://github.com/user-attachments/assets/bce973a2-5d01-4035-bd14-d60225bf69c1" />

*25 F6 Supervisor Dashboard: counts of Open, In Progress, Overdue (48h+) and Safety Hazard complaints, filters, Overdue only, and pagination.*

<img width="1280" alt="25b F6 Rejected Complaints" src="https://github.com/user-attachments/assets/c573c74c-b939-4703-9729-1d9936dfd57b" />

*25b F6 Rejected Complaints: filter by Rejected: each complaint with its reason, who rejected it and the date (FR-16).*

<img width="1280" alt="25c F6 No Matches" src="https://github.com/user-attachments/assets/b3cb3a9b-08f8-4a29-bfa9-9ef89e8ffafa" />

*25c F6 No Matches: "No complaints match your filters." when no complaint matches (FR-16).*

<img width="1280" alt="26 F6 Overdue Notification" src="https://github.com/user-attachments/assets/ad867f46-67d4-49cf-8970-5d093930967b" />

*26 F6 Overdue Notification: notifications about Safety Hazard and Overdue complaints.*

<img width="1280" alt="27 F6 Assign Complaint" src="https://github.com/user-attachments/assets/da026241-2714-42a7-86af-c69dfe3cff7c" />

*27 F6 Assign Complaint: pick a staff member; the list shows how many active complaints each one has.*

<img width="1280" alt="27b F6 Assign Error" src="https://github.com/user-attachments/assets/3a0b4bc8-03c2-4b27-9876-a028acb5f08d" />

*27b F6 Assign Error: error: no staff member selected.*

<img width="1280" alt="28 F6 Reassign Complaint" src="https://github.com/user-attachments/assets/9b190488-c24d-4924-a8d5-3dda9d81efd8" />

*28 F6 Reassign Complaint: shows the current assignee, who is disabled in the list; both staff members are notified.*
