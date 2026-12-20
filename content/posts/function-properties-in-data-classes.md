---
title: "Function Properties in Data Classes"
date: 2024-11-29T16:09:00+01:00
draft: false
toc: false
aliases:
  - /posts/function-properties-in-data-classes-are-code-smells/
images:
- /logo.png
categories:
- software development
tags:
  - android
  - kotlin
  - kmp
---

Putting function properties in the primary constructor of a Kotlin `data class` comes with a subtle tradeoff.

A `data class` generates `equals()`, `hashCode()`, and `toString()` from its primary constructor properties. Because two separate lambda instances with identical behavior are compared by reference rather than behavior, adding lambdas to a `data class` breaks the value-equality semantics callers usually expect.

### Why It Matters

Kotlin generates key methods for data classes based on the properties in the primary constructor, such as:

- `equals()` and `hashCode()` for comparing instances.
- `toString()` for readable output like `"Person(name=John Doe, age=30)"`.

When you add function properties, the generated methods compare them by reference rather than behavior, which can lead to surprising results.

### Example: Data vs. Functions

#### Expected Behavior: Data Class with Data

```kotlin
data class Person(
  val name: String,
  val surname: String,
  val age: Int,
)

val p1 = Person("John", "Doe", 22)
// Person(name=John, surname=Doe, age=22)
val p2 = Person("John", "Doe", 22)
// Person(name=John, surname=Doe, age=22)
val p3 = Person("John", "Doe", 44)
// Person(name=John, surname=Doe, age=44)

// equals
println(p1 == p2) // true
println(p2 == p3) // false

// hashCode
println(p1.hashCode() == p2.hashCode()) // true
println(p2.hashCode() == p3.hashCode()) // false

// toString
println(p1.toString() == p2.toString()) // true 
println(p2.toString() == p3.toString()) // false
```

#### Unexpected Behavior: Data Class with Functions

```kotlin
data class UiState(
  val people: List<Person>,
  val eventSink: (UiEvent) -> Unit,
)
sealed class UiEvent

val s1 = UiState(listOf(), eventSink = {})
// UiState(people=[], eventSink=Function1<UiEvent, kotlin.Unit>)
val s2 = UiState(listOf(), eventSink = {})
// UiState(people=[], eventSink=Function1<UiEvent, kotlin.Unit>)
val s3 = UiState(listOf(), eventSink = { println("Effect") })
// UiState(people=[], eventSink=Function1<UiEvent, kotlin.Unit>)

// equals
println(s1 == s2) // false
println(s2 == s3) // false

// hashCode
println(s1.hashCode() == s2.hashCode()) // false
println(s2.hashCode() == s3.hashCode()) // false

// toString
println(s1.toString() == s2.toString()) // true 
println(s2.toString() == s3.toString()) // true
```

You can find the example above at [this link](https://pl.kotl.in/49cN7r5Wu).

### Issues in Detail

1. **Equality** (`equals`): Two separate lambda instances are not equal, even when their body is identical.
2. **Hash Codes** (`hashCode`): Two instances holding the same data produce different hash codes.
3. **String Representation** (`toString`): Functions print generic type names, so unequal instances produce identical strings.

For example, using an assertion library? You might encounter:

> "(non-equal value with same string representation)"

This happens because function properties can't be meaningfully compared or represented, causing `equals` and `toString` to behave inconsistently.

### Alternatives

If you want predictable value-based `equals()`, `hashCode()`, and `toString()`, keep function properties out of `data class` constructors:

- Use a regular `class`.
- Implement `equals()`, `hashCode()`, and `toString()` explicitly when you need them.

Using a regular class makes intent clear and avoids surprises from compiler-generated methods.

### F.A.Q.

#### 1. Functions are considered equal if they refer to the same instance. For example, you can assign them to a `val`.

Right, and that works as long as callers reuse the same function instance. The catch is that data classes are usually expected to compare by value, so passing a new lambda with identical behavior breaks equality.

#### 2. You can override `equals()`, `hashCode()`, and `toString()` in a `data class`.

Yes. Once you override all three manually, though, you give up most of the benefit of a `data class` aside from `copy()` and destructuring.

#### 3. The example you put forth looks a lot like what Circuit does, was that part of what prompted this article?

No. I have not used Circuit; this post is strictly about Kotlin's `data class` semantics, independent of Compose or any library.

That said, Zac Sweers (Slack/Circuit) reached out to clarify that Circuit leverages the Compose compiler [Strong Skipping](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping#lambda-memoization) for lambda memoization. You can find his comment [here](https://bsky.app/profile/zacsweers.dev/post/3lc42yw76cc2f).

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️

### References

- [Kotlin Data Classes Documentation](https://kotlinlang.org/docs/data-classes.html)
- [A Curious Case of Mistaken Identity](https://blog.mmckenna.me/a-curious-case-of-mistaken-identity)
