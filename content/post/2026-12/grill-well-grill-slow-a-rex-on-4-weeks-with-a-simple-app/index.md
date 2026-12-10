---
title: "Grill Well, Grill Slow: A REX on 4 Weeks With a Simple App"
description: "Four weeks building a tenant bills app with Claude Code, then a retro. The costliest rework came from recommendations I accepted too fast."
image: 2026-12-16-person-holding-a-stainless-tong-with-hamburger.jpg
imageAlt: "Person holding a stainless tong with hamburger"
date: 2026-12-16
categories:
  - Artificial Intelligence
tags:
  - Claude Code
  - Retrospective
---

For one year, I split my tenants’ bills and my household’s into a Google Sheet. It’s a simple job, but the Google Sheets formulas can’t be unit tested. So I thought it would be a good opportunity to convert the Sheet to a PWA web application. I rebuilt it as a Vue app and unit\-tested the formulas I had only ever checked by eye.

I spent four weeks on v1, about 2 hours 4 times a week, with Claude Code as my _teammate_. I leaned on Matt Pocock’s skills, starting with grilling (the agent questions me round after round and recommends an option for each question, and my answers then become specs and tickets). It’s my favorite skill of the skillset that Matt made.

At the end of those 4 weeks, I did a retro, another skill of Matt, and it taught me many things I felt went wrong during the build time, but it put light to the real reason why I had a bad feeling at some point of the building. The costliest rework didn’t come from Claude’s code. It came from my answers, 79% of which were a bare “yes” or “Let’s go with s” in a list of options to choose from at each question.

Let’s dive into my return on experience: what held, the rework that hurt, the lesson I almost got wrong, and what I changed in how I grill.

## What Went Well

Three things held from the first week to the last.

