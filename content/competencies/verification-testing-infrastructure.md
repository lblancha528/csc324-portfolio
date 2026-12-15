---
title: "Verification: Testing Infrastructure"
weight: 4
date: 2026-11-09
draft: false
---

{{< notes >}}
**STATUS: 🟡 One sentence (Dec 15).** Write up PR #136: the coverage tools (Vitest coverage, JaCoCo), the GitHub Actions test workflow, Coverage Gutters in VS Code, and the Windows-only test failure that passed on Linux.

**PM, Dec 4:** **PR #136 counts** (coverage tools, the GitHub Actions test workflow, Coverage Gutters in VS Code). You don't need Jenkins.
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**Plan (PM meeting, Nov 13)**
- **Danny is adding tests to CI.** That will be the topic for this page.

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- How do tests run with "1 click", and automatically as part of build validation?
- Describe a specific time the test infrastructure saved you or your team work.

**Status:** waiting on Danny. Right now `.github/workflows/deploy-backend.yml` builds with `-DskipTests` and runs no tests.

**Possible incident to mention:** in October, a Hibernate enum change broke 17 `@DataJpaTest` tests locally and was reverted.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **The plan changed:** Danny (as YifanWen) **removed the GitHub Action on Nov 16** (commit 5052b59, "Use Jenkins as the sole deployment pipeline"). There's no `.github/workflows` folder on main now.
- **Jenkins runs the backend tests.** Jenkins builds GrinnSkills-CD #42 and #43 failed on `AdminControllerTests` (Redis), and Danny fixed that in PR #133. That could be your "tests caught something" moment, though it's Danny's work. Ask him for details or screenshots. The Jenkins configuration lives outside the repo.
- **Playwright is not in CI.** Tests run by hand with servers started manually, as you decided.
- **One-click pieces you set up:**
  - `frontend/playwright.config.js`: a setup project, 1 worker, trace on first retry
  - `e2e/auth.setup.js`: logs in once
  - `vite.config.js:23–24`: keeps `e2e/` out of Vitest
- **Another real catch:** Playwright found bug #121 (see Testing Strategies).
{{< /notes >}}

## Location in the project

## My contributions
I asked Claude to implement these coverage tools and add a GitHub Action to our repo to verify new PRs.

## Use of generative AI

## Discussion
XXX coverage tools from PR136
