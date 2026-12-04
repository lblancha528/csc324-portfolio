---
title: "Design: Prototyping"
weight: 7
date: 2026-11-09
draft: false
---

{{< notes >}}
**STATUS: 🟡 Draft done (Dec 3), needs a revisit.** XXX in Discussion: should you explain all three prototypes or only yours? (Ask PM tomorrow.) Question 2 isn't covered yet, and the tutorial plan vs. as-built comparison isn't used yet (optional).

**Not discussed with PM yet.**

**Assignment asks** (paraphrased, check the [assignment page](https://osera.cs.grinnell.edu/csc324/portfolios/)):
- What design questions did your prototype(s) aim to answer?
- How were the prototype and the user study designed?
- What answers did they reveal?

**Evidence found:** `docs/prototyping/Prototyping.md` Question 3, lines 63–73 (you were the researcher; listing-display prototype with a script and results). Image: `images/prototype-listing-display.jpg`.

**New since Nov 13 (from your sessions and GitHub, as of Dec 3)**
- **Plan vs. what was built:**
  - `docs/GrinnSkill Walk-Through Tutorial Plan.md` is your plan (153 lines).
  - `docs/GrinnSkill Walk-Through Tutorial Plan (As Built).md` (303 lines, written by Claude) has "Changes From the Original Plan" at lines 45–53.
  - Comparing the two shows how the prototype changed.
- **A placeholder:** the report flag in PR #114 started as a stub. You had the report form removed until Danny's backend for #53 was ready.
{{< /notes >}}

## Location in the project
Our prototyping documents are found in skill-trade/docs/prototyping. 
Our main write up is in the top folder here, /prototyping.md. The /images folder contains both pictures of our paper and digital prototypes and the images used as filter icons later in the project. 

## My contributions
I conducted three interviews regarding question 3 below.

## Use of generative AI
I did not use AI for my part of this phase. I am unsure if Cici used AI to generate the digital prototype for her interviews, though I suspect so.

## Discussion
The primary questions my group had going into the prototyping phase were:

1. Can users find what they're looking for with the search features and filters? Which search method/feature do they prefer?
2. How do users prefer to identify and match with potential exchange partners? 
3. What information are users most interested in seeing when looking at a post? What information is most imporant and what is irrelevant?

For each of these, we designed a paper or digital prototype or set of paper prototypes to assess user preferences and comfort with our ideas.

For the first question, how users search, Cici made a digital version of what is now our main page with a search bar and filter icons at the top, and three columns of small post views underneath. The preview had very minimal functionality, such as being able to type in the search bar and click to enlarge posts. Have a look at skill-trade/docs/prototyping/images/prototype-random-page.png. We presented interviewee's with a scenario where they are looking for a specific skill and observed how they went about narrowing down the options to get there.

From this interview, XXX (do I need to explain all three prototypes or just what I worked on?)

I was responsible for interviewing and answering question 3. To this end, I made a paper prototype of what is now our full-page post display. This version has a large title and username at the top, three small images below, then a description, category tags, location, and timeframe to the left, and in the right column, a rating out of five stars, then the 'looking for' box, AI use, the send offer button, then a compatibility notification indication 'you' have something this user is looking for. See this at /images/prototype-listing-display.jpg. 

From this interview, I discovered that users generally found this page easy to read and understand at a glace. Titles for the different types of information were more helpful than potentially abstract icons. Users found the five-star rating to be the most important information when considering whether to send an offer. To that end, users wanted to see more information about the other person's experience, number of past matches, and more identifying information. 

