# Meeting Minutes December 16, 2026

## Attendees:&#x20;

| Name               | Attendance | Role            | Voting Seat (Y/N) | Term         |
| ------------------ | ---------- | --------------- | ----------------- | ------------ |
| Kevin Hammond      | Yes        | Chair           | Y                 | October 2026 |
| Christian Taylor   | No         | Vice Chair      | Y                 | October 2026 |
| Tex McCutcheon     | No         | Secretary       | N                 | N/A          |
| Bosko Majdanac     | Yes        | Alt - Secretary | N                 | N/A          |
| Marcin Szamotulski | Yes        | Member/Seat     | Y                 | April 2028   |
| Alonzo Benavides   | Yes        | Member/Seat     | Y                 | April 2028   |
| Alexander Moser    | No         | Member/Seat     | Y                 | April 2028   |
| Ryan Wiley         | Yes        | Member/Seat     | Y                 | October 2026 |
| Leandros Holleman  | Yes        | Member/Seat     | Y                 | October 2026 |

Community/Other Attendees

* Ken-Erik Ølmheim
* Nicolas Cerny
* Sebastian Nagel
* Thomas Lindseth



**Recording:** [Technical Steering Committee - 2026/12/16 - Recording](https://drive.google.com/file/d/1n6CjgTFXJUBnkDKf1V-BkvkV0fxFZN-r/view?usp=sharing)

**Transcript:** [Technical Steering Committee - 2026/12/16 - Transcript](https://docs.google.com/document/d/1F2_NcFqDDTzmduzl8YKUXzv91OgwgnDWXLZSb-8GBSs/edit?usp=sharing)

**Chat Transcript:** [Technical Steering Committee - 2026/12/16 - Chat Transcript](https://drive.google.com/file/d/1SMCKhGjmhG9HbnxsLT7G0_iEm0YTDx7d/view?usp=sharing)

## Agenda 16th December 2026

* Actions from the last meeting
* TSC Session on Post-Quantum Crypto (9 Dec)
* New PQC working group
* Euler Scoping WG
* Intersect NCL
* TSC Budget
* Dijkstra Hard Fork
* Confirm meeting schedule
* CAP-12: Dijkstra constitutional amendment (Decision Needed)
* AOB

## Decisions/Actions

**Decisions**

* **Cancel the January 6, 2027 TSC meeting:** The committee agreed to cancel the first scheduled meeting of 2027; the next meeting will be held on January 13, 2027.
* **Conditionally ratify the CAP12 constitutional amendment (Option B):** Rather than ratifying the proposal unmodified, the committee decided to require sign-off from both the Security Council and the Parameter Committee, ensuring no showstoppers remain.
* **Recommend delaying CAP12 on-chain submission until January:** The committee voted 5 Yes, 0 No, 0 Abstain to recommend that Intersect submit the constitutional amendment during the week beginning January 4, 2027 (**assuming all criteria are met**), rather than before Christmas.

**Actions**

* **Kevin & Bosko:** Sync offline after the meeting to share the required information and unblock the Milestone Zero roster/audit sign-offs so payments for the parameter committee and CIP editors can proceed.
* **Bosko (with Tex):** Verify the meeting for January 6, 2027 is cancelled and confirm the January 13, 2027 meeting date.
* **Kevin:** Present the current CAP12 version to the Security Council meeting later in the day for review.
* **Committee Members (Out-of-band):** Confirm offline approval to promote the constitutional amendment on pre-prod once Security Council and Parameter Committee concerns are addressed.
* **Kevin & Committee Members:** Conduct an out-of-band vote on the circulated remit/charter to formally establish the new Post-Quantum Resistance Working Group ahead of 2027.
* **Committee Members:** Review and vote on the pending WP1 travel applications in Slack.
* **Leandros:** Locate the live WP3 application form link in Slack and post it to the group along with accompanying descriptive text immediately after the call.
* **Bosko:** Pick up Leandros's WP3 text and link to include it in this week's Intersect technical update bulletin.
* **Committee Members / Group:** Publicize the WP3 reviewer application form via Slack, mailing lists, Twitter, and expert groups (TSC, OSC, hard fork working group, parameter committee) to recruit 1–2 additional reviewers by early January.
* **Intersect / Communications (General Noted Action):** Clearly communicate the recent CIP-159 (zero withdrawals) operational variation to the community so developers are not caught off guard.

| Topic                                   | Discussion                                                                                                                                                                                                                                                                                                                                                                         | Notes                                                                                                                                                                                                                                                       |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Milestone Zero Rosters & Audit          | Kevin proposed ratifying the Milestone Zero rosters for WP2 and addressed audit questions regarding publishing rosters and collecting conflict of interest statements. He noted that since no members are currently being funded, these requirements are already satisfied. The contract sign-off issue has been passed to Intersect.                                              | Absence of the hard fork working group roster is currently blocking payments for the parameter committee and CIP editors. Kevin and Bosko will sync offline to resolve the remaining administrative blockers.                                               |
| 2026/2027 Meeting Schedule              | The group noted this is the final scheduled TSC meeting of 2026 and discussed canceling the first meeting of 2027 (January 6).                                                                                                                                                                                                                                                     | Agreed to cancel the January 6 meeting. The next scheduled TSC meeting will be held on January 13, 2027.                                                                                                                                                    |
| CAP12 Status & Constitutional Amendment | Kevin summarized the hard fork working group's vote (15 in favor, 2–3 abstaining, none against) to push the constitutional amendment to pre-prod and mainnet before Christmas. However, the V10 text is pending minor descriptive tweaks from Carlos (to become V11) and an outstanding Security Council review later today.                                                       | Thomas clarified that Carlos's upcoming edits only affect the CAP description, not the constitution text itself. Ryan raised concerns about hardcoded values for the minpool margin parameter and including a Dijkstra transition plan in the constitution. |
| Ratification Options & Holiday Timing   | The committee debated whether to ratify the working group's recommendation immediately, ratify conditionally based on Security Council and Parameter Committee feedback, or defer until January. Thomas and Nicolas warned that submitting a governance action requiring a 75% threshold over the holidays puts it at high risk of failing due to low staff and DRep availability. | Bosko noted that submitting next week (e.g., December 22) only saves roughly 1.5 epochs compared to waiting until after the holidays. The group separated the technical ratification decision from the submission timeline.                                 |
| CAP12 Voting & Outcomes                 | After an initial split vote and discussion, the committee held separate votes on ratification conditions and the submission date.                                                                                                                                                                                                                                                  | Decision: Conditionally ratified (Option B), pending Security Council and Parameter Committee sign-off with no showstoppers. Decision: Voted 5–0 in favor of recommending Intersect submit the amendment the week beginning January 4, 2027.                |
| Pre-Prod Constitution                   | Kevin proposed aligning the pre-prod constitution with the mainnet version to maintain consistent guardrails across networks.                                                                                                                                                                                                                                                      | Since Ryan dropped off to handle an incident, quorum was lost. Pending offline confirmation, no objections were raised to promoting the change on pre-prod once Security Council and Parameter Committee concerns are addressed.                            |
| Node Releases (11.2.4 & 11.3)           | Bosko reported that Node 11.2.4 is running pre-release benchmarks and is expected to be marked mainnet-ready this week. It supports LSM for block production and reduces memory usage to 8 GB. Node 11.3 PRs and reviews are progressing well, though a tagging date is uncertain.                                                                                                 | Everyone is encouraged to update to 11.2.4 once released to support SPOs and progress toward the Dijkstra hard fork.                                                                                                                                        |
| SIP 159 (Zero Withdrawals)              | Bosko noted a PR was recently raised and merged quickly for CIP-159 regarding zero withdrawals. Kevin explained this allows Plutus scripts to perform withdrawals from the rewards pot at any time to keep dApp logic functioning.                                                                                                                                                 | The variation in CIP-159 operation must be clearly communicated to the community so developers are not caught off guard.                                                                                                                                    |
| Dijkstra Hard Fork Timeline             | Kevin noted that Node 12.0 needs to be a battle-tested version of 11.3 with complete benchmarking. Discussions with the performance and tracing team revealed there are still benchmarking gaps.                                                                                                                                                                                   | A Q1 2027 hard fork is only technically possible if a hard-forkable Node 12.0 is released by early January; otherwise, it will slip to Q2 or Q3 2027.                                                                                                       |
| Post-Quantum Workshop & Working Group   | Kevin recapped the December 9 post-quantum session (\~100 participants). While the NSA raised threat levels for certain cryptographic curves, there is no immediate weakness, though prioritization is needed. An in-person workshop is planned in Edinburgh for January 2027.                                                                                                     | Kevin circulated a remit to form a new Post-Quantum Resistance Working Group and will hold an out-of-band vote to confirm its charter ahead of 2027.                                                                                                        |
| Euler Scoping Group                     | Marcin reported that the group focused heavily on post-quantum implications (larger signatures leading to larger headers/blocks affecting network delta security). They also discussed Ledger HD and potential stop-gap solutions for post-quantum crypto.                                                                                                                         | Adam is compiling a list of open CIPs to prioritize what actually supports end users and avoids "busy work." The group will revisit and potentially propose small updates to the 2030 objectives.                                                           |
| TSC Budget (WP1 & WP3)                  | Kevin reminded members to vote on pending WP1 travel applications in Slack. For WP3, Intersect kicked off the 2027 budget round with a 520 million ADA Net Change Limit (NCL) proposal, which is receiving negative feedback from some DReps.                                                                                                                                      | The committee needs to prepare its review team for incoming budget applications.                                                                                                                                                                            |
| WP3 Application Form & Publicity        | Leandros confirmed the WP3 application form is live and ready, requiring 1–2 additional volunteers to help review applicants for transparency.                                                                                                                                                                                                                                     | Leandros will share the form link and accompanying text in Slack after the call. Bosko will work to include it in this week's Intersect technical update bulletin, and it will be publicized via Slack, mailing lists, and Twitter.                         |
