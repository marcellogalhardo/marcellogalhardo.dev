---
title: "Extending ViewModels with addCloseable"
date: 2026-12-20T00:00:00+00:00
draft: true
tags: ["android", "kotlin", "kmp", "lifecycle"]
---

If you want to attach lifecycle-bound behavior or resources to a `ViewModel`, you don't need a `BaseViewModel`. `ViewModel` already exposes [`addCloseable`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=165;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) and [`getCloseable`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=185;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) for exactly this.

## Why It Matters

The usual instinct when sharing cleanup logic across ViewModels is to create a `BaseViewModel` and override `onCleared()`. That breaks down quickly:

- Kotlin only supports single inheritance, so base classes don't compose.
- Every subclass pays for resources it may not even use.
- Libraries can't require apps to inherit from their own `BaseViewModel`.

With `addCloseable` and `getCloseable`, you can attach any `AutoCloseable` resource to a `ViewModel` from an extension function or property, with automatic cleanup when the `ViewModel` is cleared.

## How `viewModelScope` Does It

This is the exact pattern [`viewModelScope`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=205;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) uses under the hood:

```kotlin
public val ViewModel.viewModelScope: CoroutineScope
    get() =
        synchronized(VIEW_MODEL_SCOPE_LOCK) {
            getCloseable(VIEW_MODEL_SCOPE_KEY)
                ?: createViewModelScope().also { scope ->
                    addCloseable(VIEW_MODEL_SCOPE_KEY, scope)
                }
        }
```

The scope is created lazily on first access, stored inside the `ViewModel` under a unique key, and canceled automatically when the `ViewModel` is cleared.

## Extending `ViewModel` Yourself

You can use the same pattern for your own extensions, such as an RxJava `CompositeDisposable`, a custom `CoroutineScope`, or a library-owned state holder:

```kotlin
private const val DISPOSABLES_KEY = "com.example.DISPOSABLES_KEY"

private class CloseableCompositeDisposable(
    val disposables: CompositeDisposable = CompositeDisposable(),
) : AutoCloseable {
    override fun close() = disposables.clear()
}

val ViewModel.disposables: CompositeDisposable
    get() =
        (getCloseable(DISPOSABLES_KEY)
            ?: CloseableCompositeDisposable().also { addCloseable(DISPOSABLES_KEY, it) })
            .disposables
```

## Constructor vs Keyless `addCloseable`

Not every resource needs a key:

- If an `AutoCloseable` is passed into the `ViewModel` at construction time, forward it directly to the [`ViewModel(vararg closeables: AutoCloseable)`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=108;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) constructor:

```kotlin
class MyViewModel(private val client: HttpClient) : ViewModel(client)
```

- If a resource is attached dynamically after construction (for example, from a helper or extension function) and you don't need to look it up later, use the keyless [`addCloseable(AutoCloseable)`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=177;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) overload:

```kotlin
fun ViewModel.registerListener(bus: EventBus, listener: EventListener) {
    bus.register(listener)
    addCloseable(AutoCloseable { bus.unregister(listener) })
}
```

## Details Worth Knowing

- **Timing:** Registered closeables are closed right **before** `onCleared()` runs.
- **Duplicate keys:** Calling `addCloseable(key, closeable)` with a key that is already registered replaces and immediately closes the previous resource.
- **Already cleared:** Calling `addCloseable` after `onCleared()` has already run closes the resource immediately instead of leaking it.
- **Thread safety:** If your extension property can be accessed from multiple threads, guard the check-then-add with a lock (just like `viewModelScope` does).
- **Key naming:** Use a package-qualified key to avoid collisions across libraries.

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️
