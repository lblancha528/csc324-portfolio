---
title: "Engineering: Collaboration"
weight: 12
date: 2026-11-09
draft: false
---

{{< notes >}}
**STATUS: ✅ Done (Dec 17).**
- **To do:** review merged **PR #135** (Cici, "Show Red Dot for Pending Exchange Requests") on GitHub. Leave real comments on specific lines, write them yourself, then cite the review link here.

**📎 Candidate instances (Dec 15).** The prompt needs 4, including a bug, a PR you filed, and a code review **you performed**.
- **(1) Bug, filed and resolved with others: "Unauthorized" when reporting (Nov 16).**
  - You and Cici found it together.
  - The cause: logins were kept only in the server's memory (lost on every deploy), and sessions expired after 30 idle minutes.
  - You fixed 1 and 2 in PR #114, and asked Danny about persistent logins, which became his **PR #119**.
  - A real back-and-forth across all three of you.
- **(2) A PR you filed with back-and-forth: #114**
  - Cici approved it with a comment (and the approval landed about 30 seconds before your last fix).
  - It connected your report UI to Danny's reporting backend (#109).
- **Coordination on Danny's #107 / #109 (Nov 15):**
  - You sent Danny the rule numbering and key system to use in reporting (#53).
  - Your branch and his conflicted in `SettingsPage.jsx`.
  - Danny closed #107 and folded the fixes into #109.
  - Your comment on #107 was Claude-written, so cite the coordination, not the comment's text.
- **Cici's Nov 15 messages:** she flagged the #107 conflict, and found a bug during interviews that Danny fixed. Those are Teams messages, not GitHub (question for PM).
- **(3) Code review: still missing.** #135 merged on Dec 7 with no review, and there are no open PRs now.

**PM, Dec 4:** **Code review: review Cici's PR #135, "Show Red Dot for Pending Exchange Requests" (the notification badges; still open).** Due about Dec 18. Write the review yourself.
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**Plan (PM meeting, Nov 13)**
- Four instances of collaboration.
- **Do at least one code review using GitHub's built-in review/commenting features within the next 5 weeks (by about Dec 18).**

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- Four instances, each tied to commits, PRs and/or issue numbers: a bug filed or resolved, a PR filed, a code review performed, plus one more.
- For each: what work was done, what difficulties needed communicating with peers, and how they were resolved.

**Evidence found**
- Bug: issue #70 (you filed and closed it); bug-fix PR #29 (the 401 tag bug).
- PR filed: any of your 12 merged PRs.
- Fourth-instance candidates: the merge conflict with Cici's PR #54; the Docker/Elasticsearch decision with Danny.
- **Missing:** a code review by you.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Still missing: a code review by you.** No formal GitHub reviews or inline comments from you on PRs #106–135. Your comment on #107 was written by Claude, so it doesn't count as your review unless you disclose that. **Deadline: about Dec 18.**
- **Bug candidates:**
  - #71 "Can't delete accounts": you filed it Oct 28, and Cici fixed it in PR #126 (Nov 29).
  - #121: login redirect, found by your Playwright tests and fixed by you.
  - "Unauthorized" on reports: found with Cici, led to Danny's #119.
- **PRs filed since Nov 13:** #105, #108, #114, #117, #121, #122, #125.
- **More instances:**
  - you merged teammates' PRs #109, #113, #115, #119, #120 and #123
  - Danny's commit 10e9ca2 (as YifanWen) loads report rules from your Community Agreement
  - you handed #111 to Cici
  - Cici drew the category icon for #122
  - your Playwright tests were adapted to Danny's #119 Redis logins (305dde3, 86c7616)
- **AI:** your PR descriptions and comments end with "Generated with Claude Code". Cite them by number, not as your own words.
{{< /notes >}}

## Location in the project
- [Issue #71](https://github.com/grinnell-csc324-fall-2026/skill-trade/issues/71): bug filed (Can't delete accounts)
- [PR #126](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/126): Cici's fix for #71
- [PR #114](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/114): PR filed (Report flag, Teams feedback, report fixes)
- [PR #135](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/135): my code review ([summary](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/135#pullrequestreview-6376857458))
- [Issue #53](https://github.com/grinnell-csc324-fall-2026/skill-trade/issues/53): Report feature planning
- [PR #107](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/107): Danny's first Report PR
- [PR #109](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/109): Danny's final Report PR, with my suggestions (merged by me)

## My contributions
I filed a bug, made a PR, did a code review, and communicated with my teammates to resolve conflicts in code and design.

## Use of generative AI
Comments on [issue #53](https://github.com/grinnell-csc324-fall-2026/skill-trade/issues/53), [PR #107](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/107), and [PR #114](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/114) are generated by Claude. Actionable decisions and follow-through were initiated by Danny and me for the bonus instance.

## Discussion

### A bug filed
Often to prepare for live demonstrations of GrinnSkill to the class, I wanted to delete my account to give the full perspective of a new user logging in for the first time. However, during an in person meeting in late October when I tried to do just that, I found the Delete Account button didn't react and simply gave an error and returned the User to the previous screen. I promptly filed [issue #71](https://github.com/grinnell-csc324-fall-2026/skill-trade/issues/71). This led to [PR #126](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/126) where Cici resolved this issue. This bug necessitated communication since the person who identified the bug (me) was not the one who implemented the feature that created the bug (Cici) and so was not in a position to make direct repairs. Cici's work with the Exchange process originally linked directly to Users, so deleting an account broke the system. After her fix, which anonymized this reliance, both Exchanges and Delete Account were more robust. This bug ended up being dropped down the priority list for a variety of reasons and so didn't get resolved for nearly a month after identification. This fix could have been made sooner if I had made a point to mention the bug directly, rather than quietly adding a bug to the issues list.

### A PR filed
I filed many PRs throughout the semester as I completed feature work. One to look at in particular is [PR #114](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/114) which wrapped up the reporting feature. Not only is it a good example of a PR in response to group discussion and live issues, but it also received decent feedback from Cici and was merged by Danny. This PR necessitated communication since Cici's PR review identified a few parts of the change that should be discussed as a group, such as backend testing, the Teams notification, and mobile screen views. We were able to communicate these concepts over Teams.

### A code review performed
Although unfortunately retroactive, I reviewed Cici's [PR #135](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/135) which added a small red dot to Exchanges that are waiting on User action. I examined each part of her modifications, opened the site, and left comments on possible fixes. In particular, I appreciated her use of `await` during testing, a lesson I learned with Playwright, and that she handles pending Offers differently from Active Offers that need a response. In terms of concerns in the PR, I noticed some of the tests used specifically my information, rather than some generic placeholder. I also mentioned that the red dot might not be colorblind user friendly, and the fact that the dot is not read aloud by screen readers might be difficult for some users. I recommended that the dot have a small animation to be more noticeable without color, if the location is not distinguishing enough. As for the screen readers, there is already another portion of text from Exchange cards that is read and serves largely the same function as the dot, so I wasn't so concerned about that part. When I was done, I messaged the group to have Cici look over my feedback. In the PR review, it's important to raise concerns to group members and ask questions about code that is unclear to ensure everyone understands and is working towards the same goal.

### Bonus collaboration
The final instance of collaboration I will highlight is the process of adding the Report feature. By mid October, the group was already considering the addition of a feature to report users misusing the site, but had a lot of open questions about the logistics of implementation. These were noted in [issue #53](https://github.com/grinnell-csc324-fall-2026/skill-trade/issues/53). Then, a month later, as I was overhauling UI elements across the site, I added a placeholder icon that would connect to the backend Report feature Danny was developing. During my work, I sent a note to Danny and the team about the new Community Agreement numbering system and keys and how Danny should incorporate them into the Reporting system. Shortly after, Danny opened [PR #107](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/107) with the Reporting feature, and Cici, in reviewing, noticed a conflict in Settings. The primary conflict was both the Tutorial and the Reporting features added new buttons in the same place at the bottom of Settings, so they needed to be ordered so they could both be displayed. I also commented that while the new feature did match the Agreement keys I provided, it did not actually read the rules, and suggested that the Report feature be muted during the Tutorial so users can't report the bot that simulates an Exchange. Danny was able to quickly incorporate this feedback and open [PR #109](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/109) with the improved feature, which I then merged. This moment in our project highlights why it's so important to keep up with your teammates' progress and commentary.