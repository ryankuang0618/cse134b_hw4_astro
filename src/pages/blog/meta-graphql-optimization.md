---
title: "Cutting GraphQL Queries by 36% at Meta"
date: "2025-09-15"
excerpt: "How I identified and fixed redundant GraphQL queries in Meta's Agent Connect UI, improving performance and maintainability."
readTime: "8 min read"
---

This summer at Meta, I worked on internal tooling for Hack (Meta's PHP dialect) and GraphQL. One of my main projects was tackling a performance issue in the Agent Connect UI that had been bugging the team for a while.

## The Problem

Agent Connect is an internal tool at Meta, and the UI was making redundant GraphQL queries—way more than necessary. This wasn't just a performance issue; it made the codebase harder to reason about and maintain. When I dug into it, I found queries being triggered multiple times for the same data, sometimes on the same page render.

The question was: how do we fix this without breaking existing functionality?

## Investigation Phase

I started by instrumenting the codebase to track where queries were being called. GraphQL is great for fetching exactly what you need, but it's also easy to accidentally over-fetch or duplicate queries when components don't share data properly.

After analyzing the query patterns, I discovered:
- Multiple components were independently fetching the same user data
- Some queries were being re-triggered on state changes that didn't actually need fresh data
- The query structure itself could be optimized by batching related fields

## The Fix

I refactored the query logic to consolidate redundant calls. This involved:

1. **Moving queries up the component tree** - Instead of each component making its own query, I moved shared queries to parent components and passed data down through props.

2. **Implementing better caching** - GraphQL has built-in caching, but you need to structure your queries properly to take advantage of it. I normalized some of the query keys so the cache could recognize duplicate requests.

3. **Batching related queries** - Instead of making three separate queries for user data, permissions, and settings, I combined them into a single optimized query.

The result? **36% reduction in GraphQL queries.** Pages loaded faster, and the code became much cleaner.

## What I Learned

Working at Meta's scale taught me a few things:

- **Performance issues often hide in plain sight** - The redundant queries weren't obvious until I instrumented the code and measured them.
- **Caching is powerful but requires discipline** - You can't just slap a cache on everything and hope it works. You need to think about cache keys, invalidation, and data consistency.
- **Code maintainability matters as much as performance** - The refactor didn't just make things faster; it made the codebase easier to work with for the next person.

## Beyond the Query Optimization

This was just one of many projects I worked on during my internship. I also led development of a Case Audit AI Internal Tool, which used LLM API calls for transcript analysis. That project involved designing the UI prototype, integrating the APIs, and gathering feedback from the team to iterate on features.

Overall, I delivered over 70 diffs during my time at Meta—completing all assigned milestones ahead of schedule and taking on two additional projects outside the intern scope.

The fast-paced environment at Meta pushes you to think critically about every line of code. When you're working at that scale, small inefficiencies get amplified. It's not just about writing code that works—it's about writing code that scales.

---

**Tech Stack:** Hack (PHP), GraphQL, React  
**Impact:** 36% reduction in redundant queries, improved page load times

