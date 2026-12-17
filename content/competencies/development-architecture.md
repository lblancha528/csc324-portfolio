---
title: "Development: Medium-Scale Architecture"
weight: 2
date: 2026-11-09
draft: false
---

{{< notes >}}
**STATUS: ⏳ Waiting on Self-learning (Dec 15).** It overlaps with Self-learning; finish that first.

**PM, Dec 4:** Not discussed directly. PM agreed Architecture and Self-learning overlap, and Self-learning is now the React-with-Claude learning you're doing.
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**Plan (PM meeting, Nov 13)**
- Mingled with, and partly interchangeable with, **Self-learning**. Both cover the process and findings of using Claude to retroactively understand React through the project's code.
- One page covers the **broad strokes** and the other the **realization(s)**. Which page is which is flexible.

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- What architectural pattern does the project use?
- What components result from it?
- What technologies or libraries does each component use?

**Evidence found**
- Backend (Spring Boot, Java 21): packages auth, email, exchange, image, match, post, profile, tag, user.
- Frontend (React 19, Vite): api / hooks / components / pages layers.

**To do:** a GrinnSkill architecture walkthrough, either in the skill-trade session or here. Take notes in your own words.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Architecture lesson (Nov 23, in your skill-trade session):** React, through Vite (:5173), to Spring (:8080), with H2, Elasticsearch, email and Teams behind it, plus the controller/service/repository layers.
- **Things you asked about while learning:**
  - how `useSyncExternalStore` and `peekPost` work
  - whether the rating problem was "an issue with the current arrangement or just a reality of the components", and "is there anything to be done to mitigate that trade off?"
- **New architectural pieces from your PRs:**
  - cache rules in the API layer (`posts/postCacheRules.js`)
  - a 401 "event bus" (`api/client.js:46`, `notifyUnauthorized`, with `CurrentProfileProvider` re-checking)
  - the one-page Exchanges layout (PR #105)
- **Gap:** there hasn't been a dedicated session yet on retroactively learning React through the project code, which is the plan for this page and Self-learning. Your notes from the moments above may be enough, or you could do a short session.
{{< /notes >}}

## Location in the project

## My contributions

## Use of generative AI

## Discussion
XXX finish self learning GrinnSkill with Claude, diagram of site, don't worry about overlap with selflearning. 