---
title: "Advanced: User Interface Design"
weight: 15
date: 2026-11-13
draft: false
---

{{< notes >}}
**STATUS: 🟡 Outline (Dec 15), 5 XXX.** The prompt needs (1) domain UI guidelines, (2) interaction design principles from class and (3) at least one alternative design and why it lost.

**PM, Dec 4:** **Confirmed by PM:** the walkthrough tutorial (#108).
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**Plan (PM meeting, Nov 13)**
- Your overall UI work is a good starting place, but the focus will likely be the **walkthrough tutorial** (your next task).
- Specifically: your process of deciding **what to highlight, and why**, when designing the tutorial.
- This is where brainstorming and selecting from a few options comes in.
- (Assumed to be *UI design* rather than *Accessible design*. Double-check.)

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- How does the design follow the domain's UI guidelines?
- Which interaction design principles from class did you apply?
- What is at least one alternative design you considered, and why did the current one win?

**Earlier UI evidence:** the UI makeover (PR #67); feed-card options A–G, where you picked E (PR #99).

**Status:** the walkthrough is not built yet (Intro.js was explored on Nov 9).

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Built: PR #108** (Community Agreement plus walkthrough tutorial; merged Nov 16 by Cici, no formal review).
- **Your plan, then what was built:** `docs/GrinnSkill Walk-Through Tutorial Plan.md` (yours), then `(As Built).md` lines 45–53 for what changed.
- **Alternatives considered:** intro.js vs. driver.js (you switched to driver.js; Claude made a fit table and checked licences).
- **Your decisions:**
  - skip one chunk at a time, with replay by chunk
  - the bot's messages
  - a fake post when Create Post is skipped
  - "look around" steps
  - slower transitions
  - existing users get the agreement but not the tutorial
  - the ? menus
  - numbered rule sections "so its easier to add new ones without needing to renumber"
  - adding sexual/pornographic content to rule 4
- **Accessibility moment:** you caught the white flash between steps (see Evaluation).
{{< /notes >}}

## Location in the project

## My contributions

## Use of generative AI

## Discussion

I contributed two major UI elements to GrinnSkill. First, I did a site-wide overhaul of the UI look over Fall break in which many small features were polished and reorganized for a more cohesive look and feel. Second, I designed an in-depth walk-through Tutorial for first time users to get a feel for the site. 

XXX how decisions match guidelines: familiar search + scroll homepage, profile/chat in top right corner, chat page has column to tab between menus + text pane, 
XXX for tutorial: familiar highlight + hint box sequence, 

XXX principles used: grouping like objects(filters, navbar, headers on most pages), post cards all look the same (originally had weird resizing with pictures/ titles lengths), XXX check others
XXX tutorial: XXX idk

XXX alternative designs: how to mark self posts (consulted with group), XXX i think theres others