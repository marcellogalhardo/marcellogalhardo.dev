---
title: "Running a Composable by Name with Reflection"
date: 2026-12-22T09:00:00Z
draft: true
description: "How to look up and invoke Jetpack Compose @Composable functions dynamically by name using ComposableMethod."
tags: ["android", "kotlin", "compose"]
---

Sometimes you need to invoke a `@Composable` function dynamically by name, such as in a demo catalog, a screenshot test harness, or preview tooling. Compose Runtime ships [`ComposableMethod`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=92;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) to handle this cleanly on JVM and Android.

## Why Normal Reflection Fails

If you try to look up a `@Composable` with [`Class.getDeclaredMethod`](https://developer.android.com/reference/java/lang/Class#getDeclaredMethod(java.lang.String,%20java.lang.Class%3C?%3E...))`("Greeting", String::class.java)`, you get a [`NoSuchMethodException`](https://developer.android.com/reference/java/lang/NoSuchMethodException). The Compose compiler plugin rewrites every `@Composable` signature in bytecode with extra Compose-specific parameters, so the method signature no longer matches what you wrote in Kotlin.

Compose Runtime provides reflection helpers that handle this for you:

- [`Class<*>.getDeclaredComposableMethod()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=175;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)
- [`Method.asComposableMethod()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=161;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)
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

You can look it up by class and method name and invoke it with [`currentComposer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/commonMain/kotlin/androidx/compose/runtime/Composables.kt;l=189;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6):

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.currentComposer
import androidx.compose.runtime.remember
import androidx.compose.runtime.reflect.getDeclaredComposableMethod

@Composable
fun DynamicGreeting(name: String? = null) {
    // Cache reflective lookup across recompositions
    val method = remember {
        // Top-level functions in Greeting.kt compile to static methods on GreetingKt
        Class.forName("com.example.GreetingKt")
            // Match Kotlin signature; Compose handles extra compiler params
            .getDeclaredComposableMethod("Greeting", String::class.java)
    }

    // Pass null instance for top-level (static) function
    // Null (or omitted args) triggers Kotlin default parameter values
    method.invoke(currentComposer, instance = null, name)
}
```

[`ComposableMethod.invoke`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=114;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) wires up the Compose-specific parameters automatically and preserves Kotlin default arguments when values are omitted or `null`.

## Inspecting Real Parameters

`ComposableMethod` also hides the extra Compose parameters when you inspect a method:

- [`method.parameterCount`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=98;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)
- [`method.parameters`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=102;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) (API 26+ on Android)
- [`method.parameterTypes`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=106;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)

All three return only the parameters declared in Kotlin.

## Details Worth Knowing

- **JVM and Android only:** `ComposableMethod` lives in `jvmAndAndroidMain` because it wraps [`java.lang.reflect.Method`](https://developer.android.com/reference/java/lang/reflect/Method).
- **Top-level vs member functions:** Top-level Kotlin functions compile to static methods on `<FileName>Kt` (unless [`@file:JvmName`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.jvm/-jvm-name/) is set) and take `instance = null`. For member functions, pass the class instance.
- **Visibility:** For `private` composables, call [`method.asMethod()`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/jvmAndAndroidMain/kotlin/androidx/compose/runtime/reflect/ComposableMethod.jvmAndAndroid.kt;l=95;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)`.isAccessible = true` ([`AccessibleObject.setAccessible`](https://developer.android.com/reference/java/lang/reflect/AccessibleObject#setAccessible(boolean))) before invoking. For `internal` composables, Kotlin mangles the JVM method name (e.g. `Greeting$module_name`), so find it via [`declaredMethods`](https://developer.android.com/reference/java/lang/Class#getDeclaredMethods()) by prefix and convert with `asComposableMethod()`.
- **R8 / ProGuard:** Reflection by name breaks under code shrinking unless you add [keep rules](https://developer.android.com/topic/performance/app-optimization/add-keep-rules) for the target classes and methods, so this is best reserved for tooling, tests, or debug catalogs.
- **Replaces `ComposableInvoker`:** If you have seen [`ComposableInvoker`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/ui/ui-tooling/src/jvmAndAndroidMain/kotlin/androidx/compose/ui/tooling/ComposableInvoker.jvmAndAndroid.kt;l=27;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) in `ui-tooling`, it is deprecated in favor of `ComposableMethod`.

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️
