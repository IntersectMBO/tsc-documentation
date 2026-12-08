# Meeting Minutes November 18, 2026

## Attendees:&#x20;

| Name               | Attendance | Role            | Voting Seat (Y/N) | Term         |
| ------------------ | ---------- | --------------- | ----------------- | ------------ |
| Kevin Hammond      | Yes        | Chair           | Y                 | October 2026 |
| Christian Taylor   | Yes        | Vice Chair      | Y                 | October 2026 |
| Tex McCutcheon     | Yes        | Secretary       | N                 | N/A          |
| Bosko Majdanac     | Yes        | Alt - Secretary | N                 | N/A          |
| Marcin Szamotulski | Yes        | Member/Seat     | Y                 | April 2028   |
| Alonzo Benavides   | Yes        | Member/Seat     | Y                 | April 2028   |
| Alexander Moser    | Yes        | Member/Seat     | Y                 | April 2028   |
| Ryan Wiley         | No         | Member/Seat     | Y                 | October 2026 |
| Leandros Holleman  | Yes        | Member/Seat     | Y                 | October 2026 |

Community/Other Attendees

* Carlos Lopez de Lara
* Ken Erik Ølmheim
* Lorenzo Bruno
* Sebastian Nagel
* Thomas Lindseth



**Recording:** [Technical Steering Committee - 2026/11/18 - Recording](https://drive.google.com/file/d/1wqJVslkr9oMHmQFgoT_GALI2TEYil7sx/view?usp=sharing)

**Transcript:** [Technical Steering Committee - 2026/11/18 - Transcript](https://docs.google.com/document/d/1s5x9o6zHHOFwcdD7lPiu3uyLkiHjguKGnoDJSHTanDg/edit?usp=sharing)

**Chat Transcript:** [Technical Steering Committee - 2026/11/18 - Chat Transcript](https://drive.google.com/file/d/1_EtoCwp2xViKTj6MuuSh9pKV4BCuC3UE/view?usp=sharing)

## Agenda 18th November 2026

* Budget Process Feedback
* Actions from the last meeting
* Confirm Parameter Committee Roster
* Confirm HFWG Roster
* Dijkstra Hard Fork Status
* Dijkstra Hard Fork Timeline
* Constitutional Amendment (Dijkstra Guardrails)
* Linear Leios SPO Economics and Off Switch (Vote Needed)
* Node Diversity Workshop - Recap
* Euler Scoping Working Group
* TSC Budget
* Parameter Committee
* Intersect Committee Review
* AOB

## Decisions/Actions

**Decisions**

* **Min-UTXO RFP Selection Process:** Approved a process where Alexander will shortlist the top three research proposals, Alonzo will review them to help make the final selection, and the Committee will accept their choice.
* **Linear Leios Protocol Guardrail Motion (Passed 4–0–2):** Voted to recommend allowing 0 as a valid exception outside the normal minimum-to-maximum parameter range for endorser block size in the protocol guardrails as a protocol-level off-switch, acknowledging it may require manual Constitutional Committee verification.
* **Hard Fork Working Group Open Call:** Agreed to open applications generally for the Hard Fork Working Group, as no existing members had applied during the preferential window.
* **WP1 Expense Reimbursement Cap:** Established the principle that the $2,000 expense reimbursement limit for Node Diversity workshop attendees may be exceeded on a case-by-case basis rather than enforced as a rigid rule.
* **WP1 Research RFP Timing:** Agreed to issue the open calls for the SPO economics and post-quantum cryptography research reports immediately rather than waiting for the December post-quantum cryptography session.

**Actions**

* **Christian:** Chair next week's TSC meeting while Kevin is away, respond to Lorenzo's Slack message, and follow up on issuing the RFP call for the SPO economics report.
* **Alexander:** Cover next week's Parameter Committee meeting, narrow the Min-UTXO RFP submissions down to a top three for Alonzo to review, and send the Parameter Committee attendance roster to Kevin.
* **Alonzo:** Review the top three Min-UTXO RFP proposals once shortlisted by Alexander to finalize the researcher selection.
* **Kevin:** Hold the action item regarding the Paris team, coordinate with Bosko on launching the Hard Fork Working Group open call, certify the Hard Fork Working Group and Parameter Committee rosters via Slack once received, sync with Lorenzo and Leandros on Intersect budget evaluation timelines, and launch the WP3 technical reviewer call early next week.
* **All Committee Members:** Asynchronously review the 2027 high-level objectives document shared by Lorenzo for Pillar 1 (Infrastructure and Research Excellence) and Pillar 3 (Governance).
* **Leandros & Terence:** Finish building and testing the WP3 reviewer submission form by the end of the week, and sync with Kevin and Lorenzo on the proposal evaluation timeline.
* Terence: Check the status of WP1 Milestone 0 during tomorrow's meeting, and process WP2 Milestone 0 once Kevin certifies the rosters in Slack.
* **Bosko:** Send recent Hard Fork Working Group meeting attendance lists to Kevin so he can certify the roster.

| Topic                                        | Discussion                                                                                                                                                                                                                                                       | Notes                                                                                                                                                                                                                                                                               |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Meeting Schedule & Daylight Saving           | Alonzo noted that the recent Daylight Saving Time shift moved the meeting to 7:00 AM local time, creating scheduling friction. Kevin suggested discussing a one-hour shift privately after the call.                                                             | Six voting members were confirmed present for the November 18, 2026 meeting, establishing quorum.                                                                                                                                                                                   |
| Next Week's Meeting Coverage                 | Kevin announced he will be away from Wednesday to Friday next week. Christian agreed to chair the Technical Steering Committee (TSC) meeting, and Alexander will cover the Parameter Committee meeting.                                                          | All voting members confirmed there were no additional items to add to the prepared agenda.                                                                                                                                                                                          |
| Intersect Budget Process & 2027 Objectives   | Lorenzo presented a proposal for a structured Net Change Limit (NCL) divided into domains, asking the TSC to asynchronously review 2027 high-level objectives for Pillar 1 (Infrastructure and Research Excellence) and Pillar 3 (Governance).                   | Kevin raised concerns that a December NCL submission could disadvantage Intersect applicants compared to those going directly on-chain in January. Lorenzo agreed to sync with Kevin and Leandros to align timelines.                                                               |
| Min-UTXO Research RFP                        | Alexander reported receiving 11 proposals for the Min-UTXO reduction RFP, ranging from 3,000 to 60,000 ADA, noting the high quality of submissions.                                                                                                              | Alexander will narrow the submissions to a top three, Alonzo will review them to help make the final selection, and the committee will ratify their choice before Christmas.                                                                                                        |
| Node 11.2 & 11.3 Release Status              | Bosko and Sebastian detailed the node release pipeline: Node 11.2.3 is pending to resolve a conformance issue for mainnet readiness, while Node 11.3 will introduce minimum viable linear Leios with roughly 10,000 lines of consensus code remaining to review. | Alonzo and Sebastian noted that remaining 11.3 work involves significant integration testing, audit fixes, and consensus scheduling logic rather than minor updates.                                                                                                                |
| Linear Leios Protocol Off-Switch             | Alexander, Kevin, Alonzo, and Sebastian debated whether to allow a protocol-level off-switch for linear Leios by permitting the maximum endorser block size parameter to be set to 0, alongside rapid BLS key deregistration by Stake Pool Operators (SPOs).     | Motion Passed (4 in favor, 0 against, 2 abstentions): The TSC recommends allowing 0 as a valid exception outside the normal minimum-to-maximum range for endorser block size in the protocol guardrails, acknowledging it may require manual Constitutional Committee verification. |
| Work Package 3 (WP3) Reviewer Pool           | Leandros confirmed the WP3 documentation is finalized and he is building the submission form with Terence, aiming to finish by the end of the week.                                                                                                              | Kevin plans to launch the open call for technical reviewers early next week and publicize it via the Node Diversity workshop list ahead of the January 2027 application influx.                                                                                                     |
| Work Package 2 (WP2) Rosters & Milestone 0   | Terence explained that WP2 Milestone 0 funding is held up pending confirmation of current rosters for the Parameter Committee and Hard Fork Working Group. Bosko confirmed no existing Hard Fork members had applied yet.                                        | Bosko and Alexander will send recent meeting attendance lists to Kevin so he can certify the rosters via Slack for Terence, followed by an open call for new working group members.                                                                                                 |
| Work Package 1 (WP1) Expense Limit Precedent | Kevin asked the committee whether to strictly enforce the $2,000 expense reimbursement cap for the three candidates approved to attend the Node Diversity workshop, as one candidate's expenses exceeded the limit.                                              | With no votes in favor of rigid enforcement and one vote against a strict cap, Kevin established the principle that the $2,000 limit may be exceeded on a case-by-case basis rather than as a blanket rule.                                                                         |
| WP1 Research Reports Commissioning           | Kevin reviewed the status of upcoming WP1 research commissions, including reports on SPO economics and post-quantum cryptography.                                                                                                                                | The committee will issue the open calls immediately—without waiting for the December session on post-quantum crypto—using the RFP process prototyped by Alexander.                                                                                                                  |
| Constitutional Amendment Process             | Kevin shared updates from the prior day's working group meeting regarding the constitutional amendment timeline.                                                                                                                                                 | The group decided against rushing a go/no-go decision, opting to wait for pending changes and Parameter Committee feedback before scheduling an on-chain vote around the year-end holidays.                                                                                         |
