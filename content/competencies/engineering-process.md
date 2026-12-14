---
title: "Engineering: Process"
weight: 11
date: 2026-11-09
draft: false
---

{{< notes >}}
**📎 Evidence for your XXX spots (collected Dec 14)**
- **Duplicate work, "both implemented it differently":** on Oct 5, merging main into your `feature/upload-images` branch hit a conflict in `ImageSlots.module.css` (commit 489cca3). Both branches had styled the photo slots. You said: "we should use our version of how the images are displayed."
- **The overstep: reporting (Danny's feature) vs. your UI work:**
  - Your tutorial branch and Danny's reporting PR #107 both added things under the Settings form (a merge conflict in `SettingsPage.jsx`).
  - Your branch had already put a placeholder report flag in the chat header.
  - Your PR #114 (Nov 16) then replaced Danny's "⋯" report menu with a flag, and "connect[ed] the last pieces of reporting".
  - Danny closed #107 in favor of #109.
  - You'd know better whether this was the miscommunication.
- **Weak reviews caused problems:**
  - **Caching broke login:** Cici approved PR #117 with only "Looks good!" and merged it, and every login immediately bounced back to the login page. Nobody caught it until your Playwright test (fixed in #121, same day).
  - **A rushed approval:** #114 was merged 8 minutes after it opened, and you noticed "cici just accepted it as you finished". The approval landed about 30 seconds before your last fix commit.
  - **The Jenkins build broke:** Danny's #132 was self-merged with 0 minutes open and no review. Its tests needed a real Redis, which failed Jenkins builds #42 and #43 and needed fix #133.
- **The numbers (68 merged PRs):**
  - 55 were merged with **no review at all**
  - 27 were merged by their own author
  - only 7 had any written review comment
  - **0** ever requested changes
  - 0 inline code comments in the whole repo
  - Your line "reviewers did not inspect the code before approving merges" could be sharpened: most PRs never got an approval at all.

**PM, Dec 4:** PM says this is about the right amount of prose. The 2 XXX spots still need filling.
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**STATUS: ✅ Done (Dec 14).**

**Plan (PM meeting, Nov 13)**
- A reflection on the group's process, and your feelings about it.

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- What practices did the team use to manage, distribute and execute work?
- How well were they followed?
- What got in the way?

**Evidence found:** `docs/backlog.md`; `docs/sprints/` (you wrote `sprint-1-1.md`), the sprint-1 retrospective and `sprint-2-plan.md`.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Plan:** a reflection on group process and your feelings about it. That part comes from you.
- **Context to draw on:**
  - `docs/sprints/` has nothing after Nov 2. The last plan, `sprint-2-plan.md` line 39, assigned you "user study tasks and design the walk-through tutorial".
  - Every PR got two reviewers, but #108 merged with no formal review, and Cici approved #114 about 30 seconds before its last commit.
  - Cici's `code-quality-process.md` (Nov 23–29) and the team contract, issue #82 (closed Nov 30).
  - Your own words: "playwright doesn't really affect the group so i don't know that they would notice", and time pressure ("about 2 hours").
{{< /notes >}}

## Location in the project
PR history https://github.com/grinnell-csc324-fall-2026/skill-trade/pulls?q=is%3Apr

## My contributions
I participated in group discussions of standards (and lack thereof).

## Use of generative AI
Claude used to write most of committed code, and to commit. Planning docs mostly human written.

## Discussion
My group decided to divide work by feature rather than by frontend/backend to avoid having to wait for each other to finish various parts or ensure certain integral pieces lined up before being able to test. Some sprints, the work ended up being closer to a front/back split rather than featural (e.g., I did a major UI overhaul over fall break), but for the most part, we each took responsibility for individual features down the entire pipeline. This turned out well as we were able to work largely independently for most of the project. Only occasionally did we accidentally both implement something, but differently, and have to reconcile the differences. Once this was due to a miscommunication and overstep of the line between features. For instance, as I was revising the UI, I left a placeholder button for the 'report' feature that Danny was to add soon. However, I didn't communicate that well and Danny had already added a version of the report buttons to his branch. In the end, I connected the UI I had developed to Danny's new backend work, blending the conflicting sections into one. Although this example is very small, I think it highlights well the rarity of conflicts we had due to the featural split.

We used GitHub to manage our project across machines, which worked well. We also planned to enact code reviews before allowing updates to merge with main. This part didn't go so well. While we did consistently create pull requests with reviewers, in practice the reviewers (including myself) did not inspect the code before approving merges. 55 of 68 merged PRs (as of 12/14/26) have no recorded review on GitHub. Only half of the remaining PRs have a comment, typically something short like "nice", and no reviews requested changes or started a comment thread to discuss changes. Additionally, 20 commits were pushed straight to main without a PR. Some of these were during project setup, before a PR process was established, while some were just uploads of sprint retrospectives and other documentation. However, four of these direct pushes contained real code changes during the semester, all by Danny, and one other was a README update I did in late October. Although we only had a few conflict issues throughout the semester, we likely could have avoided or caught more if we had followed stricter code review processes. For instance, the caching regimen I implemented created a bug that prevented users from logging in. Cici approved this PR with "Looks good!", but the bug was soon caught when I began testing with Playwright and the simulated users couldn't log in. This could have been identified early in the process had a reviewer taken the time to pull the PR and open the site to view the changes. There are likely issues like this in PRs that I approved without inspection, too.

My group did not establish any coding standards before beginning coding and by the time it felt like an issue, it would have been a massive undertaking to retroactively standardize our code. Things like documentation comments and function signatures, architectural structures, and testing standards would have improved our cohesion and likely enabled us to integrate features more smoothly. At the end of the day, though, nearly 80% of commits have Claude as a co-author (although that may be an imperfect measure), so it was less of a problem if things didn't line up; Claude could see minor problems and either fix them on its own, or bring them up as something to discuss and review.  

You may see documents in our GitHub referencing group standards, such as CONTRIBUTING.md, pull_request_template.md, and docs/code-quality-process.md. However, these are retroactive, AI-generated (I suspect, since these were drafted very quickly and without discussion), and not group reviewed. Hence, I use them only as evidence that any procedural standards were added late in the design process, and, for the most part, not followed. 