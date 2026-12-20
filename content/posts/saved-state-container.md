---
title: "SavedStateContainer"
date: 2026-12-20T00:00:00+00:00
draft: true
tags: ["android", "kotlin", "kmp", "savedstate"]
---

SavedState [1.6.0-rc01](https://developer.android.com/jetpack/androidx/releases/savedstate#1.6.0-rc01) introduces [`SavedStateContainer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/SavedStateContainer.kt;l=31;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), a Kotlin Multiplatform API that unifies the underlying storage behind AndroidX's saved state libraries.

## Why It Matters

For years, AndroidX had three separate saved state APIs, each with its own internal storage and restoration logic:

- `SavedStateRegistry` (`androidx.savedstate`)
- `SavedStateHandle` (`androidx.lifecycle:lifecycle-viewmodel-savedstate`)
- `SaveableStateRegistry` (`androidx.compose.runtime:runtime-saveable`)

Whenever two of them needed to work together (like Compose's `SaveableStateRegistry` bridging into an Activity's `SavedStateRegistry`), they had to manually consume restored state, convert formats, and register a `SavedStateProvider` to save it back.

Now, all three are backed by `SavedStateContainer`. Instead of gluing different registries together, they share one common layer.

The new APIs include:

- [`SavedStateContainer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/SavedStateContainer.kt;l=31;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) and [`SavedStateValue`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/SavedStateValue.kt;l=34;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) (SavedState 1.6.0)
- [`SavedStateRegistry.asContainer()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/SavedStateRegistry.kt;l=141;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) and [`getOrCreateContainer()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/SavedStateRegistry.kt;l=150;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) (SavedState 1.6.0)
- [`SavedStateHandle.asContainer()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel-savedstate/src/commonMain/kotlin/androidx/lifecycle/SavedStateHandle.kt;l=232;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), [`getOrCreateContainer()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel-savedstate/src/commonMain/kotlin/androidx/lifecycle/SavedStateHandle.kt;l=241;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), and [`getOrCreateSavedStateHandle()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel-savedstate/src/commonMain/kotlin/androidx/lifecycle/SavedStateHandle.kt;l=250;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) (Lifecycle 2.12.0)
- [`SaveableStateRegistry(container, canBeSaved)`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime-saveable/src/commonMain/kotlin/androidx/compose/runtime/saveable/SaveableStateRegistry.kt;l=91;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) (Compose Runtime Saveable 1.14.0)

## Basic Usage

A `SavedStateContainer` is a thread-safe, map-like container of `SavedStateValue` entries. Each `SavedStateValue` combines a `SavedStateProvider`, a `SavedStateRestorer`, and direct access to its `value`:

```kotlin
class IntSavedStateValue(
    override var value: Int = 0,
) : SavedStateValue<Int> {
    override fun saveState(): SavedState = savedState {
        putInt("value", value)
    }

    override fun restoreState(savedState: SavedState?) {
        value = savedState?.read { getIntOrNull("value") } ?: 0
    }
}

val container = SavedStateContainer()
container["counter"] = IntSavedStateValue(1)

// Save all registered values into a single SavedState.
val snapshot = container.saveState()

// Restore into a new container.
val restored = SavedStateContainer()
restored.restoreState(snapshot)

// Unconsumed state is preserved until a SavedStateValue is registered for that key,
// then restored immediately on put() / getOrPut().
val counter = restored.getOrPut("counter") { IntSavedStateValue() }
// counter.value == 1
```

If a `SavedStateValue` is already registered when `restoreState()` runs, it is restored immediately. If it is registered later, `SavedStateContainer` holds the unconsumed snapshot and delivers it as soon as the entry is added.

## Bridging Across Libraries

Because `SavedStateRegistry`, `SavedStateHandle`, and `SaveableStateRegistry` all share `SavedStateContainer`, connecting them requires no custom adapter code.

For example, wiring a Compose `SaveableStateRegistry` into a `SavedStateRegistry` (or a `SavedStateHandle`) is just two lines:

```kotlin
// From a SavedStateRegistry (or a SavedStateHandle)
val childContainer = savedStateRegistry.getOrCreateContainer("compose")

// Pass it directly to SaveableStateRegistry
val saveableRegistry = SaveableStateRegistry(childContainer) { canBeSaved(it) }
```

This is the same pattern Compose UI now uses internally in [`DisposableSaveableStateRegistry`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/ui/ui/src/androidMain/kotlin/androidx/compose/ui/platform/DisposableSaveableStateRegistry.android.kt;l=65;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), replacing its previous `SavedStateProvider` and `Bundle` conversion boilerplate.

## Building Libraries on Top of SavedStateContainer

Most app code will continue using `SavedStateHandle`, `rememberSaveable`, or `SavedStateRegistry` directly. Where `SavedStateContainer` shines is when you are building a library with its own saved state component that needs to integrate with AndroidX's saved state ecosystem.

Instead of maintaining separate integrations for `SavedStateRegistry`, `SavedStateHandle`, and `SaveableStateRegistry`, your library can build against `SavedStateContainer` once and interoperate with all three:

```kotlin
class StateKeeper(private val container: SavedStateContainer) {
    fun <T> register(key: String, value: SavedStateValue<T>) {
        container[key] = value
    }
    // ...
}

// Backed by an Activity, Fragment, or Compose SavedStateRegistryOwner
val fromRegistry = StateKeeper(savedStateRegistry.getOrCreateContainer("my_lib"))

// Backed by a ViewModel's SavedStateHandle
val fromHandle = StateKeeper(savedStateHandle.getOrCreateContainer("my_lib"))

// Standalone in unit tests
val fromTest = StateKeeper(SavedStateContainer())
```

When a scope is no longer needed, you can detach its child container with `remove`:

```kotlin
savedStateRegistry.asContainer().remove<SavedStateContainer>("my_lib")
```

## Feedback Welcome

SavedState 1.6.0 is currently in release candidate. If you run into issues or have use cases that are not covered, the [issue tracker](https://issuetracker.google.com/issues/new?component=687593) is the best place to share feedback.

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️
