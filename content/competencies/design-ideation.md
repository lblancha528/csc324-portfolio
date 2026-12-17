---
title: "Design: Ideation"
weight: 6
date: 2026-11-09
draft: false
---

{{< notes >}}
**PM, Dec 4:** **The team ideation as written is fine.** Remove the "is that enough?" XXX. Adding your own examples is optional.
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**STATUS: ✅ Done (Dec 17).** Personas added, as PM requested.
- **Personas:** [docs/needfinding-and-ideation.md §4, starting at line 200](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/needfinding-and-ideation.md#L200).
  - They're grouped into three exchange types: Mandy (creative products), Nicky (everyday services) and Jimmy (skill teaching).
  - Each one is split into a provider and a recipient (4.1–4.6, Mandy A/B, Nicky A/B, Jimmy A/B), each with Background, Wants and Concerns.
  - The team made them on Sep 15 (Cici committed them), right before the §5 ideation at line 415, which says it was "based on our needfinding research and personas".
- **Your own ideation examples, still unused:**
  - the tutorial brainstorm (your plan doc, "DO NOT BEGIN CODING")
  - the Exchanges "3 options" (#105)
  - feed cards A–G (#99)
  - tags and categories (#122)

**Not discussed with PM yet.**

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- What techniques did you use to generate solutions?
- What are the "must have" features, and why?

**Evidence found**
- Issue #2, assigned to you and closed.
- `docs/needfinding-and-ideation.md` §5 (line 413 onward) is team-authored. What was your part?
- Feed-card options A–G: you picked E based on the survey (PR #99). Could belong here or on the advanced UI design page.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **The Exchanges page (PR #105, Nov 13):** you asked for "3 options to make the page more cohesive", picked "3 with a bit of 1", and looked at "similar chat services".
- **Tutorial brainstorm (Nov 15):** you wrote `docs/GrinnSkill Walk-Through Tutorial Plan.md` and said "DO NOT BEGIN CODING", so this was brainstorming only.
- **Tag categories (PR #122, issue #116):** you chose the tags and renamed "Car & Bike Care" to "Vehicle Maintenance". Cici's formal evaluation credits #122 for finding F3 (`formal-evaluation.md` lines 142 and 202).
- **Discuss items** in the post-MVP study (lines 110–115) map to issues #85–#96. See the ⚠️ on Needfinding about that file.
{{< /notes >}}

## Location in the project
Our notes and plans for needfinding and ideation are in [skill-trade/docs/needfinding-and-ideation.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/needfinding-and-ideation.md). Specifically, the ideation work can be found in section 5 towards the bottom of this document, and the full personas descriptions are in section 4.

## My contributions
My group did all of our ideation work together in person as we reviewed and synthesized the results of our needfinding interviews.

## Use of generative AI
None

## Discussion
My group primarily spent our ideation time collecting the results of our needfinding interviews, generating personas that represented our archetypal users, and identifying common themes throughout. Then, for each common theme, we brainstormed as many ways as possible to address that concern or idea. Many possible solutions came directly from interviewee suggestions, but others came from our understanding of what was realistic to implement and aligned with our goals for the platform. 

The [personas](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/needfinding-and-ideation.md#L200) that guided our design process were based on the three categories of services available on GrinnSkill: generative (Mandy), services (Nicky), and skills (Jimmy). We then split each character into offering and receiving. 
- Mandy A is creative and loves to make things for others but is concerned about how to show off her skills well, while Mandy B can't put an attractive slide deck together to save her life but loves having handmade items and wants to know her match partner is skilled enough to meet her expectations. 
- Nicky A has lots of free time to help others with chores and wants to be assured of her compensation, while Nicky B is very busy and so needs help with chores and errands but wants to be sure her match partner will follow through without stealing her possessions. 
- Lastly, Jimmy A is a jack of all trades when it comes to hobbies and loves to teach others how to get started yet worries he'll have trouble finding committed students, while Jimmy B is excited to pick up a new hobby this semester but wants to ensure his match partner is qualified to teach their skill.

We kept these six archetypes of primary use case and primary concerns in mind as we developed new features. In particular, for a variety of reasons, users might be concerned about the truthfulness or accuracy of another user's Post, worried the other person is not qualified to deliver, or that they might not follow through on their part of the deal. To help users get a feel for the quality of service they were matching with, we implemented the [Rating feature](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/104) that allows users to give feedback on partners from completed Exchanges. The average of these Ratings displays for Posts and for Users, so future potential matches can understand how their past exchanges compare to expectations.