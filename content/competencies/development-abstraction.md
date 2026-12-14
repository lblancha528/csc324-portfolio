---
title: "Development: Medium-Scale Abstraction"
weight: 1
date: 2026-11-09
draft: false
---

{{< notes >}}
**PM, Dec 4:** Add code snippets and citations (already on your to-do list).
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**STATUS: 🟡 Draft done (Dec 3), needs a revisit.** TODO: add citations and specific code examples (e.g. the `usePost(id)` hook, the private Map and `keyFor = String(id)`; file:line refs are below). Fill in *Location in the project* (PR #117 plus file paths).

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

## My contributions
This feature was designed and guided by me, expanding on my groups work connecting frontend to backend.

## Use of generative AI
Code for the caching regime was written by Claude in small steps with my close review and direction between each. Claude was also retroactively used to analyze and understand the codebase.

## Discussion
One instance of abstraction in GrinnSkill is built into the caching regime. Through the caching, a post is stored locally to avoid re-requesting the same information many times, and, more to the point, is one object that many different views pull from to display posts in different ways. A post contains many pieces of information from different fields, such as the title, description, images, want-in-return text, timeframe text, category and tags, and location information, as well as who made the post, when it was created, when it was updated, and the average rating score associated with the post. Rather than sending individual requests for each of these data every time the site needs to display a post, it is all bundled together in one location. 

To achieve this, each post is stored as a private Map entry with the post ID as its key. In addition to the post data as sent from the server, this Map adds cache-related information such as when the post was last fetched from the server and whether it is stale. any page that needs to display post information sends a request using the post ID and a single 'usePost(id)' function that handles requests without giving pages direct access. Pages that need to use post data cannot access or modify the post data in the Map directly. 

This single function handles a variety of data needs without giving direct access to the data. This limiting of access is important for a few reasons. By bundling (and caching) we significantly reduce the times we are requesting information from the server. With many users and posts, this can quickly bog down the system. Additionally, by keeping one local copy in the Map, we ensure displays are consistent among themselves. Even if post data changes mid-request, the pages pull from the Map until it is updated with a response from the server, preventing anything from getting out of sync. This bundling also simplifies the code of display pages and creates a single point of failure that is much easier to test than each page making individual requests. In having one 'hub' that all post data requests funnel through, we can easily monitor and control what is used and how effectively.