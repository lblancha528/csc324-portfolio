---
title: "Engineering: Infrastructure"
weight: 9
date: 2026-11-09
draft: false
---

{{< notes >}}
**PM, Dec 4:** **Only list YOUR tools. Claude Code as the main tool is fine.** The login bug story can be used here and on Testing Strategies.
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**STATUS: ✅ Done (Dec 18).**

**Plan (PM meeting, Nov 13)**
- Reflect on the **post-MVP user testing** you did.
- Comment on which tools you used, and how they helped you find and/or fix issues.

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- What development tools did you use for coding and for build/deploy automation?
- Describe one specific problem you hit, and how the tools helped or got in the way.

**Other possible material found**
- Danny's Docker setup for Elasticsearch failed (the image pull failed and 15.7 GB of RAM ran out), so you switched to the zip install.
- Fixing Java 17 vs. Java 21.
- Jenkins deploys.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **⚠️ Post-MVP user testing** was the plan for this page, but much of that study doc is fictional (see Needfinding).
- **Tool stories from your own work:**
  - Playwright caught login bug #121, and its traces showed the page changes.
  - A trial merge against Danny's PR #107 found conflicts before they happened (notes are in a comment on #107, written by Claude).
  - **"Unauthorized" when reporting (found with Cici):** in-memory sessions were lost on every deploy, plus a 30-minute idle timeout. You picked fixes 1 and 2, and asked Danny about persistent sessions, which became his PR #119.
  - **Teams report messages never arrived:** likely a webhook setting missing on the server. You raised it with Danny.
  - **Redis/WSL setup** for Playwright (Nov 23–26). You installed Redis yourself and added the fixes to the README.
- **Not yours:** the Jenkins/CI work (Danny).

**Tool help/hinder stories (session search, Dec 3)**. Dates are approximate; your words are in quotes.
- **Claude Code as the main tool (help and hinder):**
  - Its safety check blocked it twice, so you ran the commands yourself: opening Ubuntu as root, and adding Danny's second account as a reviewer (`gh pr edit 38`).
  - Windows line endings broke its edits several times.
  - It made wrong first guesses that only measuring fixed: the flaky Playwright test, and the coverage undercount.
  - It said the Redis notes were "pushed to PR #125" after #125 had already merged, so they never reached main.
  - It cleared old Playwright videos and had to re-record them.
  - A response cut off mid-task ("try again").
