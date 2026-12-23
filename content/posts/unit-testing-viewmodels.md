---
title: "Unit Testing ViewModels"
date: 2025-02-22T22:22:22+22:22
draft: false
description: "Using ViewModelScenario from lifecycle-viewmodel-testing to test onCleared() and SavedStateHandle restoration."
toc: false
images:
- /logo.png
categories:
- software development
tags:
  - android
  - kotlin
  - lifecycle
  - testing
---

Lifecycle [2.9.0-alpha01](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.9.0-alpha01) introduced [ViewModelScenario](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel-testing/src/commonMain/kotlin/androidx/lifecycle/viewmodel/testing/ViewModelScenario.kt;l=128-131 "https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel-testing/src/commonMain/kotlin/androidx/lifecycle/viewmodel/testing/ViewModelScenario.kt;l=128-131"), a helper that simplifies unit testing for [ViewModels](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=99 "https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=99").

## Why It Matters

You can test a [`ViewModel`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=99) by creating an instance using its constructor in your test code. However, this approach has limitations: there is no straightforward way to:

- Trigger [`ViewModelStore.clear()`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModelStore.kt;l=56)/[`ViewModel.onCleared()`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=167).
- Simulate a [save and restore instance state](https://developer.android.com/topic/libraries/architecture/saving-states#onsaveinstancestate).

With [`ViewModelScenario`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel-testing/src/commonMain/kotlin/androidx/lifecycle/viewmodel/testing/ViewModelScenario.kt;l=128-131), these are now easy to test, helping you catch errors related to [`ViewModel`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=99) clean-up and saved state.

## How to Use

First, add the dependency to your Gradle file:

```groovy
implementation("androidx.lifecycle:lifecycle-viewmodel-testing:2.9.0-alpha10")
```

Next, define your [`ViewModel`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=99):

```kotlin
class MyViewModel(
  scope: CoroutineScope,
  val handle: SavedStateHandle,
) : ViewModel(scope) {
  // collapsed for simplicity
}

@Parcelize
data class MyData(
  val name: String,
  val surname: String,
) : Parcelable
```

Now, write a unit test for your [`ViewModel`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=99) using a [`ViewModelScenario`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel-testing/src/commonMain/kotlin/androidx/lifecycle/viewmodel/testing/ViewModelScenario.kt;l=128-131):

```kotlin
class MyViewModelTest {

  @Test
  fun testStateRestoration() = runTest { // this: TestScope
    viewModelScenario { // this: CreationExtras
        MyViewModel(
          // Fresh scope; recreate() and close() cancel it.
          scope = CoroutineScope(testScheduler),
          handle = createSavedStateHandle(),
        )
    }.use { it: ViewModelScenario<MyViewModel> ->
      // Set a ViewModel state.  
      it.viewModel.handle["key"] = MyData("John", "Doe")

      // Simulate process death and state restoration (including Parcelize).
      it.recreate()

      // Assert state survived restoration.
      assertThat(it.viewModel.handle.get<MyData>("key")).isEqualTo(MyData("John", "Doe"))
    }
  }
}
```

## Test in Detail

- [`ViewModelScenario.recreate()`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel-testing/src/commonMain/kotlin/androidx/lifecycle/viewmodel/testing/ViewModelScenario.kt;l=92) simulates Android’s state saving and restoring, including parceling (see [Save UI states](https://developer.android.com/topic/libraries/architecture/saving-states#onsaveinstancestate)).
  - It ensures that data in [`SavedStateHandle`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel-savedstate/src/androidMain/kotlin/androidx/lifecycle/SavedStateHandle.android.kt;l=30) is correctly saved and restored.
- [`AutoCloseable.use {}`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-auto-closeable.html) ensures [`ViewModelStore.clear()`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModelStore.kt;l=56)/[`ViewModel.onCleared()`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel/src/commonMain/kotlin/androidx/lifecycle/ViewModel.kt;l=167) runs after the `use` block finishes.
  - You can manually call [`ViewModelScenario.close()`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel-testing/src/commonMain/kotlin/androidx/lifecycle/viewmodel/testing/ViewModelScenario.kt;l=78-80) to trigger clearing.
- Also, [`ViewModelScenario`](https://cs.android.com/androidx/platform/frameworks/support/+/a775989d0657e5fcbd86bf7949d95a190deb2334:lifecycle/lifecycle-viewmodel-testing/src/commonMain/kotlin/androidx/lifecycle/viewmodel/testing/ViewModelScenario.kt;l=128-131) is KMP compatible.

*A later version of this article was also published on the [Android Developers blog](https://medium.com/androiddevelopers/unit-testing-lifecycle-and-state-in-viewmodels-9d406c08cbd7).*
