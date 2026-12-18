---
title: "Design: Prototyping"
weight: 7
date: 2026-11-09
draft: false
---

{{< notes >}}
**PM, Dec 4:** **Only explain YOUR prototype (Question 3).** Remove the XXX and the other two prototype paragraphs.
_Applies to every page: Engineering Process is about the right amount of prose. The other pages need more **code snippets and specific citations**. Cite AI at the page level (the Use of generative AI section). You can email PM before Dec 14 to check factual or process pages; design pages need an in-person check._

**STATUS: ✅ Done (Dec 4).** Only your own prototype is explained, per PM, and no XXX is left. Optional: more specific citations or images, if time allows.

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
Our main write up is in the top folder here, /prototyping.md. The /images folder contains both pictures of our paper and digital prototypes (/prototype-... .png) and some images used in prototyping and the end UI. 

## My contributions
I conducted three interviews regarding question 3 below.

## Use of generative AI
I did not use AI for my part of this phase. 

## Discussion
The primary questions my group had going into the prototyping phase were:

1. Can users find what they're looking for with the Search features and Filters? Which search method/feature do they prefer?
2. How do users prefer to identify and match with potential Exchange partners? 
3. What information are users most interested in seeing when looking at a Post? What information is most important and what is irrelevant?

For each of these, we designed a paper or digital prototype or set of paper prototypes to assess user preferences and comfort with our ideas.

I was responsible for interviewing and answering question 3. To this end, I made a paper prototype of what is now our full-page Post display. This version has a large title and username at the top, three small images below, then a description, Category Tags, location, and timeframe to the left, and in the right column, a Rating out of five stars, then the 'looking for' box, AI use, the Send Offer button, then a compatibility notification indication 'you' have something this user is looking for. See this at /images/prototype-listing-display.jpg. 

From this interview, I discovered that users generally found this page easy to read and understand at a glance. Titles for the different types of information were more helpful than potentially abstract icons. Users found the five-star Rating to be the most important information when considering whether to send an Offer. To that end, users wanted to see more information about the other person's experience/ability, number of past matches, and more identifying information. 

