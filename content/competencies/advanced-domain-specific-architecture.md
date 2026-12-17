---
title: "Advanced: Domain-Specific Architecture"
weight: 13
date: 2026-11-13
draft: false
---

{{< notes >}}
**STATUS: ✅ Done, approved by PM (Dec 17).**

**📎 Evidence (Dec 15)**
- **Your three facets, checked against the code:**
  - **2-minute window:** `FRESH_FOR_MS = 2 * 60 * 1000` ([postStore.js lines 22–23](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L22-L23)). Note: a post isn't re-requested *automatically* after 2 minutes. It's re-requested the next time a page shows it, and the old copy stays on screen meanwhile (stale-while-revalidate, [usePost.js lines 6–12](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePost.js#L6-L12)).
  - **Staling events:** the table in [postCacheRules.js lines 1–20](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postCacheRules.js#L1-L20):
    - deleting a post removes it
    - saving your profile marks your posts stale
    - rating someone marks their posts stale
    - logging in, logging out or deleting your account empties the store

    Each rule runs only "after the server has confirmed it, so no page can forget one".
  - **Correction (Dec 16): load-once IS part of PR #117.** It's Step 5 of the caching work, for the **tag list and the Community Agreement text**, not posts. Your "load once" facet is right. Details for the paragraph ([Post Caching Notes, Step 5, lines 158–182](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Post%20Caching%20Notes.md#L158-L182)):
    - It loads **once per visit** (memory only, so a page reload starts over), not once per login session. The tag list is even kept *across* logins, because it's the same for everyone.
    - The Agreement reloads only when a **newer version** is known, or if accepting fails because it changed while the user was reading.
    - Before: tags were fetched every time the Create/Edit form opened, and the Agreement was fetched by the agreement screen, the agreement page *and* every report form.
  - **The best domain argument is the "three regimens" table** ([lines 176–180](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Post%20Caching%20Notes.md#L176-L180)). Data that changes at different rates gets different rules:
    - posts change occasionally, by anyone → **time-based** (2 minutes)
    - who's logged in changes at specific moments → **event-driven**
    - tags and agreement text almost never change → **load once**
  - **"The Problem" before #117** ([lines 5–11](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Post%20Caching%20Notes.md#L5-L11)):
    - four separate fetches (feed, search, your posts, a single post)
    - clicking a card re-fetched a post the feed already had, with a spinner
    - after editing a post, other screens kept their old copy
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
[PR #117](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/117) updated a few lines in many files, but the primary new functionality is in the following folders and files.
- [frontend/src/cache](https://github.com/grinnell-csc324-fall-2026/skill-trade/tree/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/cache)
- [frontend/src/components/auth](https://github.com/grinnell-csc324-fall-2026/skill-trade/tree/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/components/auth)
- [frontend/src/hooks](https://github.com/grinnell-csc324-fall-2026/skill-trade/tree/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks)
- [frontend/src/Posts](https://github.com/grinnell-csc324-fall-2026/skill-trade/tree/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts)
- [frontend/src/Profile](https://github.com/grinnell-csc324-fall-2026/skill-trade/tree/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/profile)

The Claude notes of the planning sessions for the caching regimen are in [docs/Post Caching Notes.md](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Post%20Caching%20Notes.md)

## My contributions
I guided Claude through implementing the caching regimen and made key decisions throughout the process.

## Use of generative AI
Code, tests, documentation, and session write ups written by Claude.

## Discussion

Due to its nature as a Post discovery platform, GrinnSkill must handle storing, retrieving, and displaying a lot of dynamic information, sometimes repeatedly so. To reduce some of this load, I designed a caching regimen that stores Post data locally with the client to reduce the frequency of calls to the server.

Prior to the merging of [PR #117](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/117), each screen fetched and stored its own copy of whatever data it needed. For example, the Community Agreement list was fetched by the Community Agreement page on new logins, the Agreements page revisitable in Settings, and by the Report menu available from many pages. Similarly, the list of Tags was separately fetched every time the user opened a New Post form. Additionally, for each Post, each screen that displayed it made its own fetch request. Thus, for example, when opening the full-page view of a Post by clicking the card view of that Post on the main Search page, the full view page would request the Post data from the server, often briefly requiring a loading screen as the information was fetched, even though the Search page already had that data available. This impetus is also described in [Post Caching Notes](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Post%20Caching%20Notes.md).

```js
return apiRequest(query ? `/api/posts?${query}` : '/api/posts')
```
[Posts.js before PR #117 line 21](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/9e93e345022a1323d94f9a3ceba27c6e73330877/frontend/src/api/posts.js#L21)

```js
return apiRequest(query ? `/api/profile/me/posts?${query}` : '/api/profile/me/posts')
```
[Profile.js before PR #117 line 32](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/9e93e345022a1323d94f9a3ceba27c6e73330877/frontend/src/api/profile.js#L32)

Both code snippets above show a page the needs Post data making a direct request to the server. In these and other places, each page that wanted to display Post data was making its own API request. After PR #117, pages with lists of data (e.g., Search page) fill the cache with recent data and opening a Post (full page view) reads from the cache, or requests the server if the Post is not cached yet. The updated versions of the same code are visible below, in which list page requests for Post data for full page view are requested from the server, then stored in the cache.

```js
return storingPosts(apiRequest(query ? `/api/posts?${query}` : '/api/posts'), pagePosts)
```
[Posts.js after PR #117 line 37](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/api/posts.js#L37)

```js
return storingPosts(apiRequest(query ? `/api/profile/me/posts?${query}` : '/api/profile/me/posts'), (page) => page?.posts)
```
[Profile.js after PR #117 line 38](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/api/profile.js#L38)

Since each screen was storing its own copy, over time or due to errors, these copies might get out of sync with each other. For example, if a user edits one of their Posts, other pages that display that Post would not reload the data until the Post was specifically opened or the page was reloaded.

Our caching regimen has three main policies distinguished as Time Based, Event Driven, and Load Once. The nature of the site (domain) guided this split (architecture) as each of these policies deal with a different data category that must be updated and handled in different ways. This is because any user can update communally-accessed data (their Posts) at any time, meaning stored data can become out of date after only a short time. Additionally, certain actions might only affect *other* users' data, and all pages of the site rely on the integrated privacy of the current user and their privileges. Thus, it's crucial to know what data is available when and to who. Each policy of the regimen deals with data of a different lifespan, so to speak, with different inciting actions, and so the regimen has different priorities for each.

Post data is the most likely to update frequently and can be changed by anyone at any time, so it is considered unfresh after a short, fixed amount of time (2 minutes), as shown in the snippet below. Notably, counting a Post that is stored in the cache as unfresh does not automatically rerequest that Post's data from the server. Instead, the next time that Post needs to be displayed, the page will display the stale data briefly while the new data is requested and the page updates. This eliminates the loading screen when opening a Post that should be available. 

```js
/** How long a fetched post counts as up to date. */
export const FRESH_FOR_MS = 2 * 60 * 1000
```
[postStore.js lines 22-23](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L22-L23)

Portions of Post data can change for a number of actions the current user takes. Besides the 2-minute freshness window, Post data must be updated when a Post is created, edited, or deleted, when the user updates their Profile, when a Rating is made or updated, and upon a change in account status (login, logout, or delete account). The table below from [`Post Caching Notes.md` lines 131-137](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Post%20Caching%20Notes.md#L131-L137) outlines the events that might cause a user's Post-related data to change. Some data are marked as stale, which jumps right to the 'display stale, call server' event that happens with unfresh cache data. Again, an unfresh or stale Post in cache does not automatically send an API request to refresh the data. The next time that data is needed, the stale/unfresh-ness ensures the data is checked from the server.

| Event | What changes on posts | Store action | Called from |
|---|---|---|---|
| You create or edit a post | That post | Save the server's copy | `api/posts.js` |
| You delete a post | It no longer exists | `forgetPost` | `api/posts.js` `deletePost` |
| You save your profile | Your name, photo, and details on all your posts | Mark your posts stale | `api/profile.js` `updateMyProfile` |
| You rate your exchange partner | Their star averages, shown on all their posts | Mark their posts stale | `api/exchanges.js` `ratePartner` |
| Log in, log out, delete your account | What you're allowed to see about other users | Empty the store | `api/auth.js` `verifyCode` and `logout`; `api/profile.js` `deleteAccount` |

The last facet of the caching regimen deals with site-wide data that could change but is unlikely to do so, or with significant infrequency. In practice, this is the list of recognized Tags and the text of the Community Agreements/ list of Agreements. This information may in practice be changed as the site grows, but for the most part will be the same to all users for the duration of the time they spend on the site, if they interact with it at all. Hence, the policy here is to load the Community Agreement and the Tags list once per page load. The below snippet shows this policy in action.

```js
// Tags only change when the team adds some, so the list is loaded once per visit
// and reused every time a post form opens (see cache/loadOnce.js). It's the same
// for every user, so it's kept across logins.
export const getTags = loadOnce(() => apiRequest('/api/tags'))
```
[Tags.js lines 8-12 (reformatted)](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/api/tags.js#L8-L12)

While the Tags list actually downloads every time the page is loaded, the Community Agreement decides whether to reload based on whether the version number has changed. The Community Agreement can then only be marked as stale and refetched on a server level update, such as the version changing (which triggers every user to review the Community Agreements on their next login). The below snippet shows the check made during the login sequence that decides whether to redownload the Community Agreement.

```js
export async function getAgreement(atLeastVersion) {
  const agreement = await loadAgreement()
  if (atLeastVersion != null && agreement.version < atLeastVersion) return loadAgreement.reload()
  return agreement
}
```
[onboarding.js lines 22-26](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/api/onboarding.js#L22-L26)