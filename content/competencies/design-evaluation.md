---
title: "Design: Evaluation"
weight: 8
date: 2026-11-09
draft: false
---

{{< notes >}}
**PM, Dec 4:** **Heuristic evaluations happen this weekend (Dec 5–6). Write this page up after them.**
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**STATUS: 🟡 Ready to write (Dec 15).** The material is in the repo (evidence below). The prompt asks for (1) the design of your study, (2) the results and (3) the main takeaways for future development.

**📎 Evidence (Dec 15)**
- **Your heuristic evaluation:** [docs/formal-evaluation/heuristic-evaluation.md, "Oskar" section, lines 217–243](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/formal-evaluation/heuristic-evaluation.md#L217-L243). Participant: Judd Brau, Dec 6. Task: "Explore the site and comment on what it does well and poorly." Your findings:
  - **4. Consistency and Standards:** reporting site issues, the tutorials and the Community Agreement are hard to find, and search results only come newest to oldest. Recommendation: a site-wide footer with small icons, and a sort-order setting.
  - **6. Recognition Rather Than Recall:** the "have/need" button does nothing before you search. Recommendation: show it only when searching, with a clearer label.
  - **8. Aesthetic and Minimalist Design:** many elements don't adjust for mobile or narrow screens. Recommendation: fix the mobile view.
- **The study design (shared by the team):**
  - The 10 Nielsen heuristics, with a 10–15 minute free exploration task list ([lines 13–29](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/formal-evaluation/heuristic-evaluation.md#L13-L29), from Cici's section).
  - Your version used a shorter open-ended task and reported only 3 of the 10 heuristics. You could explain why.
- **The team's formal evaluation:** [docs/formal-evaluation.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/formal-evaluation.md). §8 (line 202) credits your #122, and F3 (line 142) is the cat-care category fix. [follow-up-plan.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/formal-evaluation/follow-up-plan.md) has the team's next steps.
- **Takeaways connect to earlier decisions:**
  - The hard-to-find Tutorials and Agreement are your own features (#108), so this is honest feedback on your own work.
  - Mobile was a conscious skip: on Nov 15 you said "i don't care about the phone view very much".
- ⚠️ Line 44 of formal-evaluation.md says your post-MVP interviews were "Kept separate, not used: Authenticity not yet confirmed". Cite only the Dec 6 heuristic session.

**Not discussed with PM yet.**

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- How was your user study designed?
- What were the results?
- What are the main takeaways for future development?

**Evidence found:** issue #75 "Conduct MVP user studies" led to issues #85–#96, which led to PRs #97, #99 and #103.

**Missing:** your own study notes.

**Heads-up:** post-MVP user testing is also planned for *Infrastructure*. Decide which page uses it, or how they split it.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **⚠️ The post-MVP user study** is mostly fictional (see Needfinding). Only use interviews that really happened.
- **Your hands-on testing of the tutorial (PR #108)** found these, which Claude then fixed:
  - the tutorial showed up before the agreement
  - the public/private toggle left you stuck
  - the Settings step blocked the privacy options
  - the "need ideas" toggle was broken
  - X buttons duplicated Skip
  - opening a post bounced back to Home
  - a **white flash between steps**, which you flagged as "potentially dangerous for users with visual sensitivities"
  - no recentering after the ideas list expanded
- **The team's formal evaluation:** Cici's `docs/formal-evaluation.md` and `docs/formal-evaluation/README.md`.
{{< /notes >}}

## Location in the project

## My contributions

## Use of generative AI

## Discussion
XXX heuristic evaluation findings - real assessment uploaded