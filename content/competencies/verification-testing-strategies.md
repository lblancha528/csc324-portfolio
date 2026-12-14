---
title: "Verification: Testing Strategies"
weight: 3
date: 2026-11-09
draft: false
---

{{< notes >}}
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

## My contributions

## Use of generative AI
All code was written with Claude. I made a detailed plan for the tutorial before beginning implementation and honed goals as things I didn't predict came up. My original plan XXX is available at skill-trade/docs/GrinnSkill Walk-Through Tutorial Plan.md, and the plan that made it to implementation is ...(As Built).md. Claude wrote unit tests as it implemented, then we wrote a  Playwright test for the tutorial, along others for various UI features of the app. The Playwright designing was done slowly, step-by-step, with each part outlined and explained in detail before implementing.

## Discussion
XXX tutorial feature, unit tests and playwright
XXX incorporate playwright tests not for tutorial?
XXX if need more can revisit caching/login bug

One feature I was responsible for testing is the tutorial walkthrough that new users see on their first login after accepting the community agreement. The basic framework of the tutorial is based on the driver.js library which contains the overlay, highlighting and step-by-step displays I was looking for. 

According to our code coverage tools, 54% of this feature is covered by unit tests written along with implementation and about 71% is covered by Playwright tests (varies by run since animation timing isn't fixed). Combined, this gives us 81% overall coverage for the tutorial feature. 

The logic of the tutorial, stored in XXX, which handles which steps come next and storing the user's progress, including replays, is 100% covered by XXX. The actual displays of the tutorial is only 68% covered, since I did not end up writing Playwright tutorials for every section of the tutorial. I chose to prioritize the most essential flows and places most likely to break, such as XXX. Some other related pages, such as the settings page that allows users to replay the tutorial, the '?' help menu, and the user agreement that comes before the tutorial, are 98-100% covered by simple tests XXX.

I used a mix of unit or component tests and end-to-end tests to assess the tutorial since unit tests can't evaluate live, sequential happenings. That's where Playwright comes in. Playwright creates a simulation of the site and reenacts a user manipulating the site through clicks and typing. This way, end-to-end tests can capture bugs that occur in real use of the site including transitions between pages and components, rather than static frames.

The lack of unit test coverage for the tutorial feature is due to the fact that unit tests can only assess static displays of the site, so portions of the tutorial that represent transitions can't relaibly be tested this way. 

Portions that are not covered by Playwright are simply for lack of time and trying. Current tutorial tests skip each section rather than stepping through every frame of the tutorial. Increasing the tests to cover every pane of the tutorial would raise the risk of failure since Playwright has strict rules for waiting (or not waiting) for elements to appear before moving on.

XXX other notes from claude
