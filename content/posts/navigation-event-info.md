---
title: "NavigationEvent Info"
date: 2025-11-01T22:22:22+22:22
draft: false
description: "Using NavigationEventInfo in AndroidX NavigationEvent to inspect and debug back and forward navigation state."
toc: false
images:
- /logo.png
categories:
- software development
tags:
  - android
  - kotlin
  - kmp
---

[NavigationEvent](https://developer.android.com/jetpack/androidx/releases/navigationevent) is a Kotlin Multiplatform library for handling system gestures - back and forward - on all platforms. It works on Android, iOS and Desktop with Web support coming next.

Android relies on `OnBackPressedDispatcher` from `androidx.activity`. It handles back presses, and that was enough. But once you target more than Android, you also need forward navigation - like on the web.

That's why `NavigationEvent` exists: one event system that works everywhere.

It's in [beta01](https://developer.android.com/jetpack/androidx/releases/navigationevent#1.0.0-beta01) on Android, and [OnBackPressedDispatcher](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity/src/main/java/androidx/activity/OnBackPressedDispatcher.kt;l=70;drc=b36ffe4ae230e4bb1845223bcbb74e4849952144) already delegates to [NavigationEventDispatcher](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity/src/main/java/androidx/activity/OnBackPressedDispatcher.kt;l=84;drc=b36ffe4ae230e4bb1845223bcbb74e4849952144) under the hood.

## Debugging Back State

Back handling gets messy fast. Multiple handlers register, each hoping to own the gesture. Where do you end up once back completes?

That's what the [NavigationEventInfo](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:navigationevent/navigationevent/src/commonMain/kotlin/androidx/navigationevent/NavigationEventInfo.kt;l=38;drc=dc470c5b7ac70789fd921279f9f7f804046f3826) API answers.

Every `NavigationEventDispatcher` keeps a [history](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:navigationevent/navigationevent/src/commonMain/kotlin/androidx/navigationevent/NavigationEventDispatcher.kt;l=223;drc=6341049232684807b94d9d9030e9eef6ced75a38) which exposes:

- [mergedHistory](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:navigationevent/navigationevent/src/commonMain/kotlin/androidx/navigationevent/NavigationEventHistory.kt;l=41;drc=779427e77c889737dd69e4e10f6bd30c48ef10cb): a single flattened list combining all nested navigation info.
- [currentIndex](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:navigationevent/navigationevent/src/commonMain/kotlin/androidx/navigationevent/NavigationEventHistory.kt;l=43;drc=779427e77c889737dd69e4e10f6bd30c48ef10cb): the position of the active entry within that merged history.

Inspect these to see who's active and what happens next.

In [Navigation3](https://developer.android.com/jetpack/androidx/releases/navigation3), [SceneInfo](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:navigation3/navigation3-ui/src/commonMain/kotlin/androidx/navigation3/scene/SceneInfo.kt;l=32;drc=2dc165ff203eb8e5c9dce39f8ea69bf0d9ec19be) describes your current scene state. Similar support will come to [Navigation2](https://developer.android.com/jetpack/androidx/releases/navigation) once it updates to a newer `compileSdk`.

You'll also find [OnBackPressedCallbackInfo](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity/src/main/java/androidx/activity/OnBackPressedDispatcher.kt;l=334;drc=b36ffe4ae230e4bb1845223bcbb74e4849952144), [BackHandlerInfo](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity-compose/src/main/java/androidx/activity/compose/BackHandler.kt;l=172;drc=13392d2a60ff98309b2e0e73780234f80ef4e0f5), [PredictiveBackHandlerInfo](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity-compose/src/main/java/androidx/activity/compose/PredictiveBackHandler.kt;l=275;drc=13392d2a60ff98309b2e0e73780234f80ef4e0f5), [ThreePaneScaffoldSceneInfo](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/material3/adaptive/adaptive-navigation3/src/commonMain/kotlin/androidx/compose/material3/adaptive/navigation3/ThreePaneScaffoldScene.kt;l=322;drc=53b2d4525c319cbc5ebd9cb65f6a85d4fbe5bbfb), and others. More are coming as libraries migrate.

## Custom Info

You can define your own `Info` to make debugging clearer in your app or library. In Compose:

```kotlin
class YourCustomInfo : NavigationEventInfo()

@Composable
fun Sample() {
  NavigationBackHandler(
    state = rememberNavigationEventState(currentInfo = YourCustomInfo()),
    // ...
  )
}
```

## The Bigger Picture

NavigationEvent isn't just a new dispatcher. It's a step toward making back and forward navigation consistent across Android, iOS, Web and Desktop.

The Info API gives you a window into that system: what's happening, who's in control, and where your app is heading next.
