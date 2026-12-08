# Meeting Minutes December 02, 2026

## Attendees:&#x20;

| Name               | Attendance | Role            | Voting Seat (Y/N) | Term         |
| ------------------ | ---------- | --------------- | ----------------- | ------------ |
| Kevin Hammond      | Yes        | Chair           | Y                 | October 2026 |
| Christian Taylor   | Yes        | Vice Chair      | Y                 | October 2026 |
| Tex McCutcheon     | Yes        | Secretary       | N                 | N/A          |
| Bosko Majdanac     | Yes        | Alt - Secretary | N                 | N/A          |
| Marcin Szamotulski | Yes        | Member/Seat     | Y                 | April 2028   |
| Alonzo Benavides   | Yes        | Member/Seat     | Y                 | April 2028   |
| Alexander Moser    | No         | Member/Seat     | Y                 | April 2028   |
| Ryan Wiley         | No         | Member/Seat     | Y                 | October 2026 |
| Leandros Holleman  | Yes        | Member/Seat     | Y                 | October 2026 |

Community/Other Attendees

* Bernard Sibanda
* Ken-Erik Ølmheim



**Recording:** [Technical Steering Committee - 2026/12/02 - Recording](https://drive.google.com/file/d/15bWvgtAI40NrMZ4HD58MtZFB9okvbbLw/view?usp=sharing)

**Transcript:** [Technical Steering Committee - 2026/12/02 - Transcript](https://docs.google.com/document/d/1JzUYuc6_l_JatU9NqthO_GLmTX_VUvS85hDMhlOIwt4/edit?usp=sharing)

**Chat Transcript:** [Technical Steering Committee - 2026/12/02 - Chat Transcript](https://drive.google.com/file/d/1MjSbMB2kD1WVJSWYHsZf_rEAmWLrA2Zw/view?usp=sharing)<br>

## Agenda 2nd December 2026

* Actions from the last meeting
* Dijkstra Hard Fork Status
* Constitutional Amendment (Dijkstra Guardrails)
* Plutus V4 Cost Model Settings
* Liner Leios
* Euler Scoping Working Group
* TSC Budget
* 2027 Budget and Objectives
* Q4 2026 / Q1 2027 report for the ISC
* Intersect Committee Review
* Upcoming Meetings
* AOB

## Decisions/Actions

**Decisions**

* **None:** Quorum not met.&#x20;
* **Deferral of Formal Ratifications:** Agreed to defer formal consensus decisions or handle them out-of-band / retroactively due to lack of quorum.

**Actions**

* **Roster Privacy (GDPR):** Hard Fork Working Group and Parameter Committee rosters publicly require verifying GDPR requirements and obtaining member consent.
* **WP3 Reviewer Form Launch:** Agreed to launch the WP3 technical reviewer intake form by the end of the week if no substantive feedback is raised in Slack, allowing refinements later if needed.
* **Holiday Meeting Cancellations:** Proposed and agreed (pending any objections) to cancel the TSC meetings scheduled for December 23, December 30, and January 6, making December 16 the final regular meeting of 2026.
* **Kevin:** Progress the Milestone Zero roster approvals immediately after the meeting to unblock payments for CIP editors.
* **Kevin:** Follow up with Jeff Watson (and re-raise with the relevant teams) regarding the Linear Leios timing model and clarify that allowing a zero parameter for the protocol-level off-switch is not scope creep.
* **Kevin:** Sync with Leandros and others on the details of the WP3 technical reviewer recruitment process.
* **Kevin:** Attend the upcoming budget working session briefly to help clarify budget items.
* **Alexander:** Reach out to Jeff Watson to clarify the TSC's intent behind the Linear Leios protocol off-switch.
* **Alexander:** Coordinate with colleagues at the Cardano Foundation (CF) to investigate European regulatory compliance risks (DORA/MiCA) for centralized exchanges affected by the Blockfrost shutdown.
* **Alexander:** Confirm the current participation roster for the Parameter Committee and finalize the outreach/payment documentation to begin recruiting new committee members.
* **Bosko:** Share the updated hard fork timeline (incorporating recent Hard Fork Working Group discussions) and add critical-path ecosystem tooling (such as Koios) to the risk register.
* **Terence:** Pass along the need for WP1 RFP report prefill information to Christian and Kevin.
* **Terence:** Confirm timing with Fergie (IO) for next week's dedicated post-quantum cryptography discussion session (at either 1:00 PM or 4:00 PM UTC) and instruct him to leave time for interactive discussion.
* **All TSC Members:** Review the WP3 technical reviewer form in Slack before the end of the week, consider applying to serve as paid technical reviewers, and attend the budget working session if available.

| Topic                                       | Discussion                                                                                                                                                                                                                                                                                                                                                                                         | Notes                                                                                                                                                                                                  |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Quorum & Meeting Opening                    | Kevin opened the December 2, 2026 Technical Steering Committee (TSC) meeting with four voting members present, which was insufficient for quorum. Christian confirmed he had no conflicts with Filecoin.                                                                                                                                                                                           | Formal decisions were deferred or marked for out-of-band/retroactive ratification unless more voting members joined later in the call.                                                                 |
| Milestone Zero & Roster Approvals           | Terence noted that approving committee rosters is required to fulfill Milestone Zero and unblock payments for CIP editors. Kevin and Terence debated whether to record a non-consensus approval in the minutes or ratify it out-of-band.                                                                                                                                                           | Kevin committed to progressing the roster approvals immediately following the meeting so editor payments are not delayed.                                                                              |
| Dijkstra Hard Fork Release Status           | Bosko reported that node version 11.2.4 is awaiting final PR merges for tagging and pre-release, while 11.3 is estimated to take 1–2 weeks for pre-release and \~3 weeks to reach 12.0. Kevin cautioned that this timeline assumes zero obstacles and that missing the 1-week integration window puts a 2026 Preview testnet hard fork at high risk.                                               | If 11.3 is completed ahead of schedule, remaining work on the 11.2 release family will be dropped.                                                                                                     |
| Constitution & Governance Actions           | Bosko shared that Constitution v7 was uploaded to CIP with updated placeholder values, and v8 is expected to be the final version. Following the Hard Fork Working Group call, new Constitution and guardrail governance actions were submitted to both DextraNet and Preview.                                                                                                                     | Bosko noted he lacked the technical capacity to independently validate the v7 changes and was relying on updates from Carlos and CIP editors.                                                          |
| Parameter Committee & Off-Switch Guardrails | Kevin requested updates on guardrails and timing model - Linear Leios. Alexander confirmed, Parameter Committee favors implicit emergency off-switches (e.g., BLS key deregistrations) and allowing a zero block size rather than strict programmatic minimums, relying on social guardrails and Constitutional Committee voting.                                                                  | Kevin noted the TSC previously voted for a protocol-level off-switch and will clarify with Jeff Watson that allowing a zero parameter is not scope creep; Alexander also offered to reach out to Jeff. |
| Linear Leios Step Increases & Min Margin    | Alexander explained that the Parameter Committee supports larger step increases and flexible minMargin/minFee parameters—provided both are not set to zero simultaneously—to avoid overly restrictive guardrails. Kevin raised concerns that pools with high operating costs might need margins above the proposed 20% cap to break even.                                                          | Alexander argued that excessively high margins threaten network security by removing delegation incentives, though both agreed on preventing minMargin and minFee from hitting zero at the same time.  |
| Linear Leios Benchmarking & Cost Models     | Kevin emphasized the need for a Linear Leios timing/cost model and worst-case stress testing on a benchmarking/tracing cluster rather than relying solely on Musashi test results. Regarding the Plutus cost model, Kevin confirmed he provided a non-critical analysis to the Parameter Committee that does not block the hard fork.                                                              | Alexander noted that gated, conservative step increases mitigate DoS risks, though Kevin maintained that empirical stress-test evidence is still required before deployment.                           |
| Blockfrost Shutdown & Infrastructure Risks  | Bosko announced that Blockfrost is shutting down (Preview in mid-December, Mainnet in late January) and pointing users to Demeter. Alexander warned of single-point-of-failure risks if Koios becomes unsustainable and suggested reviving the decentralized Icebreaker model, while Ken-Erik highlighted regulatory compliance risks (DORA/MiCA) for European exchanges switching data providers. | Bosko will add critical path tooling (such as Koios) to the risk register, and Alexander will ask the Cardano Foundation to investigate exchange compliance impacts.                                   |
| Future Hard Forks (Euler) Working Group     | Kevin reported that a new working group chaired by Sam Leathers, with Marcin as TSC lead, held its kickoff meeting to scope Euler and future hard forks. The group will prioritize open CIPs based on ecosystem demand and implementation feasibility.                                                                                                                                             | A follow-up meeting is scheduled in two weeks, and the Product Committee is actively pushing to assess demand for open proposals.                                                                      |
| TSC Budget: WP3 Review Cycle                | Leandros and Terence prepared a questionnaire/form for the WP3 technical review pilot, which will run until September 2027 (or until funds are exhausted) to support the Intersect NCL call for proposals opening around January 13. Kevin urged TSC members to consider applying as paid reviewers.                                                                                               | TSC members will review the form in Slack, aiming to go live by the end of the week and build a reviewer pool by the end of 2026.                                                                      |
| TSC Budget: WP1 & WP2 Rosters               | Terence noted he is still awaiting prefill information from Christian for the first two WP1 RFP reports. For WP2, Kevin drafted initial rosters for the Hard Fork Working Group and Parameter Committee (excluding IOG, CF, and Intersect staff) and asked Alexander to finalize the Parameter Committee list and begin recruiting.                                                                | Kevin rejected Terence's recommendation to make the rosters public immediately due to GDPR personal data constraints without prior member consent.                                                     |
| Post-Quantum Crypto & Holiday Schedule      | Due to an Intersect AMM conflict on December 9, Terence is coordinating with Fergie (IO) to host a dedicated, interactive session on post-quantum cryptography at either 1:00 PM or 4:00 PM UTC next week. Kevin proposed canceling TSC meetings on December 23, December 30, and January 6.                                                                                                       | December 16 will serve as the final regular TSC meeting of 2026; Terence asked members to attend an upcoming budget working session.                                                                   |
