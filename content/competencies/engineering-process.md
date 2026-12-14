---
title: "Engineering: Process"
weight: 11
date: 2026-11-09
draft: false
---

{{< notes >}}
**PM, Dec 4:** PM says this is about the right amount of prose. The 2 XXX spots still need filling.
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**STATUS: 🟡 Draft done (Dec 3), needs a revisit.** 2 XXX spots in Discussion: (1) the overstep or miscommunication example, (2) a second issue caused by weak code reviews. Location / My contributions / Use of generative AI are still empty.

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
NA

## My contributions
I participated in group discussions of standards and lack thereof

## Use of generative AI
None

## Discussion
My group decided to divide work by feature rather than by frontend/backend to avoid having to wait for eachother to finish various parts or ensure certain integral pieces lined up before being able to test. This turned out well as we were able to work largely independently for most of the project. Only occassionaly did we accidentally both implement something, but differently, and have to reconcile the differences. XXX Once this was due to a miscommunication and overstep of the line between features. XXX

We used GitHub to manage our project across machines, which worked well. We also planned to enact code reviews before allowing updates to merge with main. This part didn't go so well. While we did consistently create pull requests with reviewers, in practice the reviewers did not inspect the code before approving merges. A few times, this caused issues, such as the overstep mentioned before and XXX. Ultimately, these were not critical issues, but they probably could have been avoided by better code reviews.

My group did not establish any coding standards before beginning coding and by the time it felt like an issue, it would have been a massive undertaking to retroactively standardize our code. Things like function tags, architectural structures, and documentation and testing standards would have improved our cohesion and likely enabled us to integrate features more smoothly. At the end of the day, though, we all used Claud for nearly all if not all coding, so it was less of a direct problem if things didn't line up since Claud could see major problems and fix them on its own. 

You may see documents in our GitHub referencing group standards, but these are retroactive, AI generated, and not group reviewed, hence I do not cite them here. 