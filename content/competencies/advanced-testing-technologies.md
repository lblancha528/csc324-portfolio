---
title: "Advanced: Testing Technologies"
weight: 14
date: 2026-11-13
draft: false
---

{{< notes >}}
**STATUS: 🟡 About half drafted (Dec 15), 4 XXX.** This is the furthest along of the advanced pages. Needs code snippets and one quiz moment; candidates are below.

**📎 Evidence (Dec 15)**
- **Quiz moments where you dug deeper** ([docs/Playwright Notes.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Playwright%20Notes.md)):
  - **Line 255:** `toBeHidden()` vs `count()` toBe 0. You picked `toBeHidden()` "since it expects something rather than looking for nothing". That was the right choice for the wrong reason: both pass instantly if the page hasn't loaded yet. **The rule you learned:** first wait for proof the page loaded, *then* check that something is hidden. This is the best "learned a rule" example.
  - **Line 58:** "browser isolation is not data isolation". Each test gets a fresh browser, but they all share one server and database.
  - **Line 287:** the login-code cooldown. You chose to wait it out: "A longer test is worth testing the correct functionality."
  - **Hiccup 6 (line 291):** `isVisible()` doesn't wait.
- **Snippet candidates:**
  - **[first-visit.spec.js lines 32–34](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/e2e/first-visit.spec.js#L32-L34):** the comment recording the `isVisible()` lesson.
  - **[lines 61–68](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/e2e/first-visit.spec.js#L61-L68):** a fresh browser proving that "the server remembered".
  - **[offer-and-accept.spec.js](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/e2e/offer-and-accept.spec.js):** two users at once.
- **Line 51 accuracy:** Playwright drives *simulated* users in a real browser (Chromium), not "real users".
- **Line 57:** the login bug details are on Testing Strategies (bug #121, PR [#121](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/121)).
- **Line 59:** "its easy" → "it's".

**PM, Dec 4:** **Confirmed by PM:** Playwright (#125).
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**Plan (PM meeting, Nov 13)**
- Use Claude to implement **and understand** UI testing with **Playwright**.
- Read the Playwright docs first.
- Then prompt Claude with very specific end-to-end test structures and expected outputs.
- Ideally write some tests yourself (unlikely, but a goal).
- Also feeds *Testing Strategies*.

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- What advanced testing tool or technique did you use?
- What did it validate?
- How effective was it?
- In what future contexts would you use it?

**Status:** Playwright isn't in the skill-trade repo yet.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Built: PR #125** (merged Nov 26, approved by Cici). Files: `frontend/e2e/` (`auth.setup.js`, `support/`, 3 specs, `README.md`) and `frontend/playwright.config.js`.
- **3 tests:** offer-and-accept (two browser contexts, through to chat), make-a-post (form, then post page, then "Your Post" in the feed), and first-visit (agreement, skip tutorial, not asked again, Tutorials page).
- **Your decisions:**
  - test order 3, 2, 1
  - no search test (no Elasticsearch)
  - start servers by hand
  - the first-visit test must not be logged in by setup
  - Escape closes the tag list
  - wait out the 60-second login cooldown
- **It caught a real bug:** #121.
- **Learning record:** `docs/Playwright Notes.md`, with a quiz log and 7 hiccups.
- **Demo videos:** `C:\Users\Lilym\Videos\GrinnSkill Playwright`.
- **AI:** Claude wrote the tests. You ran `npm init playwright@latest` and the Redis install yourself.
{{< /notes >}}

## Location in the project

## My contributions

## Use of generative AI

## Discussion

To test the UI displays of GrinnSkill, I used Playwright with Claude's assistance. Playwright is a library that creates instances of the website and navigates simulated users through the site pages, assessing what is visually displayed against an expectation. 

XXX paragraph with code snippets and examples of Playwright tests

XXX especially learning process, example of quiz moment where I dug deeper and learned a rule or feature

Playwright testing was a valuable addition to our project. These tests accidentally caught a major bug introduced by the caching feature that prevented users from logging in (since the cache and server don't update instantaneously, there is a moment after you submit credentials and before you're actually logged in that users got bounced back to the login page). Playwright tests caught this as each context tried to login and initialized the test conditions. XXX probably more here

I would use Playwright in future for another website project. Overall, the tool was easy to conceptualize and use. Once you know what elements of the site to plug into the Playwright system, its easy to create tests assessing many different flows across your website. XXX maybe more here