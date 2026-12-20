---
title: "Good Contracts Over Small Functions"
date: 2026-12-20T00:00:00+00:00
draft: true
tags: ["software-engineering"]
---

Function length is often treated as a primary signal for code quality. A 500-line function is obviously hard to read, and small, focused functions are great. Still, size on its own feels like a proxy for something more important: **the contract**.

Splitting code *just* to make functions smaller doesn't always reduce complexity. Sometimes it only spreads the same complexity across more places.

## When Splitting Makes Things Harder

In [*A Philosophy of Software Design*](https://web.stanford.edu/~ouster/cgi-bin/book.php), John Ousterhout points out that splitting a function purely for length often produces **shallow** or **conjoined** methods: methods whose signatures are almost as complex as their bodies, or that cannot be understood without jumping back and forth to read their callers and siblings. Making each helper 8 lines long makes the parent look tidy, while actually increasing the cognitive load for the reader.

This gets even worse when the split helpers share mutable state and only work in one exact order:

- Step 1 mutates some shared state.
- Step 2 assumes step 1 already ran.
- Step 3 cleans up what steps 1 and 2 touched.

[*The Pragmatic Programmer*](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) calls this **Temporal Coupling**: if functions have to be called in a specific order, they are coupled, even if they live in separate methods.

## Carmack's Take

[John Carmack on Inlined Code](https://web.archive.org/web/20250402022820/http://number-none.com/blow/blog/programming/2014/09/26/carmack-on-inlined-code.html) puts this well:

> In the years since I wrote this, I have gotten much more bullish about pure functional programming, even in C/C++ where reasonable. The real enemy addressed by inlining is unexpected dependency and mutation of state, which functional programming solves more directly and completely.
>
> However, if you are going to make a lot of state changes, having them all happen inline does have advantages; you should be made constantly aware of the full horror of what you are doing. When it gets to be too much to take, figure out how to factor blocks out into pure functions (and don't let them slide back into impurity!).

Keeping stateful, order-dependent logic inline doesn't make it pretty, but it keeps it honest. Everything that mutates state is visible in one place, which also makes it easier to spot which pieces can actually be factored out as pure functions.

## A Better Question

Instead of asking *"Is this function too long?"*, it can be more useful to ask:

- Does the extracted function have a clear contract (explicit inputs, explicit output, minimal hidden state)?
- Can someone understand what it does without reading its caller first?
- Does extracting it actually hide complexity instead of just moving it elsewhere?

When the answer is yes, even a 3-line helper is worth extracting. When the answer is no, a longer function that reads cleanly top-to-bottom can be the simpler option until a cleaner boundary shows up.

Good contracts tend to produce small functions anyway, just for the right reasons.

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️
