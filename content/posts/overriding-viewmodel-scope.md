---
title: "Overriding viewModelScope"
date: 2026-12-22T16:55:00Z
draft: false
description: "How to inject a custom CoroutineScope into a ViewModel using the ViewModel(viewModelScope) constructor."
tags: ["android", "kotlin", "kmp", "lifecycle", "testing"]
---

Testing a [`ViewModel`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=81;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) that launches coroutines on [`viewModelScope`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=205;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) traditionally meant following the [coroutines testing guide](https://developer.android.com/kotlin/coroutines/test) to replace `Dispatchers.Main` with [`Dispatchers.setMain(...)`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/set-main.html) (such as a `MainDispatcherRule`) or injecting a separate `CoroutineDispatcher` just for tests. Since [Lifecycle 2.8.0](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.8.0), `ViewModel` ships a constructor that lets you override `viewModelScope` directly.

## The Constructor

`ViewModel` exposes two constructor overloads that accept a [`CoroutineScope`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-scope/):

- [`ViewModel(viewModelScope: CoroutineScope)`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=98;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)
- [`ViewModel(viewModelScope: CoroutineScope, vararg closeables: AutoCloseable)`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=120;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)

Under the hood, the passed `CoroutineScope` is wrapped in a [`CloseableCoroutineScope`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/viewmodel/internal/CloseableCoroutineScope.kt;l=79;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) ([`AutoCloseable`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-auto-closeable/)) and stored under [`VIEW_MODEL_SCOPE_KEY`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/viewmodel/internal/CloseableCoroutineScope.kt;l=36;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6). When your code later reads `viewModelScope`, it gets the scope you passed in instead of lazily calling [`createViewModelScope()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/viewmodel/internal/CloseableCoroutineScope.kt;l=51;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6).

## Basic Usage

Forward an optional `CoroutineScope` parameter to `ViewModel`:

```kotlin
class UserViewModel(
    private val repository: UserRepository,
    // Default uses Main.immediate in production; tests can pass a TestScope
    scope: CoroutineScope = CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate),
) : ViewModel(scope) {

    val user = MutableStateFlow<User?>(null)

    fun load(id: String) {
        // Uses the overridden scope from the ViewModel constructor
        viewModelScope.launch {
            user.value = repository.fetchUser(id)
        }
    }
}
```

Or if you only want to override the scope in tests without touching production defaults, add a secondary constructor or provide the scope from your DI factory.

## Testing Without `Dispatchers.setMain`

In unit tests, pass [`backgroundScope`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/-test-scope/background-scope.html) from [`runTest`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/run-test.html) into [`viewModelScenario`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel-testing/src/commonMain/kotlin/androidx/lifecycle/viewmodel/testing/ViewModelScenario.kt;l=124;drc=e6d33dd5d0a60001a5784d84123b05308d35f410):

```kotlin
@Test
fun `load fetches user on viewModelScope`() = runTest {
    val repository = FakeUserRepository(User(id = "1", name = "Ada"))
    // Inject TestScope directly; no Dispatchers.setMain needed
    viewModelScenario {
        UserViewModel(repository, scope = backgroundScope)
    }.use { scenario ->
        scenario.viewModel.load("1")
        advanceUntilIdle()

        assertEquals("Ada", scenario.viewModel.user.value?.name)
    }
}
```

Because `Dispatchers.Main` is never touched globally, tests stay isolated and safe to run in parallel, and `.use` ensures the `ViewModel` and its overridden scope are cleared when the test ends.

## Details Worth Knowing

- **Automatic cancellation:** The injected `CoroutineScope` is canceled automatically when the `ViewModel` is cleared, right **before** [`onCleared()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=135;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) runs (see [Unit Testing ViewModels](https://marcellogalhardo.dev/posts/unit-testing-viewmodels/)).
- **Combining with `AutoCloseable`:** If your `ViewModel` also owns other closeable resources, use the [`ViewModel(viewModelScope, vararg closeables)`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=120;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) overload so everything is closed together on clear (see [Extending ViewModels](/posts/extending-viewmodels/)).
- **Still works with `viewModelScope`:** Extension functions and libraries that read `this.viewModelScope` automatically pick up your overridden scope.
