---
title: "Reduce Decisions in API Design"
date: 2026-12-20T00:00:00+00:00
draft: true
tags: ["api-design", "kotlin", "software-engineering"]
---

A surprising amount of API design friction comes from making decisions that didn't need to be made.

Every time an API invents a new verb, a new parameter order, or a new structural pattern, it creates cost on both sides: the author spends time debating arbitrary choices in review, and every caller has to stop and learn a convention that only exists in that one library.

The fastest way to avoid that is to look at what the language, standard library, or platform already does and match it.

## Match Existing Shapes, Not Just Names

In Kotlin, the standard library already settled a lot of API design questions:

- **Verbs:** A key-value container uses `get`, `set`, `put`, `getOrPut`, `remove`, and `contains`. Not `retrieve`, `register`, `fetchOrCreate`, or `delete`.
- **Conversions:** `as...` signals a cheap view or wrapper (`asSequence`, `asMap`), while `to...` signals a conversion or copy (`toList`, `toMap`).
- **Lookups:** Pairing a throwing call with a nullable one (`getValue` / `get`, `first` / `firstOrNull`) sets clear expectations without inventing custom result wrappers.
- **Parameter order:** `key` comes before `defaultValue` (`getOrDefault(key, defaultValue)`). `old` comes before `new` (`replace(oldValue, newValue)`). Required parameters come first, optional parameters with defaults next, and the trailing lambda last.
- **Member order:** When implementing an interface or extending a base class, mirroring the base declaration's method order removes another arbitrary choice and keeps diffs predictable.

None of these are rules because they are mathematically superior. They are valuable because they are already in every caller's head.

## Predictability Is a Feature

When an API follows the standard library and platform conventions, autocomplete becomes documentation. A developer who knows `MutableMap` can guess how a map-like container behaves without reading KDoc or opening source files.

Breaking an established convention should require a strong reason. "I liked this name slightly better" is almost never enough to pay the tax of making every caller re-learn it.

## Spend Your Decisions Where They Count

Good API design still has hard decisions: ownership, lifecycle, mutability, nullability, and how the API will evolve without breaking callers. Those are the choices worth debating.

Delegating the small, arbitrary ones to the standard library and platform frees up attention for the ones that actually matter.

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️