First, the functional breakdown. Issue [#2](https://github.com/JeremieLitzler/tenant-bills-app/issues/2) became 10 main specs, `F1 Auth` to `F10 Hosting and CI`, and on November 5th, those specs became 55 tracer tickets. A tracer ticket is a thin vertical slice that goes through every layer of the app at once, from screen to storage, so each one ships something you can run and check. For example, [#48](https://github.com/JeremieLitzler/tenant-bills-app/issues/48) took a single edit from the cell to the save queue and ended it as a commit in the data repository. Some of those tickets were later rewritten or dropped, but the shape of the breakdown carried the whole of v1.

Second, the prototypes. Each time a UI question came up, I asked Claude to build a throwaway prototype, I looked at it, sometimes on my phone, and the choice was made easily, without big consequences for the remaining work. For example, the period table had three versions side by side, and TanStack Table turned out harder for the grouped sections and simpler for nothing, so the app uses shadcn-vue’s plain table and that choice never moved. The homepage tiles, the dark mode palette and the printed settlement followed the same path.

Third, the golden record. While grilling to reach the issue 2 breakdown, Claude showed me many errors in my Google Sheet formulas. Once that cleanup was done, the Sheet became the golden record: using a python script, I generated a JSON fixture holding a randomized copy of one period’s inputs and every value the Sheet computes from them, which the unit tests compare the app’s formulas against. The basis for building the app was sound and the business rules around the formulas were settled. It paid off when a review found the formulas doc disagreeing with the fixture about the heat pump bill: the code followed the fixture, so the doc was the thing to fix.

## The Rework That Hurt: A Model Copied From the Spreadsheet

The costliest decision of v1 took me one letter to make. In the first round of the functional breakdown grilling, on October 26th, Claude asked how prices, occupants and previous meter indexes should carry over from one month to the next. In my Google Sheet, those cells hold `=[precedent month value]` style formulas: the value is inherited until I type over it. One question offered two options:

```plaintext
- a. Inherit at display time: an unedited cell has no stored value and shows the previous month's value, styled as "inherited". Changing a price in October then also changes November if November was never overridden.
- b. Copy on month creation: the value is written into the new month once; later changes to the previous month do not propagate.

Recommendation: a. It is exactly how the sheet behaves today (a formula until overwritten), and it avoids a silent divergence when you correct an earlier month.
```

My answer was “A”.

In plain terms, a month stored only what I had typed in it, and every other value was looked up from earlier months each time the screen displayed it. That single choice pulled in a sparse file where a missing key meant “take the previous month’s value”, a resolver tracking where each value came from, and special rules for the first month, a tariff switch and a replaced meter. Later answers stacked more rules on top, such as what happens when you empty a cell.

Three weeks later, while working on a domain ticket, I opened [issue 106](https://github.com/JeremieLitzler/tenant-bills-app/issues/106) because the period file structure “was too complex for no legitimate reason” (my own words to Claude). The grilling on issue 106 adopted option b: the app copies the values into a month when it creates it, and the special months disappear.

The code was the cheap part. The documents were the expensive part: all six founding architecture decision records (ADRs, the short files that record why a design choice was made) were replaced, about 25 tickets were rewritten, and the golden record JSON was regenerated.

Issue 106 also had a twist. While it simplified the model, it added scope: a period can now start in any month and grows one month at a time, and an _apply dialog_ offers to copy an edit to all the following months. As I write this article, issue 106 is the most valuable issue of all and I’m glad I took the time for it.

## The Lesson I Almost Got Wrong

Fast-forward to the retro I started on December 6th. The first story I thought was an issue was “backend first, UI late”. And I told Claude while running the `/retro` skill. I had built domain logic for weeks before any real period screen existed, so surely a screen would have shown me the model was too complex. I liked that story enough to act on it: Claude and I wrote a `/project-timeline` skill that puts screens on a dummy data file first, then domain logic, then persistence.

But, before merging it into my personal skillset, Claude and I checked the story against the repo and the 112 sessions on my computer. The evidence didn’t back it up:

- Issue 106 came out of the domain ticket [#57](https://github.com/JeremieLitzler/tenant-bills-app/issues/57) on November 17th, a day before the first real period table was merged. No screen was involved.
- A screen-first prototype on a sample file had existed since PR #23 on November 3rd. It even styled the values carried over from earlier months, and it didn’t reveal that the model was too complex.

So I closed [`dotfiles` PR #20](https://github.com/JeremieLitzler/dotfiles/pull/20) without merging it. **The skill would have addressed the wrong cause**.

The lesson I learned: I had a hunch and it was a wrong one. The data (the Claude Code sessions) revealed the real issue and, again, the LLM wasn’t at fault.

## Tickets Written Too Early

However, one thing is true: the 55 tracer tickets created on November 5th, the same day as the specs, were premature. They all described the old model, so when issue 106 replaced business logic twelve days later, every ticket had to go back through the new design: 25 issues rewritten, one closed and five new ones opened. A ticket written in advance is a promise to build the design settled in the past.

When I grilled the retro, I rejected that every ticket be detailed up front again, which felt overwhelming. The new rule keeps specs up front and writes detailed tickets for one spec at a time. Matt Pocock’s `to-tickets` skill isn’t mine to edit, so the rule lives in one line of my global `CLAUDE.md`:

```plaintext
Run `to-tickets` for one spec at a time, once the previous spec is built.
```

It’s untested yet. The next project’s retro will tell whether it holds. I think it should because, once the specification tickets are written, you can `/to-tickets` from one of them. As a consequence, if a domain issue occurs, then it impacts fewer items.

## Why I Said Yes: Too Much Text, Too Fast

Now, let’s talk about the root cause of my trouble that led to issue 106. Looking back at three v1 grillings, I counted 140 decisions. About 86% took Claude’s recommendation, and 79% of all decisions were a bare “yes” or “Let’s go with recommendation”. Nothing more.

Why choose the recommendation so often? **I wanted to go faster**, so I agreed without taking into account the big picture. Ok, let me blame Claude a bit: it often suggested more than I needed, but in the end **I took the decision to accept it**. Also, the rounds held more text than I could read: that first breakdown round asked 15 questions in about 1,800 words (actual measure for the sessions), and the period file grilling ran 11 rounds and about 10,500 words, with one round of 18 questions and about 2,400 words. So I read the recommendation and answered “Let’s go with recommendation”.

To be fair, not all the complexity came from Claude. The fixed twelve-month array (every period file created with exactly twelve months, from September to August) came from a schema I wrote myself, the need to mirror the Google Sheet, and the useless inheritance logic was my translation from the Google Sheets formulas to the application I need to replace it.

I first suspected the “Settled” recap at the top of each round, which restates past decisions in a few words. It didn’t overstate any of my answers, but in the breakdown grilling, its short lines dropped a detail, and that dropped detail reversed a rule without my seeing it. The other leak was a remark I wrote outside any answer heading in the closing grilling, right after a plain “yes” to a question:

```plaintext
It seems that there is unnecessary complexity in this grilling because of the "settlement adjustment" [...]
```

That line was never read. Too bad when you see the importance of it!

The grilling also removed complexity before any code existed. For four rounds, closing a period grew a versioned history of settlements and corrections across two files, and then the whole correction branch was withdrawn; ADR 0006 recorded it as “rejected as unnecessary complexity”, and ADR 0011, which replaced it, keeps that verdict. That cost a few rounds, many spent tokens and zero code.

## What I Changed in How I Grill

First, let me tell you that I made a `/grilling-rounds` skill. It started as an answer sheet: a _round_ file with the list of questions and a predefined area to answer each one, so I didn’t have to answer the grilling in the Claude Code CLI chat. Since the retro, the file is what I read, if I need to, while Claude asks the questions in the chat.

All the fixes landed in that skill that runs on top of Matt Pocock’s `grilling`.

The first fix ([`dotfiles` PR #19](https://github.com/JeremieLitzler/dotfiles/pull/19)) made rounds shorter. Each question about a flow, a state or a screen now carries a mermaid diagram or an ASCII mockup, so I answer from a picture rather than a lengthy paragraph. The grilling summary opens with a diagram of the outcome and keeps its prose short.

The second pass (`dotfiles` [PR #24](https://github.com/JeremieLitzler/dotfiles/pull/24)) acts where the recommendation is made. I first considered an “Is this now needed?” line at the end of each round, and I rejected it myself: “At the end of the round, I might tend to skip it with a fast decision”. A check placed after the decisions gets the same bare “Let’s go with recommendation” as the decisions themselves. So the check moved inside each recommendation.

Every recommendation now names the simplest option that does the job. When Claude recommends more than that, it must say what the extra buys and for which real use. A recommendation that reverses a settled decision, in the same grilling or an earlier one, names it. That is the guard against the detail dropped in the breakdown grilling: the “Settled” lines stay short, and the named reversal catches what a short line drops.

```plaintext
Illustrative example, not taken from a real session:

Recommendation: A, one rate per tenant. It is the simplest option that does the job.
B (a rate per tenant and per month) only buys a mid-year rate change, and no real use needs it today.
This reverses the rate decision settled in an earlier round.
```

The format changed too. Claude asks one question at a time with `AskUserQuestion`, the recommended option first. A question with no natural options goes to plain chat, where a long answer is easier to write. Each round still lives in a file I can consult in VS Code, kept in the session folder because some grillings have spanned a PC reboot. I can write anywhere in that file if I need: Claude keeps a copy and diffs the view file against it, so a comment between two questions is caught, not lost like my “unnecessary complexity” remark.

{{< blockcontainer jli-notice-note "About the 1 question at a time">}}

Yes, it seems inefficient, but I prefer to take the time, read the context, reflect properly and make the decision.

However, I’ll probably go to the maximum number of questions Claude Code can ask in one `AskUserQuestion` call, which is 4.

{{< /blockcontainer >}}

Finally, before I review the summary, a fresh subagent now reads every round, every answer and the summary, and reports any misstated answers, unnamed reversal or missing input. It reads the grilling without having made the recommendations, which is exactly the distance I lacked.

## Other Fixes From the Retro

The model rework was the expensive lesson, but the retro turned up smaller leaks too, each with a fix that fits in a line or a short file.

First, the code review. The implementer skipped it often enough that I started it by hand in at least 13 sessions, plus 4 reminders. The gate is now one line in the repo’s `AGENTS.md`: “no pull request until `/mattpocock-skills:code-review` ran on the branch and its findings went through `/implementation-feedback`“. It lives there rather than inside my `/open-pr` skill because I may switch to Matt Pocock’s `pr` skill. Findings with one obvious fix are approved in one batch question. The intricate ones are the ones that get hammered out, one \`AskUserQuestion\` at a time, using the same \`grilling\-rounds\` structure\. Each mention of a file is a live link\.

{{< blockcontainer jli-notice-note "But what is `/implementation-feedback`?">}}

It is a personal skill I made halfway through the build of my application to use `grilling-rounds` format to decide on the smells and judgment calls Claude reported.

{{< /blockcontainer >}}
Second, the decision docs had grown to about 3,000 lines that mostly repeated what the code already showed. Claude and I moved the decisions the code can’t show into ADRs, the glossary or the docs, and deleted the rest. Git history keeps it if I need to look back.

Last, the `docs/design-system.md` file. I introduced it when I started to see inconsistencies in the UI. If I were a designer, the design system would have been on the functional breakdown list, next to the domain and CI specifications. In 12 days from its introduction in the repository’s `docs` folder, it grew into a noisy file that contained repeated information. Today, it is 32 lines of principles, such as buttons that look alike and a design decision used twice becomes a component or a rule. Each rule names the component or token that applies it, never classes, and `AGENTS.md` keeps it from growing back: “Add a line only for a new principle or a new shared component, never classes or specific details.”

## Conclusion

The domain model I replaced three weeks after choosing it wasn’t a bug, and it wasn’t a build order. It was a recommendation that sounded reasonable, which I accepted in one letter. A recommendation is cheap to accept and expensive to undo, and the bill doesn’t land in the code. It lands in the ADRs and the tickets written on top of it and most of all, in the mental battle that I needed to take to say: “slow down”.

So I grill slower now. A few questions at a time, one to four depending on how much each one asks of me, the simplest option named first, and every extra justified by a real use. A grilling that takes longer to answer costs far less than a rewrite three weeks later. And I like it that way.

## Sources

- [The v1 retro summary](https://github.com/JeremieLitzler/tenant-bills-app/blob/main/docs/retros/2026-12-06-retro/GRILLING-SUMMARY.md) in the tenant-bills-app repository.
- [The research on what caused the rework in v1](https://github.com/JeremieLitzler/tenant-bills-app/blob/main/docs/retros/2026-12-06-retro/v1-rework-causes.md), with my verdicts on each cause.
- [The grilling summary that challenged the complexity](https://github.com/JeremieLitzler/where-do-i-use-matt-pocock-skills/blob/main/docs/grillings/2026-12-08-challenge-complexity/GRILLING-SUMMARY.md), where the fixes to my grilling skill were decided.
- [The catalog entry for this retro](https://github.com/JeremieLitzler/where-do-i-use-matt-pocock-skills/blob/main/retros/2026-12-06-tenant-bills-app-v1.md).
- [Matt Pocock’s skills](https://github.com/mattpocock/skills), the grilling, specs and tickets skills I used.
- The 112 sessions (plus 111 subagent transcripts) that Claude Code persisted under `~/.claude/projects` during v1.

If you liked this article…

{{< blockcontainer jli-notice-tip "Follow me">}}

Thanks for reading this article. Make sure to [follow me on X](https://x.com/LitzlerJeremie), [subscribe to my Substack publication](https://iamjeremie.substack.com/) and bookmark my blog to read more in the future.

{{< /blockcontainer >}}

Credit: Photo by Thiago Rebouças (`https://www.pexels.com/photo/person-holding-a-stainless-tong-with-hamburger-6545673/`)
