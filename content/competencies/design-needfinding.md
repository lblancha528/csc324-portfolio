---
title: "Design: Needfinding"
weight: 5
date: 2026-11-09
draft: false
---

{{< notes >}}
**PM, Dec 4:** Not discussed. Make sure it cites no fictional interviews. PM said to take the fictional section out of the study doc.
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**STATUS: ✅ Draft done (Dec 3).** No XXX left. Reread it later to check that it cites only real interviews.

**Not discussed with PM yet.**

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- What techniques did you use to discover user needs?
- What did you learn that you didn't know beforehand?

**Evidence found:** `docs/needfinding-and-ideation.md` §2.1, lines 17–92 ("Oskar's Interviews and Observation", 3 participants).

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **⚠️ Check before citing.** `docs/GrinnSkill Post-MVP User Study.md` (your commit b6bb1ca7, Nov 13):
  - The "Sprint 2.1 MVP User Study" section (lines 117–215) ends with line 217: "These are fictional interview notes for planning purposes, not actual participant observations."
  - Cici's `docs/formal-evaluation/README.md` leaves that section out, and says the authenticity of the Rin and Judd interviews "has not been confirmed".
  - **Only cite interviews you actually ran.**
- **Real needfinding evidence from earlier:** your interviews in `docs/needfinding-and-ideation.md` lines 17–92.
- **New:** Judd's request for a sidebar layout drove the Exchanges redesign (PR #105). This holds only if the Judd interview is real.
- **New:** you closed #91 because "recent user feedback hasn't had this issue".
{{< /notes >}}

## Location in the project
Our needfinding and ideation work is in skill-trade/docs/needfinding-and-ideation.md. 

## My contributions
I was initially a major guiding force in honing what GrinnSkill's intention was and what types of questions that leaves us with. Because the concept is relatively distinct from other exchange platforms, it was difficult at first to explain the priorities and concerns relevant to the app. I conducted three interviews to find answers to our guiding questions.

## Use of generative AI
 None

## Discussion
For needfinding, we interviewed users and presented them with the general concept of GrinnSkill: a money-free, Grinnell-student specific skill trading platform. We then asked some open-ended questions to guage general interest, and what specifically users would look forward to or expect to see in the app. Particularly, we were interested in what kinds of skills users would want to offered and receive, what concerns they have about using the platform (privacy, security, etc), and what features could address those concerns.

Because the concept of GrinnSkill is so distinct from other existing exchange platforms, we had trouble at first in indentifying how to go about needfinding. We eventually came to the conclusion of assuming GrinnSkill exists, and assessing how and why users would or wouldn't use the app. 

Overall, we discovered that many students were concerned with the safety, trust, and fairness of making exchanges on this platform. Without the fallback of government-backed currency, what's stopping bad actors from abusing this trust-based system, they thought. They were also fairly concerned with the logistics of finding a suitable exchange partner, coordinating the exchange, and maintaining personaly safety and privacy. Finally, users were concerned about the legitimacy and integrity of offers and exchanges made on the platform. How can I know this person is capable of what they offer, and how can I be guaranteed to get what I ask for?

All in all, the needfinding interviews brought up some key areas of concern that my group alone had not considered, and which we ultimately made priorities in our development process, since they were at the forefront of our users's minds.