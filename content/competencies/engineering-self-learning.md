---
title: "Engineering: Self-Learning"
weight: 10
date: 2026-11-09
draft: false
---

{{< notes >}}
**Plan (PM meeting, Nov 13)**
- Mingled with, and partly interchangeable with, **Architecture**. Both cover the process and findings of using Claude to retroactively understand React through the project's code.
- One page covers the **broad strokes** and the other the **realization(s)**. Which page is which is flexible.
- (Earlier idea: the experience of coding with Claude, its problems and upsides.)

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- What technology did you learn, and how does it fit the project?
- How useful was it? Strengths and weaknesses compared with other tools.
- Describe one sticking point and how you resolved it.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Plan:** learning React through the project with Claude. The new evidence is in the Architecture notes: the ids question, `useSyncExternalStore`, the rating trade-off.
- **Strong record of learning, but it's Playwright, not React:** `docs/Playwright Notes.md` (409 lines):
  - learning chunks, and you read https://playwright.dev/docs/writing-tests
  - a **quiz log of about 15 questions**, where Claude corrected some answers: `await` vs. assertions retrying, `beforeAll`, storageState applying to the browser context rather than the page, specific vs. general locators
  - **7 hiccups** (real ones only): the Vitest/`.spec` clash, a setup step that "passed" without working, login bug #121, flaky `isVisible`, Redis/WSL problems
- **Decide with PM:** does Self-learning stay about React, or can it use Playwright? Playwright is also your advanced Testing Technologies sample, so avoid using the same material twice.
{{< /notes >}}

## Location in the project

## My contributions

## Use of generative AI

## Discussion
