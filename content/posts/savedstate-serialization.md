---
title: "SavedState Serialization"
date: 2026-12-23T10:12:00Z
draft: false
description: "Using kotlinx.serialization with AndroidX SavedState, SavedStateHandle, and Compose rememberSerializable."
tags: ["android", "kotlin", "kmp", "savedstate", "compose"]
---

[AndroidX SavedState 1.3.0](https://developer.android.com/jetpack/androidx/releases/savedstate#1.3.0) added built-in [`kotlinx.serialization`](https://github.com/Kotlin/kotlinx.serialization) support to [`SavedState`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/SavedState.kt;l=44;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6). Instead of implementing [`Parcelable`](https://developer.android.com/reference/android/os/Parcelable) or writing a custom [`Saver`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime-saveable/src/commonMain/kotlin/androidx/compose/runtime/saveable/Saver.kt;l=31;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), you can encode and restore [`@Serializable`](https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-core/kotlinx.serialization/-serializable/) models directly across Android and Kotlin Multiplatform targets.

## Encoding and Decoding `SavedState`

Given any `@Serializable` class:

```kotlin
@Serializable
data class SearchFilter(
    val query: String = "",
    val onlyFavorites: Boolean = false,
)
```

Use [`encodeToSavedState`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/SavedStateEncoder.kt;l=58;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) and [`decodeFromSavedState`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/SavedStateDecoder.kt;l=55;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) to convert between your model and `SavedState` ([`typealias SavedState = Bundle`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/androidMain/kotlin/androidx/savedstate/SavedState.android.kt;l=26;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) on Android, [map-backed](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/nonAndroidMain/kotlin/androidx/savedstate/SavedState.nonAndroid.kt;l=26;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) on non-Android KMP targets):

```kotlin
val state: SavedState = encodeToSavedState(SearchFilter(query = "kotlin", onlyFavorites = true))
val restored: SearchFilter = decodeFromSavedState(state)
```

If you need custom serializers or polymorphic types, pass a [`SavedStateConfiguration`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/SavedStateConfiguration.kt;l=47;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) with your [`SerializersModule`](https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-core/kotlinx.serialization.modules/-serializers-module/):

```kotlin
val config = SavedStateConfiguration {
    serializersModule = SerializersModule {
        polymorphic(Filter::class) {
            subclass(SearchFilter::class)
        }
    }
}

val state = encodeToSavedState(filter, config)
val restored = decodeFromSavedState<Filter>(state, config)
```

`SavedStateConfiguration` also supports [`encodeDefaults`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/SavedStateConfiguration.kt;l=85;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) (default `false`) and [`classDiscriminatorMode`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/SavedStateConfiguration.kt;l=96;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) (default [`ClassDiscriminatorMode.POLYMORPHIC`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/ClassDiscriminatorMode.kt;l=38;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)).

## Property Delegates: `saved`

You rarely need to call encode/decode manually. Both [`SavedStateRegistryOwner.saved`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/SavedStateRegistryOwnerDelegate.kt;l=49;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) and [`SavedStateHandle.saved`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel-savedstate/src/commonMain/kotlin/androidx/lifecycle/serialization/SavedStateHandleDelegate.kt;l=51;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) provide property delegates that wire up saving and restoring automatically:

```kotlin
class SearchViewModel(savedStateHandle: SavedStateHandle) : ViewModel() {
    // Automatically encoded on process death and decoded on recreation
    var filter by savedStateHandle.saved { SearchFilter() }
}
```

The same delegate works directly on an `Activity`, `Fragment`, or any `SavedStateRegistryOwner`:

```kotlin
class SearchActivity : ComponentActivity() {
    var filter by saved { SearchFilter() }
}
```

## Compose: `rememberSerializable`

In Jetpack Compose (`androidx.compose.runtime.saveable`), [`rememberSerializable`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime-saveable/src/commonMain/kotlin/androidx/compose/runtime/saveable/RememberSerializable.kt;l=53;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) uses the same `SavedState` serialization so `@Serializable` state survives recomposition, configuration changes, and process death without a custom `Saver`:

```kotlin
@Composable
fun SearchScreen() {
    // Persists MutableState<SearchFilter> across config changes and process death
    var filter by rememberSerializable { mutableStateOf(SearchFilter()) }

    SearchBar(
        query = filter.query,
        onQueryChange = { filter = filter.copy(query = it) },
    )
}
```

There is both a plain value overload and a dedicated [`MutableState<T>` overload](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime-saveable/src/commonMain/kotlin/androidx/compose/runtime/saveable/RememberSerializable.kt;l=170;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) for `mutableStateOf(...)`. Both accept an optional [`SavedStateConfiguration`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/SavedStateConfiguration.kt;l=47;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) when you need a custom `SerializersModule`.

## Built-in Serializers

SavedState also ships ready-to-use serializers for common reactive, Compose, and Android types:

- `savedstate`: [`SavedStateSerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/serializers/SavedStateSerializer.kt;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) and [`MutableStateFlowSerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/serializers/MutableStateFlowSerializer.kt;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6).
- `savedstate-compose`: [`MutableStateSerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate-compose/src/commonMain/kotlin/androidx/savedstate/compose/serialization/serializers/MutableStateSerializer.kt;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), [`SnapshotStateListSerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate-compose/src/commonMain/kotlin/androidx/savedstate/compose/serialization/serializers/SnapshotStateListSerializer.kt;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), [`SnapshotStateMapSerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate-compose/src/commonMain/kotlin/androidx/savedstate/compose/serialization/serializers/SnapshotStateMapSerializer.kt;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), and [`SnapshotStateSetSerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate-compose/src/commonMain/kotlin/androidx/savedstate/compose/serialization/serializers/SnapshotStateSetSerializer.kt;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6).
- `savedstate` (Android-only): [`ParcelableSerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/androidMain/kotlin/androidx/savedstate/serialization/serializers/BuiltInSerializer.android.kt;l=177;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), [`JavaSerializableSerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/androidMain/kotlin/androidx/savedstate/serialization/serializers/BuiltInSerializer.android.kt;l=143;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), [`SparseArraySerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/androidMain/kotlin/androidx/savedstate/serialization/serializers/BuiltInSerializer.android.kt;l=386;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), [`SizeSerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/androidMain/kotlin/androidx/savedstate/serialization/serializers/BuiltInSerializer.android.kt;l=51;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6), and [`SizeFSerializer`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/androidMain/kotlin/androidx/savedstate/serialization/serializers/BuiltInSerializer.android.kt;l=81;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6).

## Notes

- Because `kotlinx.serialization` replaces Android-only `Parcelable`, the same `@Serializable` models work across Android, iOS, Desktop, and Web.
- [SavedState 1.4.0+](https://developer.android.com/jetpack/androidx/releases/savedstate#1.4.0) ([`encodeToSavedState`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/SavedStateEncoder.kt;l=81;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6) / [`decodeFromSavedState`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/serialization/SavedStateDecoder.kt;l=77;drc=6ba18a74893624a665e2691280a5ed9547a5e8b6)) and the latest `rememberSerializable` overloads support nullable types (`T?`) directly.
- Everything runs on compiler-generated [`KSerializer`](https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-core/kotlinx.serialization/-k-serializer/)s without reflection, so it works with R8 without extra keep rules.
- On Android, `SavedState` is still backed by `Bundle` over Binder IPC ([`TransactionTooLargeException`](https://developer.android.com/reference/android/os/TransactionTooLargeException)), so keep saved state small (IDs, filters, scroll positions), not full datasets.
