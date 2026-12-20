---
title: "Running a Composable by Name with Reflection"
date: 2026-12-20T00:00:00+00:00
draft: true
tags: ["android", "kotlin", "compose"]
---

Sometimes you need to invoke a `@Composable` function dynamically by name, such as in a demo catalog, a screenshot test harness, or preview tooling. Compose Runtime ships [`ComposableMethod`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=92;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) to handle this cleanly on JVM and Android.

## Why Normal Reflection Fails

If you try to look up a `@Composable` with `Class.getDeclaredMethod("Greeting", String::class.java)`, you get a `NoSuchMethodException`. The Compose compiler plugin rewrites every `@Composable` signature in bytecode with extra Compose-specific parameters, so the method signature no longer matches what you wrote in Kotlin.

Compose Runtime provides reflection helpers that handle this for you:

- [`Class<*>.getDeclaredComposableMethod()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=175;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)
- [`Method.asComposableMethod()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=162;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)
- [`ComposableMethod`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=92;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)

## Basic Usage

Given a top-level composable in `Greeting.kt`:

```kotlin
package com.example

import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun Greeting(name: String = "World") {
    Text("Hello, $name!")
}
```

You can look it up by class and method name and invoke it with `currentComposer`:

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.currentComposer
import androidx.compose.runtime.remember
import androidx.compose.runtime.reflect.getDeclaredComposableMethod

@Composable
fun DynamicGreeting(name: String? = null) {
    val method = remember {
        Class.forName("com.example.GreetingKt")
            .getDeclaredComposableMethod("Greeting", String::class.java)
    }

    // Pass null as instance for top-level (static) functions.
    // Passing null (or omitting args) automatically triggers Kotlin default parameter values.
    method.invoke(currentComposer, instance = null, name)
}
```

`ComposableMethod.invoke` wires up the Compose-specific parameters automatically and preserves Kotlin default arguments when values are omitted or `null`.

## Inspecting Real Parameters

`ComposableMethod` also hides the extra Compose parameters when you inspect a method:

- `method.parameterCount`
- `method.parameters`
- `method.parameterTypes`

All three return only the parameters declared in Kotlin.

## Details Worth Knowing

- **JVM and Android only:** `ComposableMethod` lives in `jvmAndAndroidMain` because it wraps `java.lang.reflect.Method`.
- **Top-level vs member functions:** Top-level Kotlin functions compile to static methods on `<FileName>Kt` (unless `@file:JvmName` is set) and take `instance = null`. For member functions, pass the class instance.
- **Visibility:** For `private` or `internal` composables, call `method.asMethod().isAccessible = true` before invoking.
- **R8 / ProGuard:** Reflection by name breaks under code shrinking unless you keep the target classes and methods, so this is best reserved for tooling, tests, or debug catalogs.
- **Replaces `ComposableInvoker`:** If you have seen [`ComposableInvoker`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/ui/ui-tooling/src/jvmAndAndroidMain/kotlin/androidx/compose/ui/tooling/ComposableInvoker.jvmAndAndroid.kt;l=27;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) in `ui-tooling`, it is deprecated in favor of `ComposableMethod`.

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️
