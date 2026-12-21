---
title: "Testing with ApkSim"
date: 2026-12-21T01:14:00Z
draft: false
description: "Running Android UI-to-data integration tests headlessly with ApkSim, without an emulator."
tags: ["android", "kotlin", "testing", "compose"]
---

Someone shared [a Twitter post](https://x.com/evowizz/status/2131792944692625779) about ApkSim (available behind `ANDROID_CLI_APKSIM=1` in the [android CLI](https://developer.android.com/tools/agents/android-cli)), so I tried it on a side project. It runs debug and `androidTest` APKs in a single process on desktop ART, headless by default, with no emulator.

On Android, testing usually forces a choice between fast JVM tests (including [Robolectric](https://robolectric.org/), which simulates Android on the JVM) and slow `androidTest` suites on an emulator or real device. Because emulators are heavy to boot and manage, instrumented UI tests often get skipped locally or limited to a few end-to-end checks.

## Testing the Full Slice (UI to Fake Data)

The tests that help me most are not small widget tests that check a single button. They are integration tests: launching the real app UI with real state logic and user flows, connected to an in-memory fake data layer at the boundary (fake storage, fake clock, no-op side effects, no mocks).

Here is a simplified test from my side project using [`createComposeRule`](https://developer.android.com/develop/ui/compose/testing):

```kotlin
class SettingsFlowTest {

    @get:Rule
    val composeRule = createComposeRule()

    @Test
    fun audioCuesSettingPersistsAcrossSession() {
        // Fake storage replaces real database so test stays fast and isolated
        val storage = InMemoryAppStorage()

        with(composeRule) {
            // Launch the full app UI, not a single isolated screen
            setContent { App(storage) }

            // Open Settings tab and disable audio cues
            onNodeWithText("Settings").performClick()
            onNodeWithText("Audio cues").performClick()

            // Switch to Home tab, start session, verify it starts muted
            onNodeWithText("Home").performClick()
            onNodeWithText("Start").performClick()
            onNodeWithContentDescription("Unmute").assertIsDisplayed()

            // Unmute inside session and verify state updates
            onNodeWithContentDescription("Unmute").performClick()
            onNodeWithContentDescription("Mute").assertIsDisplayed()
        }
    }
}
```

This runs the real Compose tree, tab navigation, state updates, and user actions from top to bottom, while replacing the real storage implementation with an in-memory fake (no mocks) so tests stay fast and predictable.

## Running Headlessly with ApkSim

Build the debug APK and the test APK as usual:

```bash
./gradlew :app:assembleDebug :app:assembleDebugAndroidTest
```

Install both APKs into a named instance. Use two separate `install` calls (passing both in one call fails as multiple base APKs):

```bash
ANDROID_CLI_APKSIM=1 android apksim -- install --instance app-test \
  app/build/outputs/apk/debug/app-debug.apk

ANDROID_CLI_APKSIM=1 android apksim -- install --instance app-test \
  app/build/outputs/apk/androidTest/debug/app-debug-androidTest.apk
```

Then run [`AndroidJUnitRunner`](https://developer.android.com/reference/androidx/test/runner/AndroidJUnitRunner) with `am instrument`:

```bash
ANDROID_CLI_APKSIM=1 android apksim -- am --instance app-test \
  instrument -w com.example.app.test/androidx.test.runner.AndroidJUnitRunner
```

Tests run headless by default and print standard JUnit runner output (add `-r` for raw `INSTRUMENTATION_STATUS` lines). When a test fails and you want to see what happened on screen, add `--window`:

```bash
ANDROID_CLI_APKSIM=1 android apksim -- am --instance app-test \
  instrument -w --window com.example.app.test/androidx.test.runner.AndroidJUnitRunner
```

You can also launch the debug APK directly to check layouts across device profiles (`phone`, `phone-small`, `foldable`, `tablet`):

```bash
ANDROID_CLI_APKSIM=1 android apksim -- app/build/outputs/apk/debug/app-debug.apk --profile phone-small
```

On my laptop (macOS Apple Silicon, with both APKs already built and no emulator or background daemon running beforehand):

- Install both APKs: ~1.5s (`0.88s` debug + `0.57s` test)
- Single test (process start to exit): `1.8s`
- Full suite (31 tests): `16.9s`

## First Impressions

Where I see the biggest win for most teams is faster UI tests on CI and locally. Running Android emulators on CI needs virtualization, slow boot times, and often flakes. A single-process headless runner with normal exit codes and `--timeout` could make UI checks on every PR much faster and cheaper. Locally, with no emulator to boot, running `androidTest` felt close enough to unit tests that I actually ran full-slice UI-to-fake-data tests while coding.

Because ApkSim runs real Compose measurement and rendering, it also helped me catch layout bugs that are easy to miss in previews, like text wrapping or clipping on narrow screens with large `fontScale`.

It also makes sense why a tool like this is showing up now. A lightweight, headless runner with isolated `--instance` sandboxes fits coding agents that need fast UI feedback in parallel without booting emulators. Even if you never use coding agents, it is just as useful for *artisanal* Android development, and I would have loved having something like this years before the AI boom.

There are also a couple of things I have not tried yet that should work in theory. In my tests I faked the data layer in memory, but because ApkSim runs on the host network stack, pointing an HTTP client at a local [OkHttp `MockWebServer`](https://square.github.io/okhttp/features/testing/) or [Ktor `MockEngine`](https://ktor.io/docs/client-testing.html) should work too. The same goes for screenshot testing with `android apksim -- screenshot` or Compose's `captureToImage()` (shout-out to [Paparazzi](https://github.com/cashapp/paparazzi), which already made emulator-free JVM screenshot testing practical years ago).

## Where I'd Still Use JVM Tests and Emulators

ApkSim is still experimental (`ANDROID_CLI_APKSIM=1`), currently limited to macOS Apple Silicon and Linux x86_64, with no Google Play Services or hardware sensors.

It sits between JVM unit tests (still best for pure logic) and the Android Emulator or a real device (still needed for Play Services, sensors, and release builds). I would not expect ApkSim to support all of that either: the emulator already exists for full-OS testing, and keeping ApkSim small and focused on fast APK checks seems to be the whole point.

It is still early, and I am curious to see where this goes. Running real UI integration tests locally and on CI without an emulator would make Android testing much nicer.

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️
