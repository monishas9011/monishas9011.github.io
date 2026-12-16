---
layout: single
title: "Are we fixing the basics before we build the tools?"
date: 2026-12-16
categories: [thoughts]
tags: [technical-writing, automation, ai, documentation, findability]
author_profile: true
header:
  teaser: /assets/images/blog10-header.png
---

<img src="/assets/images/blog10-header.png" alt="Illustration: a busy automation and AI tooling machine sits on a cracked foundation labelled The Basics, with missing steps, broken search, out-of-date info, walls of text, and inconsistent labels. It pours out a pile of docs while a confused reader can't find a missing step." style="width: 75%; display: block; margin: 0 auto 1.5em auto;">

Technical writers are building more tools than ever. Agents that draft docs from tickets. Scripts that audit a help center. Pipelines that feed dashboards. Checkers that crawl every page on a site.

I've built my share of them, and I've written about [where to start with automation]({% post_url 2026-09-06-setting-up-automation-as-a-technical-writer %}). But lately I keep coming back to a harder question: are we fixing the basics before we build the tools?

---

## What readers actually struggle with

Ask the people who send your docs to customers every day what gets in the way. You'll rarely hear "we need docs faster." You're more likely to hear things like this:

- **The answer exists, but nobody can find it.**
- **Search puts the wrong article first.**
- **The steps skip a step,** or never tell you how to check that it worked.
- **The page is hard to read:** dense tables, weak headings, walls of text.

None of these is a tooling problem. Every one is a basic: the kind of thing in the first chapter of any style guide.

That's the uncomfortable part. It's easy to spend a year making docs faster to produce while readers' problems sit in the docs we already have.

## Automation amplifies what's underneath

A tool is only as good as what it reads.

If labels are inconsistent, a filter quietly drops content. If a data field is never filled in, a metric reports zero and looks like a finding. If a script can't tell a failed request from an empty result, it produces a clean, confident, wrong number.

None of those are automation failures. They're basics that the automation exposed, or worse, hid.

AI makes this bigger. Drafting agents, answer bots, and support assistants all read the docs we already have. If a doc is wrong, or two docs disagree, the AI repeats the mistake confidently, to every reader who asks. A wrong doc that a person might skim past becomes an answer.

A tool that reports a failure as a finding is worse than a tool that crashes. A crash tells you to look. A number tells you to stop looking.

## Sorting symptoms vs. fixing causes

Here's a pattern worth watching for. Reader feedback piles up, and the instinct is to build something to triage it: read every comment, sort it, route it.

But look at the feedback first. It often clusters on a handful of articles, for the same reason: they're out of date. A triage tool would sort those comments beautifully. It wouldn't fix a single article.

Sometimes the best automation decision is not to build the tool, and fix the docs instead.

## So should we stop building tools?

No. The tools worth building have something in common: they find basics that people can't find by hand. A link checker that crawls every page. An audit that spots duplicates and stale articles across a large help center. These are jobs where scale beats attention.

That's the line I'd draw. **Automate the finding. Keep people on the fixing.** And fix the basics before you automate the making.

## A basics check before you build

Before you build a tool for your docs, ask:

1. **Can readers find it?** The right article comes up on the first search, in the reader's words, and related articles link to each other.
2. **Can readers follow it?** It says who it's for and what must be true first, no step is missing, and the reader can tell it worked.
3. **Can readers read it?** Clear headings, short sections, and tables only where they help.
4. **Is it there in time?** The doc is ready when the reader first needs it, not after.
5. **Can your tool trust its input?** Labels are consistent, and fields are actually filled in.

If the answer to most of these is no, start with the articles readers struggle with most. The best tool you can build this quarter is a fixed doc.

---

## The takeaway

Speed on top of shaky basics just ships the shaky basics faster.