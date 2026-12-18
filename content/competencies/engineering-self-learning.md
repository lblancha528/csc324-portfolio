---
title: "Engineering: Self-Learning"
weight: 10
date: 2026-11-09
draft: false
---

{{< notes >}}
**STATUS: ✅ Done (Dec 18).**

**PM, Dec 4:** **Topic: learning React with Claude, which you're doing now.** Keep a record of the sessions (questions asked, what clicked, quiz results) as you go.
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**Plan (PM meeting, Nov 13)**
- Mingled with, and partly interchangeable with, **Architecture**. Both cover the process and findings of using Claude to retroactively understand React through the project's code.
- One page covers the **broad strokes** and the other the **realization(s)**. Which page is which is flexible.
- (Earlier idea: the experience of coding with Claude, its problems and upsides.)

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- What technology did you learn, and how does it fit the project?
- How useful was it? Strengths and weaknesses compared with other tools.
- Describe one sticking point and how you resolved it.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Plan:** learning React through the project with Claude. The new evidence is in the Architecture notes: the ids question, `useSyncExternalStore`, the rating trade-off.
- **Strong record of learning, but it's Playwright, not React:** `docs/Playwright Notes.md` (409 lines):
  - learning chunks, and you read https://playwright.dev/docs/writing-tests
  - a **quiz log of about 15 questions**, where Claude corrected some answers: `await` vs. assertions retrying, `beforeAll`, storageState applying to the browser context rather than the page, specific vs. general locators
  - **7 hiccups** (real ones only): the Vitest/`.spec` clash, a setup step that "passed" without working, login bug #121, flaky `isVisible`, Redis/WSL problems
- **Decide with PM:** does Self-learning stay about React, or can it use Playwright? Playwright is also your advanced Testing Technologies sample, so avoid using the same material twice.
{{< /notes >}}

## Location in the project
NA

## My contributions
I used Claude to retroactively understand React and the frontend of GrinnSkill.

## Use of generative AI
Claude was used to explain the existing codebase.

## Discussion
Since I used Claude to write a lot of code very fast, I wasn't able to take the time to understand the components of my primary tools and the structures they uphold within the project. Thus, towards the end of the semester, I took time to examine the existing codebase and have Claude explain how each part connects to the whole.

This process felt a lot more like studying than coding, especially in comparison to writing and learning the code together from the start. It often felt overwhelming to pick a place to jump in, and the project felt too big to wrap my head around. To help, I instructed Claude to present a high-level description of the frontend, then picked a section that didn't make sense yet and requested to zoom in on that aspect in more detail. This process was helpful to get the broad picture, then the finer details, without getting lost in the literal code and syntax.

The technology I learned about was the React library and how it goes about composing a UI. React uses components that can be reused in many places across a site, making it easy to keep the look cohesive and consistent between pages. This is also one reason we chose an existing library over plain HTML. We use React as the foundation of our frontend and to create our UI.

One sticking point I encountered was in the Post ID type. While exploring, I noticed that IDs are output from the server as numbers, since the database stores IDs as numbers, but as strings from the page address, which is how React knows what page to display. I was confused why we had different instances of Post IDs to begin with and how they are used. Digging deeper, I learned the two instances come from the backend and frontend, respectively. This is relevant when we need to use the ID, since the [`Map` that handles caching](https://github.com/grinnell-csc324-fall-2026/skill-trade/blob/c9a51bd406d6b2d057e1e0d234ae97d7b39df1a1/frontend/src/posts/postStore.js#L28-L35) uses string keys, but the Post ID source may or may not give a string. Thus, we convert all IDs to strings before keying into the `Map`.