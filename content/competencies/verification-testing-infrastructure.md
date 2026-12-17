---
title: "Verification: Testing Infrastructure"
weight: 4
date: 2026-11-09
draft: false
---

{{< notes >}}
**STATUS: ✅ Done (Dec 17).**

**📎 Evidence (Dec 17)**
- **The prompt:** (1) the infrastructure components you use to test; (2) how tests are "1-click" to run *and* run automatically as build validation; (3) a specific time it saved you or your team work.
- **[PR #136](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/136)** (yours, merged Dec 7 by Danny): coverage plus automation.
  - **1-click:** `npm run test:coverage` (Vitest), `npm run test:e2e:coverage` (Playwright), `./mvnw test -Pcoverage` (JaCoCo, opt-in so Jenkins is unaffected), plus [`coverage-summary.mjs`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/scripts/coverage-summary.mjs): one table of unit, end-to-end and "any test" coverage.
  - **Automatic:** [`.github/workflows/tests.yml`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/.github/workflows/tests.yml) runs both unit suites with coverage **on every PR and every push to main**, with the summary table on the run page.
  - **IDE:** VS Code's **Coverage Gutters** (recommended in `.vscode/extensions.json`) marks covered and uncovered lines.
  - **Numbers:** front end 87.9% unit, 65.3% Playwright, 91.6% any test; back end 87.2%, 44.5% and 87.5%.
- **⭐ Saved work: Danny's [PR #145](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/145) (Dec 16, open)** used *your* workflow to catch a real bug. Search queries cut at the 200-character limit could **split an emoji in half**.
  - His commit `a3d2dc3` reproduced it, and the **Tests run failed**: `PostSearchServiceTests.normalizeDoesNotSplitEmojiAtLimit`, 1 failure out of 745 tests.
  - His fix `51addb3` then **passed**.
  - His PR also makes the backend check fail if no test reports are produced.
  - Before #136, nothing ran tests on PRs: Jenkins only ran after a merge to main (CONTRIBUTING.md).
- **Other "saved work" options:**
  - Playwright caught login bug #121 before release (PM OK'd reusing it).
  - `EmailQueueTests` failed only on Windows (timer precision) but passed on the Linux Actions runner, which showed it wasn't a real bug.
  - Jenkins caught the AdminControllerTests Redis failure (#133, Danny's).
- **Before #136:** the original GitHub Action was removed Nov 16 (commit 5052b59) and Jenkins became the only pipeline, running only after a merge.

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
- [PR #136](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/136) - where code coverage was added to the project
- [.github/workflows/tests.yml](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/.github/workflows/tests.yml) - the GitHub Actions workflow that runs the tests on every PR and push to main
- [PR #145](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/145) - Danny's PR where the workflow caught the emoji bug

## My contributions
I asked Claude to implement these coverage tools and add a GitHub Action to our repo to verify new PRs.

## Use of generative AI
Code, documentation, and PRs written by Claude.

## Discussion
GrinnSkill is tested using Vitest for unit tests and Playwright for end to end tests. We use JaCoCo for backend coverage, and VS Code's Coverage Gutters and GitHub Actions to assess overall code coverage.

Unit tests for the frontend can be run with `npm run test:coverage`, end to end tests run with `npm run test:e2e:coverage`, and the backend tests run with `./mvnw test -Pcoverage`. Although these are not "one click" exactly, each suite can be fully started from a single command. Additionally, the frontend and backend unit test suites run automatically on every PR and every push to main. Before [PR #136](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/136), code was not guaranteed to have been tested until after a merge, when Jenkins checks code before updating the live site. 

Since automatic testing and code coverage was not added to our project until very late in the process, it didn't have many opportunities to prove useful. However, in one of the last PRs to the project [PR #145](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/145), thanks to the new workflow, Danny concretely verified a known bug that splits emojis in half in long search queries. The tests failed on commit and reproduced the bug. He was able to fix the bug and pass all tests on a subsequent commit. 