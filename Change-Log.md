<html><head></head><body><h1>Change Log</h1>
<p>Every change to the requirements or design is recorded here: what changed, why, and which items were updated to stay consistent.</p>

ID | Date | Raised by | Reason | Change | Items affected | Status
-- | -- | -- | -- | -- | -- | --
CR-01 | 27-28 Oct 2026 | Abdullah Al Zubair | The OTP rules were too loose | A wrong OTP can be re-entered twice; the 3rd wrong attempt makes the OTP invalid. A new OTP request cancels the earlier OTP. | SRS: FR-01, FR-04, glossary. SDS: UC-01, UC-04, OTP state diagram, user account state diagram | Done
CR-02 | 12 Nov 2026 | Instructor (question in class) | A person who has left the university (graduated, resigned, retired) could still log in after years even if the ID is removed from the IUB records | The IUB records are checked at every login. If the ID is gone, the login is rejected. If the role changed, the new role is used. Reset password also sends nothing for such an ID. | SRS: Product scope (out of scope), Risk 4, Assumption 6, FR-02 (Confirmation 7 and 8), FR-04 (Confirmation 8). SDS (now version 1.2) and SRS (now version 1.1), including both title pages: UC-02, UC-04. Use case diagram 1: UC-02 linked to IUB Records. UI: frame 03e Login inactive | SRS, SDS, use case diagram and UI done; code and tests pending


<h2>How a change is handled</h2>
<ol>
<li>A change is raised (by the team or the instructor).</li>
<li>The team agrees on it (meeting or Discord).</li>
<li>The requirements (SRS) are updated first, then the design (SDS and diagrams).</li>
<li>We check that every related item says the same thing (wording, numbers, messages).</li>
<li>The change is committed and recorded in this log.</li>
</ol></body></html>