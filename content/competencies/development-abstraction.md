---
title: "Development: Medium-Scale Abstraction"
weight: 1
date: 2026-11-09
draft: false
---

{{< notes >}}
**📎 Evidence for snippets and citations (collected Dec 14; links are pinned to main at f3cb520)**
- **Location (PR):** [PR #117](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/117), merged Nov 23.
- **The store:** [`frontend/src/posts/postStore.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js)
  - [lines 28–29](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L28-L29): the private Map. `const entries = new Map()` holds id → { post, fetchedAt, stale }.
  - [lines 34–35](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L34-L35): `const keyFor = (id) => String(id)`. Ids are numbers from the API and strings from the URL.
  - [lines 37–48](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L37-L48): `savePosts`.
  - [lines 54–62](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L54-L62): `readPost`, which returns { post, fresh }.
  - [lines 22–26](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L22-L26): the rules as constants: `FRESH_FOR_MS` = 2 minutes, `MAX_POSTS` = 300.
  - [lines 1–20](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L1-L20): the header comment. It says "Pages don't talk to this directly", which backs up your "no direct access" point.
- **The one hook pages use:** [`frontend/src/hooks/usePost.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePost.js)
  - [lines 1–16](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePost.js#L1-L16): the caching rules (stale-while-revalidate), with usage `const { post, loading, error } = usePost(postId)`.
  - [lines 21–24](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePost.js#L21-L24): it subscribes, so every display of the same post updates together.
  - [lines 28–48](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePost.js#L28-L48): it skips the request when the stored copy is fresh (`if (stored?.fresh) return`).
- **Who uses it:** [`usePostForViewer.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePostForViewer.js#L19-L20) wraps it for `ViewPostPage.jsx` and `EditPostPage.jsx`.
- **Tests:** `postStore.test.js` and `usePost.test.js`. Unit-test coverage (run today): postStore.js 100% of lines; usePost.js 100% of lines and 92.9% of branches.
- **Design notes:** [`docs/Post Caching Notes.md`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/docs/Post%20Caching%20Notes.md)
- **Short snippets to paste:** lines 28–35 of postStore.js (Map plus keyFor) and lines 21–30 of usePost.js.

**PM, Dec 4:** Add code snippets and citations (already on your to-do list).
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**STATUS: ✅ Done (Dec 14).** Still ask PM on Dec 15 whether the snippets flow well and whether more code is needed.

**Plan (PM meeting, Nov 13): the post views plan**
- The front end makes **one** data query per post instead of many.
- A post becomes one set of information, stored locally on the client and reused to fill the different displays of the same post.
- Overlaps with the advanced development competency (the caching regimen). See *Advanced: Domain-Specific Architecture*.

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- What functionality is abstracted?
- How does it mechanically achieve the abstraction?
- What purpose does it serve?

**Status:** not built yet. This is new work in skill-trade.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Built: PR #117** (`feature/post-cache`, merged by Cici, approved). Commits 383b804, 086b05d, 812a2cc, f05b434, e901e2b, bdbcab3, c9aab0d, ad9fcc4.
- **The core abstraction:**
  - `frontend/src/posts/postStore.js`: an in-memory map from post id to `{post, fetchedAt, stale}`. Operations `savePosts` (lines 38–48), `readPost` (54–62), `peekPost` (69–71), `markStale` (80–84), `subscribeToPost` (97–106).
  - `frontend/src/hooks/usePost.js` lines 21–52: what every post display reads from.
  - `storingPosts` in `api/posts.js:14`: feed, search, getPost, create and update all save into the store.
- **Your framing (Nov 16):** a "single pull from the database for posts"; post views (card, medium view, full page); then "decide when to repull".
- **Results:** the browser made 0 repeat requests for `/api/posts/5` and `/api/auth/me`, and 1 for `/api/tags`. The frontend suite went from 450 to 479 passing tests.
- **Something you learned** (could go here or in Self-learning): you asked why the server sends integers but ids are stored as text. The answer: JSON gives a number, `useParams` gives a string, and a `Map` treats them as different keys. Hence `keyFor = String(id)` at line 35.
- **Your design notes:** `docs/Post Caching Notes.md` (Steps 1–5).
- **AI:** Claude wrote the code. You directed it in small steps ("do small steps and walk me through each").
{{< /notes >}}

## Location in the project
- [PR #117](https://github.com/grinnell-csc324-fall-2026/skill-trade/pull/117)
- [`frontend/src/posts/postStore.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js)
- [`frontend/src/hooks/usePost.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePost.js)
- [`usePostForViewer.js`](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/main/frontend/src/hooks/usePostForViewer.js)

## My contributions
This feature was designed and guided by me, expanding on my group's work connecting frontend to backend.

## Use of generative AI
Code for the caching regimen was written by Claude in small steps with my close review and direction between each. Claude was also retroactively used to analyze and understand the codebase.

## Discussion
One instance of abstraction in GrinnSkill is built into the caching regimen. Through the caching, a Post is stored locally to avoid re-requesting the same information many times, and, more to the point, is one object that detailed views pull from to display Posts in different ways. A Post contains many pieces of information from different fields, such as the title, description, images, want-in-return text, timeframe text, Category and Tags, and location information, as well as who made the Post, when it was created, when it was updated, and the average Rating score associated with the Post. Rather than sending requests for this data every time the site needs to display a full Post, it is all bundled together in one location. The primary Search page requests information from the server and stores it locally for detailed views to use later. Thus, any Post opened from the Search page will load instantly. 

To achieve this, each Post is stored as a private Map entry with the Post ID as its key. The Map is private since it's never exported, while the functions that can modify it are. The data is protected and only accessible through controlled channels.
```js
/** id (as a string) → { post, fetchedAt, stale }. A Map keeps insertion order, oldest first. */
const entries = new Map()

// ...

// Ids arrive as numbers from the API and as strings from page addresses (/posts/5): treat them the same.
const keyFor = (id) => String(id)
```
[postStore.js lines 28–35](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/posts/postStore.js#L28-L35)

In addition to the Post data as sent from the server, this Map adds cache-related information such as when the Post was last fetched from the server and whether it is stale. Any page that needs to display Post information sends a request using the Post ID and a single `usePost` function that handles requests without giving pages direct access. 
```js
const { post, loading, error } = usePost(postId)
```
[usePost.js line 4](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePost.js#L4)

For example, `usePostForViewer.js` wraps `usePost` and adds ownership data. The following code shows the same wrapper before and after PR #117, where the cache was implemented. 
```js
// usePostForViewer.js before PR #117: asks the server every time
const post = useApiData(getPost, postId)

// usePostForViewer.js after PR #117: goes through the cache
const post = usePost(postId)
```
[usePostForViewer.js before line 17](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/9e93e345022a1323d94f9a3ceba27c6e73330877/frontend/src/hooks/usePostForViewer.js#L17)

[usePostForViewer.js after line 20](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/f3cb520c05a9a038914bb9fb59f7173bda7ece05/frontend/src/hooks/usePostForViewer.js#L20)

Now, the wrapper first checks the cache for data, rather than the wrapper re-requesting information from the server each time. Because this change is at the wrapper level, no other pages that call `usePostForViewer` need to be updated to accommodate the caching, and don't need to know the cache exists.

This single function, `usePost`, handles a variety of data needs without giving direct access to the data. This limiting of access is important for a few reasons. By bundling (and caching) we significantly reduce the number of times we are requesting information from the server. With many users and Posts, this can quickly bog down the system. Additionally, by keeping one local copy in the Map, we ensure displays are consistent among themselves. Even if Post data changes mid-request, the pages pull from the Map until it is updated with a response from the server, preventing anything from getting out of sync. This bundling also simplifies the code of display pages and creates a single point of control that is much easier to test than each page making individual requests. In having one 'hub' that all Post data requests funnel through, we can easily monitor and control what is used and how effectively.