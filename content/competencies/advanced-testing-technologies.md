---
title: "Advanced: Testing Technologies"
weight: 13
date: 2026-11-13
draft: false
---

{{< notes >}}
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
