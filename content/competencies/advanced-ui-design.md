---
title: "Advanced: User Interface Design"
weight: 15
date: 2026-11-13
draft: false
---

{{< notes >}}
**📎 Evidence for your XXX spots (Dec 17)**
- **Alternative designs (prompt: "describe at least one, and why the current design prevailed"):**
  - **Marking your own posts: options A–G, you picked E** from the survey ([PR #99](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/99), "Your Post" chip; issue #87 asked "outline? text? overlay?"). This is your XXX "how to mark self posts (consulted with group)".
  - **The Exchanges page: you asked for "3 options to make the page more cohesive", looked at "similar chat services", and chose "3 with a bit of 1"** ([PR #105](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/105)). It covers both the *alternatives* question and the *domain guidelines* question: a sidebar of chats plus a message pane, like familiar chat apps.
  - **The tutorial's X buttons, removed:** "i don't like that there's X buttons in addition to next and skip. way too many options. skip already has the function of ending the current chunk, so the X is redundant" (your words, Nov 15, [PR #108](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/108)). That's minimalist design.
- **Interaction principles in the tutorial (#108):**
  - **The white flash between steps:** you flagged it as "potentially dangerous for users with visual sensitivities" and had it removed.
  - **The "need ideas" toggle, showing guiding prompts only on request:** progressive disclosure.
  - **Skip / Next only:** user control and freedom.
  - **Highlight plus hint box:** a familiar onboarding pattern; driver.js gives the overlay.
- **Consistency:** post cards look the same regardless of image or title length (your XXX on line 59). Check which PR fixed the resizing; it was probably during the fall-break overhaul.

**STATUS: ✅ Done (Dec 17).** PM approved the body; the top sections are now filled in.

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
The major UI overhaul was implemented in [PR #67](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/67) and modifies over 140 files across the frontend and backend. Many of these changes are relatively small formatting and styling changes while others, like the Exchange page, required more intensive modifications.

The Tutorial was implemented in [PR #108](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/108/files) and primarily adds files to the backend onboarding folder and frontend onboarding and new Tutorial folders.

## My contributions
For the UI overhaul, I kept the localhost site up and personally identified elements I thought needed changes, explained my vision to Claude, then picked from specific options or corrected its implementations along the way.

For the Tutorial, I first outlined the entire flow I envisioned in [GrinnSkill Walk-Through Tutorial Plan.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/GrinnSkill%20Walk-Through%20Tutorial%20Plan.md). Then, with Claude, I slowly reworked certain sections to fit better into driver.js built in features and worked out the specific design attributes.

## Use of generative AI
Code, documentation, and PRs written by Claude. Majority of design ideas and decisions are my own.

## Discussion

I contributed two major UI elements to GrinnSkill. First, I did a [site-wide overhaul of the UI look (PR #67)](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/67) mid-semester in which many small features were polished and reorganized for a more cohesive look and feel. Second, I designed an [in-depth walk-through Tutorial (PR #108)](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/108) for first time users to get a feel for the site. 

Many of my design decisions were guided by the principles of interactive design discussed in class. For example, pages like the main Search layout and the Exchange messages board already have well established equivalents in the world. We made sure to follow these well-known standards to help users feel familiar with GrinnSkill quickly. Across the site, this includes the Nav Bar, which houses navigational tools on many websites of various kinds, such as accessing Profile Settings and switching pages. The Search page has the Search Bar at the top of the screen, with rows of results scrolling downward. The [Exchanges menu (PR #105)](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/105) has a familiar column of chat thread headers to the left, and selected Exchange conversations open in full across the middle and right sides of the screen, as most major messaging platforms arrange themselves. Similarly, the Tutorial follows a common formula used on many sites, so users are likely familiar with the process of reading highlighted text and clicking to advance the demonstration. 

Besides industry-equivalent familiarity, we also utilize a variety of design principles in the UI of GrinnSkill. UI regions like the Nav Bar take advantage of proximity and similarity by grouping buttons that have similar functions and uses nearby. Cici's five hand-drawn Filter icons are visually similar and stand out from other icons on the site, and they are placed very close together in the Nav Bar. This had the desired effect of communicating these buttons form a sort of set. Speaking of the Nav Bar, the fact that it always remains visible as you scroll on certain long pages is an example of the common fate principle that separates headers from body. In a similar vein, the small views of Posts are contained in closed cards that appear to move separate from the background. This exemplifies both closure and foregrounding. I also put specific attention into ensuring the card views of Posts appeared consistently regardless of Post content or location in the scroll. Prior to this work, Posts with images or long titles and body texts would have large cards that expanded to fit the data and took up a lot of room in the Search, making Posts with less information look small in comparison. This experience was disorienting for users since the cards didn't appear to all be the same type of thing. Instead, I made sure to specify the height of Post cards and limit the size of images and number of characters displayed for each Post. The Tutorial is a crisp example of continuity in the design of GrinnSkill. The sequential nature of the walk-through is explicitly mirrored in the user's view, as their access is limited and guided to specific locations in the site. Clicking to progress the script begins a small animation that gives the effect of gliding between steps, rather than jumping around to new topics. I also removed the default "X" to escape buttons from the Tutorial cards. There were already buttons to skip cards and sections, so yet another 'move on' button was confusing for users and overcomplicated the process of saving a user's location in the Tutorial. 

At a few points in the design process, I needed to weigh a few options against each other. One decision with lots of options was in deciding how to mark a user's own Posts in the Search menu. We had a lot of user feedback that it was frustrating and confusing to not see your own Posts in the Search feed. However, we wanted to distinguish self Posts somehow to avoid thinking you can send yourself an Offer. We wanted the marker to stand out enough to be quickly distinguishable when scrolling, but not so eye catching that it makes self Posts seem very different from other Posts. I gave Claude a few ideas and had it generate sample versions of my ideas plus a few new options and combinations. These seven possibilities are in [docs/Self Post Mark Options](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/c9a51bd406d6b2d057e1e0d234ae97d7b39df1a1/docs/Self%20Post%20Mark%20Options/README.md). I then showed the options to my group and we discussed our favorites and why they felt the best. Although [option E (a green pill with "Your Post" instead of an author)](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/c9a51bd406d6b2d057e1e0d234ae97d7b39df1a1/docs/Self%20Post%20Mark%20Options/E%20-%20Your%20Post%20Label.png) was ultimately chosen for its blend of subtle and standout, the group also really liked [F (tinted title bar)](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/c9a51bd406d6b2d057e1e0d234ae97d7b39df1a1/docs/Self%20Post%20Mark%20Options/F%20-%20Tinted%20Header%20Band.png). Options like [A (bold outline)](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/c9a51bd406d6b2d057e1e0d234ae97d7b39df1a1/docs/Self%20Post%20Mark%20Options/A%20-%20Outline.png) and [B (tinted full card)](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/c9a51bd406d6b2d057e1e0d234ae97d7b39df1a1/docs/Self%20Post%20Mark%20Options/B%20-%20Tinted%20Background.png) made too big of a distinction between self Posts and other Posts, while options like [C (green title text)](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/c9a51bd406d6b2d057e1e0d234ae97d7b39df1a1/docs/Self%20Post%20Mark%20Options/C%20-%20Green%20Text.png) were barely noticeable. Even though it was a fun idea, [option D](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/c9a51bd406d6b2d057e1e0d234ae97d7b39df1a1/docs/Self%20Post%20Mark%20Options/D%20-%20Rubber%20Stamp.png) with the rubber stamp didn't fit the existing vibe of the site. 