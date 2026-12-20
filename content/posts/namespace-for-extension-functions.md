---
title: "Namespace for Extension Functions"
date: 2023-03-25T09:02:50+01:00
draft: false
toc: false
images:
- /logo.png
categories:
- software development
tags:
- kotlin
aliases:
  - /posts/2023/namespace-for-extension-functions/
---

A few weeks ago, I needed to create an extension function, a routine task in Kotlin. There were a few constraints:
* The receiver was a common type, polluted with too many methods.
* The extension function was only relevant to my feature package.
* Creating a ~~Gradle~~ module was out of scope.
* Introducing a new type to hold the function felt like too much.
* [Kotlin doesn't support package-private](https://youtrack.jetbrains.com/issue/KT-29227/Provide-package-private-visibility-modifier-or-another-scope-reducing-mechanism), yet.

So how can I have the advantages of using extension functions but avoid these issues?

One way is to use objects as a namespace for extension functions.

Here is an example:

```kotlin
// feature/MyFeatureActivityManagers.kt

// Namespace object.
internal object MyFeatureActivityManagers {

  // Feature-scoped extensions.
  fun ActivityManager.doSomethingThatOnlyYouCare() = TODO("")
  fun ActivityManager.doSomethingThatOnlyYouCareToo() = TODO("")
}
```


And here is the usage:

```kotlin
// feature/MyFeature.kt

import MyFeatureActivityManagers.doSomethingThatOnlyYouCare

fun myFeature(activityManager: ActivityManager) {
    activityManager.doSomethingThatOnlyYouCare()
}
```


It didn't change much but the approach has a few advantages:
* It ensures that code in the same package can only access the extension function with a direct import;
* It helps humans, and tools, to identify what file the extension is coming from;
* But most importantly, it has the right level of discoverability.

What I mean by discoverability is that IntelliJ IDEA seems to have a hierarchy for suggesting auto-complete in the following order:
- Member functions
- Global extensions
- Object extensions

IDEA will only suggest your extension to other developers if they are actively looking for it.

## What's up with the naming?

I want to indicate why these particular functions are related, given the infinite number of possible extensions I could write.

A pattern I find useful is: `{Context}{Receiver}s`, where:

- `Context` groups the functions based on their relevance.
- `Receiver` refers to the type of the receiver for these functions.
- `s` represents the collection of extensions.

## Wrapping up

If you find yourself creating extensions that should be limited in access, consider creating a namespace object for them. That will help your project with organization and readability.

# Credits

Special thanks to [Maria Chietera](https://twitter.com/mchietera), and [Jacob Rein](https://twitter.com/deathssouls) for their proofread review! 🔍

---

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️
