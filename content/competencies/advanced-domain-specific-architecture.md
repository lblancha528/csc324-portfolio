---
title: "Advanced: Domain-Specific Architecture"
weight: 13
date: 2026-11-13
draft: false
---

{{< notes >}}
**STATUS: 🟡 Skeleton (Dec 15), 4 XXX.** The paragraph structure is set. Check the "third facet" against the code first (see the evidence below).

**📎 Evidence (Dec 15)**
- **Your three facets, checked against the code:**
  - **2-minute window:** `FRESH_FOR_MS = 2 * 60 * 1000` ([postStore.js lines 22–23](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L22-L23)). Note: a post isn't re-requested *automatically* after 2 minutes. It's re-requested the next time a page shows it, and the old copy stays on screen meanwhile (stale-while-revalidate, [usePost.js lines 6–12](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePost.js#L6-L12)).
  - **Staling events:** the table in [postCacheRules.js lines 1–20](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postCacheRules.js#L1-L20):
    - deleting a post removes it
    - saving your profile marks your posts stale
    - rating someone marks their posts stale
    - logging in, logging out or deleting your account empties the store

    Each rule runs only "after the server has confirmed it, so no page can forget one".
  - **⚠️ "Set from the server only once to avoid errors" / "resend policy":** this doesn't match anything in the post cache. Possible meanings:
    - (a) the *load-once* rule, but that's for the tag list and Community Agreement, not posts ([cache/loadOnce.js lines 1–16](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/cache/loadOnce.js#L1-L16), which calls itself "a different regimen from posts")
    - (b) the store only saves copies the **server** sent; edits save "the server's copy" (postCacheRules.js table)
    - (c) emptying the store on login and logout, so one account never sees another's cached posts

    Decide which one you mean.
  - **Other rules you could use:** at most 300 posts, dropping the least recently used ([lines 15, 25–26, 112–117](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L112-L117)); a 404 removes the post ([usePost.js line 41](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePost.js#L41)).
- **Why it's *domain*-specific** (the prompt asks this): posts change (edits, ratings, profile changes), but not every second. Privacy depends on who's logged in, which is why the store is emptied on login and logout. Ratings change other people's posts.
- **Design notes:** [docs/Post Caching Notes.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Post%20Caching%20Notes.md)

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

Due to its nature as a post discovery platform, GrinnSkill must handle storing, retrieving, and displaying a lot of information, sometimes repeatedly so. To reduce some of this load, I designed a caching regimen that stores post data locally with the client to reduce the frequency of calls to the server.

XXX paragraph on what is being solved/ why caching helps

This regimen has three main facets: each post stays fresh for at most 2 minutes before being marked stale, posts may be marked stale earlier than 2 minutes in the event of certain user actions, and list information is only loaded once per login session.

XXX paragraph on the 2 minute window

XXX paragraph on the staling events

XXX paragraph on the load once policy