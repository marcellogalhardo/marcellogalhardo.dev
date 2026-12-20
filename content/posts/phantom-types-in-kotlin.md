---
title: "Phantom Types in Kotlin"
date: 2026-12-20T00:00:00+00:00
draft: true
tags: ["kotlin", "software-engineering"]
---

A phantom type is a type parameter that appears in a class declaration but is never used in its properties or methods. Its only job is to give the compiler extra information so invalid states fail at compile time instead of runtime.

## Why It Matters

It is easy to accidentally swap values that share the same underlying type, like passing a `postId: String` where a `userId: String` is expected, or calling a method on an object that is in the wrong state.

You can solve this by creating a separate wrapper class for every case, or you can use a single generic `value class` with a phantom type parameter to get compile-time safety with minimal boilerplate and no extra runtime allocation.

## Type-Safe IDs

A common example is tagging IDs with the entity they belong to:

```kotlin
@JvmInline
value class Id<T>(val value: String)

data class User(val id: Id<User>, val name: String)
data class Post(val id: Id<Post>, val title: String)

fun fetchPosts(userId: Id<User>): List<Post> = TODO()

val userId = Id<User>("u-123")
val postId = Id<Post>("p-456")

fetchPosts(userId) // Compiles
fetchPosts(postId) // Compile error: expected Id<User>, found Id<Post>
```

Notice that `T` is never stored or referenced inside `Id`. It only exists for the type checker.

## Compile-Time State Transitions

Phantom types are also useful for encoding simple state machines so illegal transitions cannot even be written:

```kotlin
sealed interface DocumentState {
    data object Draft : DocumentState
    data object Published : DocumentState
}

@JvmInline
value class Document<S : DocumentState>(val content: String)

fun Document<DocumentState.Draft>.edit(newContent: String): Document<DocumentState.Draft> =
    Document(newContent)

fun Document<DocumentState.Draft>.publish(): Document<DocumentState.Published> =
    Document(content)

fun Document<DocumentState.Published>.shareUrl(): String =
    "https://example.com/docs/${content.hashCode()}"
```

With this setup:

```kotlin
val draft = Document<DocumentState.Draft>("Hello")
val updated = draft.edit("Hello, Kotlin")
val published = updated.publish()

published.shareUrl() // Compiles
draft.shareUrl()     // Compile error
published.edit("x")  // Compile error
```

Instead of guarding each method with `check(state == Draft)` at runtime, the compiler enforces the transition rules.

## Tradeoffs Worth Knowing

- **Type erasure:** `T` does not exist at runtime. You cannot branch on `is Id<User>`, and comparing `Id<User>("1") == Id<Post>("1")` as `Any` evaluates to `true`.
- **When to use dedicated types instead:** If two concepts need different validation or behavior (such as `Email` and `PhoneNumber`), separate `value class` types are clearer than a shared phantom type.
- **Java interop and serialization:** Generic `value class` types can be less ergonomic from Java and with some serialization libraries than concrete wrappers.

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️
