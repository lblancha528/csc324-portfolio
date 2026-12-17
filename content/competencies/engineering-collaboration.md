---
title: "Engineering: Collaboration"
weight: 12
date: 2026-11-09
draft: false
---

{{< notes >}}
**STATUS: 🟡 On the right track, per PM (Dec 17).** Finish the 4 instances: bug #71, PR #114, the #135 review, and the reporting chain #53 → #107 → #109. Note in Use of generative AI that the #53, #107 and #114 comments were Claude-written.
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

## My contributions

## Use of generative AI

## Discussion

A bug filed: Often to prepare for live demonstrations of GrinnSkill to the class, I wanted to delete my account to give the full perspective of a new user logging in for the first time. However, during an in person meeting in late October when I tried to do just that, I found the Delete Account button didn't react and simply gave an error and returned the User to the previous screen. I promptly filed [bug #71](https://github.com/grinnell-csc324-fall-2026/skill-trade/issues/71) on the issue. This led to [PR #126](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/126) where Cici resolved this issue.

A PR filed: I filed many PRs throughout the semester as I completed featural work. One to look at in particular is [PR #114](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/114) which wrapped up the reporting feature. Not only is it a good example of a PR in response to group discussion and live issues, but it also received decent feedback from Cici and was approved by Danny,.

A code review performed: Although unfortunately retroactive, I reviewed Cici's [PR #135](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/135) which added a small red dot to Exchanges that are waiting on User action. I examined each part of her modifications, opened the site, and left comments on possible fixes XXX

PR 135, Cici's red dot feature

bonus: process of reporting feature, 53-communicating-107-107-114

XXX comments on 53 107 114 are ai