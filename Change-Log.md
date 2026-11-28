<html><head></head><body><h1>Change Log</h1>
<p>Every change to the requirements or design is recorded here: what changed, why, and which items were updated to stay consistent.</p>

ID | Date | Raised by | Reason | Change | Items affected | Status
-- | -- | -- | -- | -- | -- | --
CR-01 | 27-28 Oct 2026 | Abdullah Al Zubair | The OTP rules were too loose | A wrong OTP can be re-entered twice; the 3rd wrong attempt makes the OTP invalid. A new OTP request cancels the earlier OTP. | SRS: FR-01, FR-04, glossary. SDS: UC-01, UC-04, OTP state diagram, user account state diagram | Done
CR-02 | 12 Nov 2026 | Instructor (question in class) | A person who has left the university (graduated, resigned, retired) could still log in if the ID is removed from the IUB records | The IUB records are checked at every login. If the ID is gone, the login is rejected. If the role changed, the new role is used. Reset password also sends nothing for such an ID. | SRS: Product scope (out of scope), Risk 4, Assumption 6, FR-02 (Confirmation 7 and 8), FR-04 (Confirmation 8). SDS (now version 1.2) and SRS (now version 1.1), including both title pages: UC-02, UC-04. Use case diagram 1: UC-02 linked to IUB Records | SRS, SDS, and use case diagram done; code and tests pending
CR-03 | 24 Nov 2026 | Abdullah Al Zubair | While reviewing the UI designs (pull request #9), the SRS asked for a name (FR-16, FR-20), but the IUB records had no name | The IUB records now also hold the name of each member. The name is copied into the account at registration and at every login. See "CR-03 details" below. | SRS v1.2: Product scope, Operating Environment, Constraints, Assumptions. SDS v1.3: UC-01, DFD Level 0 | PR #10 (code), #11 (docs) | Done |

## CR-03 details

While reviewing Puja's UI designs (pull request #9), Abdullah saw that the SRS asks for a name (FR-16, FR-20, and "the reporter's name" in FR-07 and FR-21), but the IUB records had only ID number, role, email, and mobile number, so the system had no source for a name. In the team meeting of 23 November, we considered four options: (A) ask for the name at registration, which would not be verified and would change FR-01 and the Register screens; (B) change "name" to "ID number" in the SRS and SDS, which would change six places and force Jannatun and Puja to redraw their designs; (C) keep the SRS and write a known limitation, which leaves the SRS and the code different; and (D) add the name to the IUB records. We chose (D) because the name is verified, no design changes, and the code change is small; (C) was the fallback if D was not merged by Thursday 26 November. Option (D) changed the code (pull request 10: the name is read from the records, copied into the account at registration and at every login, and shown in the navbar); the documents (SRS version 1.2, SDS version 1.3, the data flow diagram, and the removal of the old copy of the SDS) are in pull request 11. After the reviewer's comments, two fixes were made in pull request 10: an empty member name is rejected, and last_name is cleared when the name is copied (243 tests pass).

<h2>How a change is handled</h2>
<ol>
<li>A change is raised (by the team or the instructor).</li>
<li>The team agrees on it (meeting or Discord).</li>
<li>The requirements (SRS) are updated first, then the design (SDS and diagrams).</li>
<li>We check that every related item says the same thing (wording, numbers, messages).</li>
<li>The change is committed and recorded in this log.</li>
</ol></body></html>