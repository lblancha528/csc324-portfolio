---
title: "Advanced: Testing Technologies"
weight: 14
date: 2026-11-13
draft: false
---

{{< notes >}}
**STATUS: ✅ Done (Dec 17).**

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
- [PR #125](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/125) - where I implemented Playwright testing
- [frontend/e2e](https://github.com/grinnell-csc324-fall-2026/skill-trade/tree/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/e2e) - end to end tests using Playwright
- [docs/Playwright Notes.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Playwright%20Notes.md) - Claude-written notes of the test writing process

## My contributions
While the code was written by Claude, I prioritized understanding the structure and system of end to end tests using Playwright. I took each development slowly and made sure to dig into portions that didn't make sense.

## Use of generative AI
Code, descriptions, PRs, and session notes written by Claude.

## Discussion

To test the UI displays of GrinnSkill, I used Playwright with Claude's assistance. Playwright is a library that creates instances of the website and navigates simulated users through the site pages, assessing what is visually displayed against an expectation. Thus, most of this process was essentially scripting how a user will interact with the site and stating what I expect to be visible and stored in state after those actions. For example, one test checks that skipping all six sections of the Tutorial, then logging in another browser shows all six sections as skipped in Settings (and the server). The below snippet shows the statements that we expect to be true upon the second login.

```js
// The profile page's heading only shows once the agreement check has let the user through,
// which proves the page has loaded before checking that nothing is in the way.
await freshPage.goto('/profile')
await expect(freshPage.getByRole('heading', { level: 1 }).first()).toBeVisible()
await expect(freshPage.getByRole('heading', { name: 'Community Agreement' })).toBeHidden()
await expect(freshPage.getByRole('button', { name: 'Skip This Part' })).toBeHidden()
await expectAllPartsSkipped(freshPage)
```
[first-visit.spec.js lines 61-67](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/e2e/first-visit.spec.js#L61-L67)

One feature of Playwright I discovered as I worked was the value of waiting to assert checks. The default check of `isVisible()` inspects the display immediately and doesn't allow for anything to load further before declaring the check has failed. In contrast, `toBeVisible()`, in combination with `expect`, makes the same check, but repeatedly, allowing elements to appear after loading, and only reports failure after timing out. This came up a number of times in the test writing process since the majority of tests assess transitions between Tutorial steps and across page loads. Switching to `expect(...).toBeVisible()` lets each page finish loading every component while still communicating to the test "this should be here". In the below snippet, the first line within the `for` exemplifies this lesson.

```js
  // Step 3: Skip This Part → the next part starts (Settings comes after Welcome). Skip all six parts.
  // Each time, *wait* for the Skip button: a part that starts on another page changes pages first and
  // shows its tip a moment later. (An earlier version asked isVisible(), which doesn't wait, and stopped after 2.)
  const skip = page.getByRole('button', { name: 'Skip This Part' })
  for (let part = 1; part <= TUTORIAL_PARTS; part++) {
    await expect(skip, `Skip This Part for part ${part}`).toBeVisible()
    const before = await tipTitle.textContent()
    await skip.click()
    // The tour reuses the same popup for the next part, so wait for its title to change (or the popup to go).
    await expect
      .poll(async () => ((await tipTitle.isVisible()) ? await tipTitle.textContent() : 'gone'))
      .not.toBe(before)
    if (part === 1) await expect(tipTitle).toHaveText('Your Settings')
  }
```
[first-visit.spec.js lines 32-45](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/e2e/first-visit.spec.js#L32-L45)

Playwright testing was a valuable addition to our project. These tests accidentally caught a major bug introduced by the caching feature that prevented users from logging in. Since the cache and server don't update instantaneously, there is a moment after you submit credentials and before you're actually logged in that users got bounced back to the login page. Playwright tests caught this as each test context tried to login and initialize the test conditions. Playwright isn't infallible, however. At a few points, Playwright's strict definitions caused errors in tests that should have passed. For example, as described in [hiccup 7 of Playwright Notes.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Playwright%20Notes.md#L299), a test that must "find this text anywhere on the page" can give false results if the text in question may appear multiple times on one page, such as when a popup screen duplicates some of the full page's content. 

I would use Playwright in future for another website project. Especially for crucial sequences like login and other security related checks, I would use Playwright to double check that flows occur how they are intended to, in the context that actual users will encounter them. Overall, the tool was easy to conceptualize and use. Once you know what elements of the site to plug into the Playwright system, it's easy to create tests assessing many different flows across your website. 