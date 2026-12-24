---
title: "Non-Exhaustive Sealed Types in Kotlin"
date: 2026-12-24T22:42:00Z
draft: false
description: "Force an else branch on a Kotlin sealed type using a private inheritor so you can add new subtypes without breaking callers."
tags: ["kotlin", "software-engineering"]
---

Adding a new subtype to a public `sealed interface` or `sealed class` is a [source-breaking change](https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html) for callers writing exhaustive `when` expressions. [KEEP-0473 (Extensible Classes)](https://github.com/Kotlin/KEEP/blob/a421a824c8909a7e2ad81cc2fc0526d3a478e9fe/proposals/KEEP-0473-extensible-classes.md?plain=1#L4) mentions a simple workaround for sealed types that works in Kotlin today.

## The Workaround

Add a `private` inheritor inside the sealed type:

```kotlin
sealed interface Version {
    data object VERSION_0_9 : Version
    data object VERSION_1_0 : Version
    private data object Else : Version
}
```

Because `Else` is not visible to external callers, the compiler cannot treat a `when` expression over the public subtypes as exhaustive and forces an `else` branch:

```kotlin
fun label(version: Version): String = when (version) {
    Version.VERSION_0_9 -> "0.9"
    Version.VERSION_1_0 -> "1.0"
    else -> "unknown" // Required by the compiler
}
```

You can now add `VERSION_2_0` in a later release without breaking existing callers.

## Notes

- This workaround does not work for `enum class` because enum entries cannot be `private`. If an enum may grow later, replace it with a `sealed interface` using this pattern (or a `value class` with companion constants).
- The `Else` object never needs to be instantiated at runtime. Its visibility alone is enough for the compiler.
- The tradeoff is losing exhaustiveness checks altogether: callers will not get a compiler warning or error when you add a new subtype. KEEP-0473 explores language-level support to keep binary compatibility without giving up that signal.
