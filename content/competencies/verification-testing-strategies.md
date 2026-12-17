---
title: "Verification: Testing Strategies"
weight: 3
date: 2026-11-09
draft: false
---

{{< notes >}}
**STATUS: ✅ Done (Dec 14).**

**📎 Evidence for your XXX spots (collected Dec 14; links are pinned to main at f3cb520)**
- **"Original plan XXX":** [`docs/GrinnSkill Walk-Through Tutorial Plan.md`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/GrinnSkill%20Walk-Through%20Tutorial%20Plan.md) and [`(As Built).md`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/GrinnSkill%20Walk-Through%20Tutorial%20Plan%20%28As%20Built%29.md). The tutorial PR is [#108](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/108). The Playwright PR is [#125](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/125), and coverage is [#136](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/136).
- **"The logic of the tutorial, stored in XXX":** [`frontend/src/tutorial/tutorialProgress.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/tutorial/tutorialProgress.js). Its header says: "which chunk comes next, and remembering where the user is in the tour (sessionStorage) across pages and reloads". Related files:
  - `tutorialSteps.js` holds all the step text. Its comment says it's "the plan".
  - `TutorialProvider.jsx` uses the progress helpers.
  - `TutorialRunner.jsx` is the display, built on driver.js.
- **"100% covered by XXX":** `tutorialProgress.js` is tested through [`TutorialProvider.test.jsx`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/tutorial/TutorialProvider.test.jsx), since it has no test file of its own. ⚠️ **The numbers don't match yet:** today's **unit-only** run gives tutorialProgress.js **90.5% of lines** (lines 34 and 53 not covered). TutorialProvider.jsx is 100% of lines. Your 100% figure is probably the combined unit + Playwright number from PR #136. Check which number you mean.
- **Display coverage, unit-only run today:** TutorialRunner.jsx is **20.8% of lines**, so the display part depends on Playwright. Your 54% / 71% / 81% / 68% figures came from a combined run I can't redo without the backend and Redis. Say which run they're from (date and PR #136).
- **"Places most likely to break, such as XXX":** the Playwright test is [`frontend/e2e/first-visit.spec.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/e2e/first-visit.spec.js). Its one test is "a new user accepts the agreement, skips the tutorial, and isn't asked again". It covers:
  - Step 1, the agreement comes before the site
  - Step 2, I Agree starts the tutorial
  - Step 3, all six parts are skipped; [lines 32–34](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/e2e/first-visit.spec.js#L32-L34) note the `isVisible()` hiccup
  - Step 4, a new browser login proves "the server remembered", so the tutorial doesn't come back
- **"98–100% covered by simple tests XXX"** (unit-only, today): TutorialHelp.jsx (the '?' menu) is 97.8% of lines, tested by `TutorialHelp.test.jsx`. The other tests are `TutorialsPage.test.jsx` (replay page), `SettingsPage.test.jsx`, `AgreementGate.test.jsx` and `AgreementPage.test.jsx`.
- **The other Playwright tests:** `offer-and-accept.spec.js` and `make-a-post.spec.js`.
- **The login bug backup (#121):** [`CurrentProfileProvider.test.jsx` line 54](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/profile/CurrentProfileProvider.test.jsx#L54): `it('says "still checking" right after a login, instead of the old "logged out"')`. It fails without the fix.
- **"Other notes from claude":** `docs/Playwright Notes.md` (the hiccups log).

**PM, Dec 4:** **Yes: the login bug story (#117 → #121) can be used here AND on Infrastructure.**
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**Plan (PM meeting, Nov 13)**
- Playwright tests (see *Advanced: Testing Technologies*) feed into this page.
- Also: **what is our code coverage, and why?**

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- How well does code coverage cover a component you tested?
- What kinds of tests did you write?
- Why wasn't the uncovered code tested?

**Evidence found**
- Coverage measured Nov 4: backend **88.5%** of lines (1592/1798), frontend **92.4%** (1973/2135).
- Coverage isn't configured in the repo, so there's no saved report or screenshot yet.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Playwright (PR #125)** fits here. Your test-design choices are recorded in `docs/Playwright Notes.md` Part 3:
  - one journey test with two browser contexts for offer and accept ("the core functionality")
  - test 2 fills in the form itself instead of calling a helper ("circumventing typical user behavior")
  - tests use unique data and positive checks
- **The bug unit tests missed:** after logging in, you got sent back to `/login` about 40 ms after the verify step. It came from PR #117, the **first Playwright run caught it**, and it was fixed in PR #121, which adds a regression unit test that fails without the fix. See Playwright Notes "Bug Found in the App" (line 210).
- **Coverage:** **nothing new measured** since Nov 4, and coverage still isn't set up in the repo. If you want a screenshot, I can rerun it.
{{< /notes >}}

## Location in the project
- [PR #108](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/108): the walkthrough Tutorial
- [PR #125](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/125): Playwright end-to-end tests
- [PR #136](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/136): coverage tools

## My contributions
I closely guided Claude through the design decisions of the tests. For example, I made sure to consider realistic user navigation using a keyboard, include tests with two users, and decided in specific instances when Playwright should wait for information to load (using `expect`) versus checking immediately (using `isVisible`).

## Use of generative AI
All code was written with Claude. I made a detailed plan for the Tutorial before beginning implementation and honed goals as things I didn't predict came up. [My original plan](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/GrinnSkill%20Walk-Through%20Tutorial%20Plan.md) and [the plan that made it to implementation](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/GrinnSkill%20Walk-Through%20Tutorial%20Plan%20%28As%20Built%29.md) are available in the docs/ folder. Claude wrote unit tests as it implemented, then we wrote a Playwright test for the Tutorial, along with others for different UI features of the app. The Playwright designing was done slowly, step-by-step, with each part outlined and explained in detail before implementing.
Additionally, Claude generated the specific coverage numbers from existing test suites and built coverage tooling for this project.

## Discussion

One feature I was responsible for testing is the Tutorial walkthrough that new users see on their first login after accepting the Community Agreement. The basic framework of the Tutorial is based on the [`driver.js`](https://driverjs.com/) library which contains the overlay, highlighting and step-by-step displays I was looking for. 

According to our [code coverage tools](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/136), 54% of this feature is covered by unit tests written along with implementation and about 71% is covered by Playwright tests (varies by run). Combined, this gives us 81% overall coverage for the Tutorial feature. This number is lower than might be hoped since `TutorialRunner` contains 57% of the feature's lines of code, but no unit test works directly with this file, so any coverage comes from other tests that happen to load `TutorialRunner`. All other Tutorial-related files have at least 90% unit test coverage.

The [main happenings of the Tutorial](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/tutorial/TutorialProvider.jsx), which handle starting the Tutorial, stepping through the Tutorial in order, saving progress to the server, and running replays, are 100% covered by unit tests in [`TutorialProvider.test.jsx`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/tutorial/TutorialProvider.test.jsx) and 67% covered by Playwright tests in [`first-visit.spec.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/e2e/first-visit.spec.js) (although this 67% rechecks code already covered by unit tests, so doesn't contribute to overall coverage). However, since unit tests only imitate saving to the server, a Playwright test must (and does) check this save behaviour instead. The actual display of the Tutorial is only 68% covered, since I did not end up writing Playwright tests for every section of the Tutorial. I chose to prioritize the most essential flows and places most likely to break. [`first-visit.spec.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/e2e/first-visit.spec.js) covers that the Community Agreement appears to new users before giving access to the rest of the site, that selecting "I Agree" on the Agreement begins the Tutorial, that skipping all six segments of the Tutorial works, and that logging in from a new browser and same credentials indicates the Tutorial was saved as "Skipped". Some other related pages, such as the Settings page that allows users to replay the Tutorial, the '?' help menu, and the user agreement that users can reread from Settings, have 98-100% of lines covered by simple tests that are primarily found in [`TutorialsPage.test.jsx`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/pages/TutorialsPage.test.jsx), [`TutorialHelp.test.jsx`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/components/tutorial/TutorialHelp.test.jsx), and [`AgreementPage.test.jsx`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/pages/AgreementPage.test.jsx), respectively.

The bulk of tests for the Tutorial feature are found in [`TutorialProvider.test.jsx`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/tutorial/TutorialProvider.test.jsx), [`practice.test.jsx`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/tutorial/practice.test.jsx), and [`tutorialData.test.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/tutorial/tutorialData.test.js). 

I used a mix of unit or component tests and end-to-end tests to assess the Tutorial since unit tests assessing the on-screen tour cannot observe `driver.js` which measures where elements sit on the screen. `TutorialRunner` passes control to `driver.js` to display the Tutorial. The unit test's environment has no page layout, so can't properly test what is displayed. That's where Playwright comes in. Playwright operates the site in its own Chromium browser and reenacts a user manipulating the site through clicks and typing. This way, end-to-end tests can capture bugs that occur in real use of the site including transitions between pages and components.

Portions that are not covered by Playwright were simply not prioritized in the project. Current Tutorial tests skip each section rather than stepping through every frame of the Tutorial. This skips advancing when the user takes action, the display when replaying Tutorials, and hide/show toggles with tips and ideas. Increasing the tests to cover every pane of the Tutorial would likely increase runtime as Playwright must wait through every page change and fade, and would require extra vigilance when changing wording to avoid breaking the tests. 