---
title: "Deep Models"
date: 2021-10-07T09:02:50+01:00
draft: false
toc: false
images:
- /logo.png
categories:
- software development
tags:
- kotlin
- software-engineering
aliases:
  - /posts/2021/10/07/deep-models/
---

Modeling is a critical task in Software Development: good models reduce the risk of bugs, increase readability and improve maintainability. However, we can often see developers focusing on *"How can I code this?"*, and they are done with their task when they find a way to code it. This inherently reduces the domain modeling to the abuse of primitives and shallow design where any inconsistent state is allowed.

Consider a simple e-commerce order feature where you need to design the domain models:

The simplest way to do that might look like the code below.

```kotlin
fun findOrderById(id: String): Order

data class Order(
    val id: String,
    val accountId: String,
    val items: List<OrderItem>,
    // ...billing address, shipping address, status, and other properties.
)

data class OrderItem(
    val id: String,
    val name: String,
    val quantity: Int,
    val price: BigDecimal,
)
```

At first glance, these models will look good, but let's have a closer look.
1. [Primitive Obsession](https://refactoring.guru/smells/primitive-obsession): almost all types are String, and the compiler is incapable of verifying their integrity.
2. [Absence of Invariants](https://medium.com/code-design/invariants-in-code-design-557c7864a047): it is unrealistic to define a quantity as a number between `-2147483648` and `2147483647`. What is a quantity `-1`?
3. [Error Prone](https://www.youtube.com/watch?v=t3DBzaeid74): what happens if you create an `Order` with an empty `accountId`? What will happen if you call `findOrderById` with an `OrderItem.id` by mistake?

Good models get out of developers' way by making invalid state impossible. More than that, they leverage the compiler to not allow human mistakes (e.g., an `OrderItemId` should not be used as an `OrderId`).

Let's redesign the previous model.

```kotlin
fun findOrderById(id: OrderId): Order

data class Order(
    val id: OrderId,
    val accountId: OrderAccountId,
    val items: List<OrderItem>,
)

@JvmInline
value class OrderId(val value: String) {
    init {
        runCatching { UUID.fromString(value) }
            .onFailure { e -> error("OrderId should be a valid UUID but found: $value.") }
    }
}

@JvmInline
value class OrderAccountId(val value: String) {
    init {
        runCatching { UUID.fromString(value) }
            .onFailure { e -> error("AccountId should be a valid UUID but found: $value.") }
    }
}

data class OrderItem(
    val id: OrderItemId,
    val name: OrderItemName,
    val quantity: OrderItemQuantity,
    val price: OrderItemPrice,
)

@JvmInline
value class OrderItemId(val value: String) {
    init {
        runCatching { UUID.fromString(value) }
            .onFailure { e -> error("OrderItemId should be a valid UUID but found: $value.") }
    }
}

@JvmInline
value class OrderItemName(val value: String) {
    init {
        require(value.isNotBlank()) { "OrderItemName should not be blank." }
        require(value.length < 200) { "OrderItemName length should be smaller than 200 but found: ${value.length} with content: $value."}
    }
}

@JvmInline
value class OrderItemQuantity(val value: Int) {
    init {
        require(value >= 0) { "OrderItemQuantity should not be negative but found: $value." }
        require(value < 99) { "OrderItemQuantity should not be higher than 99 but found: $value." }
    }
}

@JvmInline
value class OrderItemPrice(val value: BigDecimal) {
    init {
        require(value > BigDecimal.ZERO) { "OrderItemPrice should not be negative but found: $value." }
    }
}
```

The new API makes it impossible to create an invalid instance of an `Order`. It ensures all invariants of an `Order` are respected during the application's lifetime and reduces corner cases by providing a type-safe API: the function `findOrderById` knows that if you are calling it with an `OrderId`, it will be a valid `UUID`.

## F.A.Q.

1. What about the number of classes?

Good models involve more classes and validations, but keep in mind those checks already exist in your code. Remember all the guards checking if the parameter of `findOrderById` is valid, or the `IllegalArgumentException` when a quantity was negative? Now they live in one explicit place in the domain.

2. What about the number of lines of code?

You write more types up front, but you eliminate entire classes of edge cases. Before, tests had to verify whether `findOrderById` received a valid UUID. Now the compiler guarantees it: if the code compiles, the parameter is already a valid `UUID`. You end up with safer code and fewer defensive tests.

3. Should I have a class for each property?

Probably not. Modeling requires a lot of analysis. You must identify the essential concepts of your domain that must be assertive and ensure those are deep. For that, [Domain-Driven Design](https://martinfowler.com/bliki/DomainDrivenDesign.html) might help you.

# Credits

Special credits for [Secure By Design](https://www.manning.com/books/secure-by-design) (Chapter 2: Shallow Modeling) and [A Philosophy of Software Design](https://www.amazon.de/-/en/John-Ousterhout/dp/1732102201) (Chapter 4: Modules should be deep) where I learnt about Deep and Shallow modeling, both exceptional books.

---

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️