- **Playwright (Nov 23–26, `docs/Playwright Notes.md`, PR #125):**
  - The backend log filled with Hibernate lines and hid the "Started" message.
  - A setup "passed" without working, which taught you to check outcomes.
  - `isVisible()` doesn't wait, but `expect().toBeVisible()` does (hiccup 6).
  - A strict locator failed because the message appeared twice (hiccup 7).
  - Your own calls: plan around the 60-second cooldown, and don't run in parallel because it "is likely to trip up the login system".
- **`npm init playwright` vs. Vitest (Nov 23):** Vitest picked up the Playwright example file and crashed with a misleading version error, which would have broken `npm test` for everyone. Fixed by moving the tests to `frontend/e2e/` (commit d3032f3).
- **Redis/WSL:**
  - Install, Nov 26: "wsl isn't installed. i don't know my sudo password", "how do i leave ubuntu?", then "ok it worked, redis is installed".
  - Recording, Nov 30: WSL shut Redis down after the last command, and the backend had to start after Redis. The fixes went into the e2e README.
- **Coverage and the first GitHub Actions workflow (PR #136, today):** "we were supposed to include this in vscode/github". Added coverage tools (JaCoCo, Vitest), a Tests workflow on Actions, and Coverage Gutters in VS Code. Numbers: 91.6% frontend and 87.5% backend overall; Playwright alone covers 65.3% and 44.5%. **Also relevant to Testing Infrastructure and Testing Strategies.**
- **A test that only fails on Windows:** found in the Nov 4 coverage run. `EmailQueueTests.spacesOutSendsEvenWithSeveralWorkers` failed locally (coarse Windows timers) but passed on Linux in PR #136.
- **Git merges:**
  - Oct 5: a photo-upload conflict ("we should use our version"), plus a Windows path-length limit in `node_modules`.
  - Oct 9: "you're not changing main yet right?" Main was merged into your branch, and the tests ran (232 + 86) before PR #38.
  - Oct 12: main was 19 commits ahead and conflicted with Cici's #54.
- **Java 21 setup (Oct 2):** `JAVA_HOME` was right, but 17 came first on the system PATH, and your open terminal still had the old PATH. `gh auth login` timed out, so you finished the device-code login yourself.
- **Jenkins deploys logged everyone out** (Nov 9–16): "we've been restarting the server a lot today i bet its that". This is the tool side of the Unauthorized bug.
- **Low memory:** Docker plus Elasticsearch plus the dev servers. Uninstalling Docker took free memory from 1.4 GB to 5.9 GB, and servers were still killed repeatedly afterwards.

**✅ Chosen story: the caching login bug (#117 → #121)**. Facts from the PR #121 description:
- **Symptom:** right after logging in, users were sent back to the login page.
- **Cause:** the home page read the stored user (`CurrentProfileProvider`) instead of asking the server. Right after `verify-code`, the stored answer still said "nobody's logged in", so the page redirected to `/login` **about 40 ms** after login.
- **How it was found:** the Playwright setup logged in through the real login page. A recording of page changes showed `/` → `/login` 40 ms after `verify-code`.
- **Why the unit tests missed it:** "each one sets the stored user to one fixed state; none covered the switch from logged out to logged in."
- **Fix:** a single file. After login, logout or account deletion, report `loading: true` until the new answer arrives. A new unit test fails without the fix and passes with it.
- **Timeline:** #117 merged 2026-11-23T05:58:24Z. #121 opened 2026-11-23 17:55 UTC and merged 21:45 UTC. The PR says the bug was on main but "will be on the live site with the next deploy", so it was likely caught before real users saw it. Check that.
- **Good for Testing Strategies too** (unit tests check states, end-to-end tests check transitions). Pick one page as the main home for it.
{{< /notes >}}

## Location in the project
- [PR #136](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/136): coverage tools, Coverage Gutters, and the GitHub Actions test workflow
- [Commit d3032f3](https://github.com/grinnell-csc324-fall-2026/skill-trade/commit/d3032f3): installing Playwright and keeping its tests apart from Vitest
- [docs/Playwright Notes.md, Hiccup 1](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/c9a51bd406d6b2d057e1e0d234ae97d7b39df1a1/docs/Playwright%20Notes.md#L164): the Vitest/Playwright conflict

## My contributions
NA

## Use of generative AI
All of my coding and development work was done using Claude.

## Discussion
The primary development tool I used this semester was Claude Code. I was able to implement features and fix bugs very quickly, and get a quick eagle-eye view of the project or step-by-step explanations for problems. Claude also wrote unit tests and pushed code as we worked. However, the AI is not infallible and we often had to backtrack and rework first attempts. In future, I would try to lay out plans in more detail before beginning, and create project-specific skills and tools for working with agentic models.

We wrote code in VS Code, which is a great all-in-one IDE, and late in the project we used the [Coverage Gutters](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/136) to assess our test suites. The only major downside here was running servers often killed my laptop. My group used Git and GitHub to manage our shared files and tasks, Vitest for unit tests that run on each PR, and Playwright for end-to-end testing.

These last two actually caused some trouble at first. When I first installed Playwright, Vitest tried to run Playwright's filler test since each library uses the same file naming conventions. To [fix this](https://github.com/grinnell-csc324-fall-2026/skill-trade/commit/d3032f3), I needed to move Playwright's tests into a new folder [`e2e`](https://github.com/grinnell-csc324-fall-2026/skill-trade/tree/c9a51bd406d6b2d057e1e0d234ae97d7b39df1a1/frontend/e2e) and have Vitest ignore the folder.