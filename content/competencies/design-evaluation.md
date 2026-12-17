---
title: "Design: Evaluation"
weight: 8
date: 2026-11-09
draft: false
---

{{< notes >}}
**PM, Dec 4:** **Heuristic evaluations happen this weekend (Dec 5–6). Write this page up after them.**
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**STATUS: ✅ Done, approved by PM (Dec 17).**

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
- MVP testing: [issue #75](https://github.com/grinnell-csc324-fall-2026/skill-trade/issues/75); the interview outline and my interviews are in [GrinnSkill Post-MVP User Study.md, lines 1–103](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/GrinnSkill%20Post-MVP%20User%20Study.md#L1-L103); the resulting changes are PRs [#97](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/97), [#99](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/99) and [#103](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/103)
- heuristic evaluation: [heuristic-evaluation.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/formal-evaluation/heuristic-evaluation.md) (my section is [lines 217–243](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/formal-evaluation/heuristic-evaluation.md#L217-L243))

## My contributions
I conducted two Post-MVP interviews and one heuristic evaluation. I also discussed findings with my group to identify new tasks.

## Use of generative AI
I did not use generative AI to script, structure, conduct, notate, or assess interviews and their findings.

## Discussion
My group first conducted [MVP Testing](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/GrinnSkill%20Post-MVP%20User%20Study.md#L1-L103). In a weekly meeting, we wrote a general outline/script for the interview. Generally, a basic introduction to the site, then free observation time for the user to explore the site, then a few specific navigational tasks if the user hadn't located the features already. We asked users to narrate their thinking process, expectations, and perceptions as they explored. After the task portion of the interview, we asked a few open ended appeal and preference questions about the site's usability and reactivity. This outline can be found in more detail in the first section of [docs/GrinnSkill Post-MVP User Study.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/GrinnSkill%20Post-MVP%20User%20Study.md#L1-L33). Each group member interviewed at least two people. 

From these interviews we learned many users liked the overall UI design and responsiveness, but core concepts like Search, Filter, and supply/demand didn't come across well. Specifically, we learned that users didn't like being able to explore the site before logging in, since you need to be logged in to wander far. For that, we [rerouted the landing page of our URL to the login screen and hid the Nav Bar until the user logs in](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/97). We also found users were confused when their newly created Posts didn't appear in the Search page. While we originally intended this as a feature, since you can't send yourself an Offer so why see it as an option, we decided to [show a user's own Posts in the Search feed with a small marker near the owner's name](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/99). Many users were also at a loss when filling out the form to create a new Post. Between thinking of something worth offering and thinking of something worth wanting other than money, many users gave in and put nothing answers to progress the interview. To help, we [added an expandable dialogue near these fields with guiding questions to help users make the most out of GrinnSkill](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/103).

We also conducted a [heuristic evaluation](https://github.com/grinnell-csc324-fall-2026/skill-trade/tree/main/docs/formal-evaluation). For this, we used the Nielsen Norman Group workbook provided in class with no modifications. We each assessed at least one user and reconvened with our findings. Users were not required to fill out every section of the workbook, so some data may be skewed.

While we received much positive feedback on the usability of our site by this point, we also found more areas to improve. Although we did not have time to implement them, based on user interest, we consider adding fuzzy and synonym search, user blocking, unsend messages, reorganizing universal buttons into a footer accessible on every page, clearer Nav Bar functionality with less clutter, and more focus on the mobile user experience. 