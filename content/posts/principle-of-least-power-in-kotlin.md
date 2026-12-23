---
title: "Principle of Least Power in Kotlin"
date: 2026-12-20T19:12:00Z
draft: true
description: "Applying the Principle of Least Power in Kotlin: pick the simplest language feature that solves the problem."
tags: ["kotlin", "kmp", "software-engineering"]
---

> **Note:** Inspired by Li Haoyi's [Strategic Scala Style: Principle of Least Power](https://www.lihaoyi.com/post/StrategicScalaStylePrincipleofLeastPower.html). Credit for the idea and structure goes to him.

This guide assumes **Kotlin-first code** without Java interop constraints. If your API must be called cleanly from Java, some rungs (such as top-level functions, default arguments, or `suspend`) carry different tradeoffs.

Kotlin gives you many ways to solve the same problem: top-level functions, lambdas, `data class`, `sealed interface`, coroutines, `Flow`, context parameters, inheritance, DI frameworks. Having options is great, until a codebase mixes all of them without a clear rule for when to use which.

The **[Principle of Least Power](https://www.w3.org/DesignIssues/Principles.html#PLP)** gives you a simple default: **use the least powerful feature that solves the problem.**

## Philosophy: Principle of Least Power

### Complexity Is Your Enemy

Every extra abstraction has a reading cost. A reader looking at a top-level function taking a `String` and returning an `Int` understands its entire contract in seconds. A reader looking at a generic base class with `lateinit` fields and reflection-based wiring has to trace half the codebase first.

### Don't Fear Refactoring

Most over-engineering comes from fear: "what if we need to swap this later?" In Kotlin, static types and IDE refactoring make moving up the ladder cheap. Start simple. Move up one rung only when a concrete requirement forces you to.

### Don't Over-Engineer

Power is a tradeoff. More powerful tools let you do more, which also means they allow more ways to go wrong and make code harder to reason about. Pay for power only when you need it.

## Immutability & Mutability

### Immutability by Default

Prefer `val`, [read-only collections](https://kotlinlang.org/docs/collections-overview.html) (`List`, `Map`, `Set`), and immutable `data class` types. Immutable values are safe to share across coroutines and easy to reason about without tracking who mutated what:

```kotlin
data class User(val id: String, val name: String, val active: Boolean)

val activeUsers = users.filter { it.active }
```

### Mutability for Mutable Things

If you are modeling something that is inherently stateful (a cache, a connection pool, a UI state holder), mutating it directly is clearer than threading snapshots through every call site:

```kotlin
class InMemoryCache<K, V> {
    private val entries = LinkedHashMap<K, V>()

    fun get(key: K): V? = entries[key]
    fun put(key: K, value: V) { entries[key] = value }
}
```

### Mutability for Performance

In hot loops, allocating intermediate collections adds real GC pressure. Using a local `StringBuilder`, `IntArray`, or `ArrayList` is fine when performance matters:

```kotlin
// Avoid intermediate String allocations in hot paths.
fun joinIds(ids: IntArray): String = buildString(ids.size * 4) {
    for (i in ids.indices) {
        if (i > 0) append(',')
        append(ids[i])
    }
}
```

### Limit the Scope of Mutability

Even when you mutate internally, keep the mutation invisible to callers. Kotlin's `buildList` and `buildMap` make this natural:

```kotlin
// Mutate locally; expose read-only List to callers.
fun activeNames(users: List<User>): List<String> = buildList {
    for (user in users) {
        if (user.active) add(user.name)
    }
}
```

### No Double-Mutability

Avoid combining a `var` reference with a mutable collection:

```kotlin
// Avoid: both reference and contents can mutate.
var items: MutableList<String> = mutableListOf()

// Prefer: fixed reference, mutable contents.
val items = mutableListOf<String>()

// Prefer: reassignable reference, immutable contents.
var items: List<String> = emptyList()
```

### Event-Sourcing / CQRS

Do not adopt Event-Sourcing or CQRS just to stay "purely immutable." Unless you truly need audit logs, replay, or independent read/write scaling, standard state updates are far simpler.

## Published Interfaces

When designing a library or module API, move down this list only as needed:

### 1. Top-Level Functions with Standard Types

Zero new concepts for callers to learn:

```kotlin
fun parseCsv(input: String): List<List<String>>
```

### 2. Top-Level Functions with Custom Types

Introduce a small result or config type when standard types are no longer clear:

```kotlin
data class CsvTable(val headers: List<String>, val rows: List<List<String>>)

fun parseCsvTable(input: String): CsvTable
```

### 3. Instantiating Custom Classes

Require callers to construct an object when they need to manage lifecycle, configuration, or shared resources:

```kotlin
val client = HttpClient(timeout = 10.seconds)
val body = client.get("https://example.com")
```

### 4. Implementing Interfaces

Ask callers to implement an [`interface`](https://kotlinlang.org/docs/interfaces.html) when they need to provide multiple cohesive callbacks or a stateful integration point:

```kotlin
interface CacheStore {
    fun get(key: String): ByteArray?
    fun put(key: String, value: ByteArray)
}
```

If callers only need to supply one behavior, prefer a function type or `fun interface`. Keep interfaces small so adding capabilities later does not break existing implementations.

### 5. Inheriting from Classes

Last resort. [Inheritance](https://kotlinlang.org/docs/inheritance.html) couples callers tightly to your internal lifecycle and makes evolving the base class painful:

```kotlin
// Harder to evolve and compose than an interface or lambda.
abstract class BaseSyncJob {
    abstract suspend fun sync()
}
```

Prefer composition, lambdas, or an `interface` unless class inheritance is genuinely required.

## Data Types

Pick the simplest representation that models your data accurately:

### 1. Built-ins

Use `Int`, `String`, `List`, `Map`, `Duration`, etc. Do not wrap primitives unless type safety pays for the extra type (and when it does, consider [`@JvmInline value class`](https://kotlinlang.org/docs/inline-classes.html)):

```kotlin
@JvmInline value class UserId(val value: String)
```

### 2. Functions

If a parameter only needs one behavior, take a [function type](https://kotlinlang.org/docs/lambdas.html) `(T) -> R` (or a [`fun interface`](https://kotlinlang.org/docs/fun-interfaces.html) for readability) instead of a full interface:

```kotlin
fun interface RetryPolicy {
    fun shouldRetry(attempt: Int): Boolean
}
```

### 3. Simple `data class` (or `value class`)

Bundle related fields together with a [`data class`](https://kotlinlang.org/docs/data-classes.html) for structural equality and `copy()`:

```kotlin
data class Point(val x: Int, val y: Int)
```

In newer Kotlin versions with multi-field [`value class`](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0454-better-immutability-value-classes-MFVC.md) support ([KEEP-0454](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0454-better-immutability-value-classes-MFVC.md)), prefer `value class` over `data class` for pure immutable data holders:

```kotlin
value class Point(val x: Int, val y: Int)
```

A `value class` enforces immutability (`val`-only fields), removes object identity (aligning with JVM Project Valhalla), avoids the binary-compatibility traps of generated `copy()` and `componentN()` methods in public APIs, and allows the compiler/runtime to flatten allocations.

### 4. `sealed interface`

Model a closed set of states or variants with a [`sealed interface`](https://kotlinlang.org/docs/sealed-classes.html) so `when` is exhaustive at compile time:

```kotlin
sealed interface LoadState {
    data object Loading : LoadState
    data class Ready(val items: List<Item>) : LoadState
    data class Failed(val message: String) : LoadState
}
```

### 5. Ad-hoc Classes

Use regular classes when you need encapsulated mutable state, invariants, or custom lifecycle:

```kotlin
class RateLimiter(private val maxPerSecond: Int) {
    private var count = 0
    fun tryAcquire(): Boolean = TODO()
}
```

## Error Handling

### 1. One Failure Mode: `T?`

If there is only one obvious failure reason, return `null` (like `String.toIntOrNull()`). Kotlin's [null safety](https://kotlinlang.org/docs/null-safety.html) lets callers handle it with `?:` or `?.` without extra boilerplate:

```kotlin
fun parsePort(raw: String): Int? =
    raw.toIntOrNull()?.takeIf { it in 1..65535 }
```

### 2. Multiple Known Failure Modes: `sealed interface`

When callers need to react differently to distinct failures, return a sealed result:

```kotlin
sealed interface LoginResult {
    data class Success(val token: String) : LoginResult
    data object InvalidCredentials : LoginResult
    data object RateLimited : LoginResult
}
```

### 3. Unknown or Unexpected Failures: Exceptions

Network drops, corrupt disk state, or broken preconditions belong in [exceptions](https://kotlinlang.org/docs/exceptions.html) rather than polluting every signature:

```kotlin
fun readConfig(path: Path): Config {
    check(path.exists()) { "Missing config at $path" }
    return decodeConfig(path.readText())
}
```

### 4. Avoid `Result<T>` and `runCatching` for General Error Handling

Kotlin's `Result<T>` ([KEEP](https://github.com/Kotlin/KEEP/blob/master/proposals/stdlib/result.md)) was designed primarily for coroutine continuations (`Continuation.resumeWith`), not as a general-purpose error-handling type. It erases the failure type to `Throwable`, so callers do not get exhaustive compile-time handling like a `sealed interface`. Worse, `runCatching` catches every `Throwable` (including `Error` and coroutine `CancellationException`):

```kotlin
// Avoid: swallows CancellationException and hides failure types.
suspend fun loadUser(id: String): Result<User> = runCatching {
    api.fetchUser(id)
}
```

Prefer `T?`, a `sealed interface`, or catching specific exception types directly.

### 5. Never Error Flags

Avoid `var lastError: String?` or `var isValid: Boolean` alongside partial state. They are easy to forget to check or reset.

## Asynchronous Return Types

### 1. Return `T`

If the work does not need to suspend or block on I/O, keep it synchronous:

```kotlin
// Zero-pad cents so 105 formats as "1.05".
fun formatPrice(cents: Long): String =
    "${cents / 100}.${(cents % 100).toString().padStart(2, '0')}"
```

### 2. `suspend fun (): T`

For a single asynchronous result, [`suspend`](https://kotlinlang.org/docs/coroutines-basics.html) composes naturally with `try`/`catch`, structured concurrency, and [cancellation](https://kotlinlang.org/docs/cancellation-and-timeouts.html):

```kotlin
suspend fun fetchUser(id: String): User = api.getUser(id)
```

Avoid `runCatching` inside `suspend` functions: it catches `CancellationException` and silently breaks coroutine cancellation. If you catch broad exceptions in suspending code, always rethrow `CancellationException`:

```kotlin
suspend fun fetchUserOrNull(id: String): User? = try {
    api.getUser(id)
} catch (e: CancellationException) {
    throw e
} catch (_: Exception) {
    null
}
```

### 3. `Flow<T>`

Use [`Flow`](https://kotlinlang.org/docs/flow.html) only when you actually need multiple values emitted over time:

```kotlin
fun observeCartCount(): Flow<Int> = cartDao.observeCount()
```

Compared to `suspend`, flows add real complexity: cold vs. hot semantics, collection lifecycles, buffering, and operators. Do not return `Flow<T>` for a one-shot request.

### 4. Callbacks `(T) -> Unit`

Last resort (usually only when bridging legacy or platform APIs). Callbacks are harder to compose, cancel, and propagate errors through:

```kotlin
// Last resort: prefer suspend or Flow in Kotlin-first APIs.
fun fetchUser(id: String, onSuccess: (User) -> Unit, onError: (Throwable) -> Unit)
```

## Dependency Injection

Start at the top and move down only when the current level hurts:

### 1. Hardcode It

If a helper is only used in one place and needs no substitution in tests, call it directly:

```kotlin
fun normalizeEmail(raw: String): String = raw.trim().lowercase()
```

### 2. Function Parameter

Pass the dependency directly to the function that uses it:

```kotlin
fun isExpired(expiresAt: Instant, now: () -> Instant = Clock.System::now): Boolean =
    expiresAt < now()
```

### 3. Constructor Injection

When multiple methods share the same dependencies, group them in a class and pass dependencies via the constructor:

```kotlin
class SessionService(
    private val loadSession: suspend (String) -> Session?,
    private val now: () -> Instant = Clock.System::now,
) {
    suspend fun activeSession(id: String): Session? =
        loadSession(id)?.takeIf { it.expiresAt >= now() }
}
```

Start by wiring constructors manually. It stays explicit, easy to trace, and requires zero build tooling.

### 4. Compile-Time DI Framework

When the object graph grows large enough that manual constructor wiring becomes repetitive, move up to a compile-time DI framework (using generated code) to automate the wiring without changing how your classes declare their dependencies.

### 5. Abstract Members

If a class is split across interfaces or base types, declare the dependency as an `abstract val` or `abstract fun`:

```kotlin
interface SessionFeature {
    val now: () -> Instant
    fun isExpired(expiresAt: Instant): Boolean = expiresAt < now()
}
```

### 6. Context Parameters

For truly cross-cutting concerns (logging, tracing, transactions) that would otherwise clutter every signature, Kotlin [context parameters](https://kotlinlang.org/docs/context-parameters.html) ([KEEP-0367](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0367-context-parameters.md)) avoid manual threading:

```kotlin
context(logger: Logger)
fun processOrder(order: Order) {
    logger.info("Processing ${order.id}")
}
```

Use sparingly because dependencies become implicit. For deeper guidance on when context parameters fit an API, see Alejandro Serrano Mena's KotlinConf 2026 talk [Context Parameters and API Design](https://www.youtube.com/watch?v=O1nTwf0QPj4).

### 7. Global Mutable State / `ThreadLocal`

Last resort. Hard to trace, easy to leak across tests, and fragile under concurrency:

```kotlin
// Hard to test and easy to leak across coroutines.
object GlobalClock {
    var now: () -> Instant = Clock.System::now
}
```

### 8. Avoid Setter Injection

Assigning `lateinit var` dependencies after construction creates half-initialized objects and runtime `UninitializedPropertyAccessException` crashes:

```kotlin
// Avoid: object can be used before dependency is set.
class SessionService {
    lateinit var now: () -> Instant
}
```

Prefer constructor injection.

### References

- [Strategic Scala Style: Principle of Least Power (Li Haoyi)](https://www.lihaoyi.com/post/StrategicScalaStylePrincipleofLeastPower.html)
- [Axioms of Web Architecture: The Rule of Least Power (W3C)](https://www.w3.org/DesignIssues/Principles.html#PLP)
- [KEEP: Encapsulate Successful or Failed Function Execution (`Result`)](https://github.com/Kotlin/KEEP/blob/master/proposals/stdlib/result.md)
- [KEEP-0367: Context Parameters](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0367-context-parameters.md)
- [KEEP-0454: Better Immutability in Kotlin (Multi-Field Value Classes)](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0454-better-immutability-value-classes-MFVC.md)
- [Context Parameters and API Design (Alejandro Serrano Mena, KotlinConf 2026)](https://www.youtube.com/watch?v=O1nTwf0QPj4)
