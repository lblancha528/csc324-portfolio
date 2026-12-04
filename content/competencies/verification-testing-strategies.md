---
title: "Verification: Testing Strategies"
weight: 3
date: 2026-11-09
draft: false
---

{{< notes >}}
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

## Discussion
XXX tutorial feature, unit tests and playwright