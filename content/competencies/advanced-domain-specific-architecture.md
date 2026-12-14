---
title: "Advanced: Domain-Specific Architecture"
weight: 14
date: 2026-11-13
draft: false
---

{{< notes >}}
**PM, Dec 4:** **Confirmed by PM:** this is the right competency for the caching work (#117).
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**Which advanced competency is this? Confirm with PM.** "Advanced development" was mentioned. Domain-specific architecture is a guess.

**Plan (PM meeting, Nov 13)**
- A **regimen for caching** post data: when to reuse the locally stored post, and when to override it with a new database query.
- Tied to the post views plan in *Abstraction*.

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)): (domain-specific architecture)
- What architecture arose from the domain or technology?
- What problem does it solve?
- How?

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Built: PR #117.** `docs/Post Caching Notes.md` has a **"three regimens" table:**
  1. **Time-based (posts):** fresh for 2 minutes (`postStore.js:23`). After that, show the stored copy and refresh in the background ("show whats in memory first then pull again if its old", your choice). Holds at most 300 posts, dropping the least recently used.
  2. **Event-driven (`postCacheRules.js` lines 23–44):** deleting a post forgets it; saving your profile marks your posts stale; a rating marks the partner's posts stale; login, logout or deleting an account clears everything. The logged-in user is re-checked only when the server answers 401 ("invalidate on evidence", commit e901e2b).
  3. **Load once (`cache/loadOnce.js` lines 22–53):** tags and agreement text. It shares a request already in progress, drops failures, and has `.reload()`.
- **Your choices:** start small; memory only; you extended the policy to the logged-in user; for the rating trade-off you chose option 1, with the 3-day editable ratings plan in mind, and asked for option 2 to be noted in the PR.
- **Still to confirm with PM:** that this is the right advanced competency.
{{< /notes >}}

## Location in the project

## My contributions

## Use of generative AI

## Discussion
