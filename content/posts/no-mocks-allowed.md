---
title: "No Mocks Allowed"
date: 2023-06-28T18:34:00+01:00
draft: false
description: "Why relying on mocking libraries everywhere creates brittle tests, and how to design testable code with fakes."
toc: false
images:
- /logo.png
categories:
- software development
tags:
  - android
  - kotlin
  - testing
  - software-engineering
---

**Note:** The title is a nod to the Fallout community [No Mutants Allowed](https://www.nma-fallout.com/), not a hard rule against mocks.

![no-mutants-allowed](/images/no-mutants-allowed.png)

[Testable code](http://xunitpatterns.com/design%20for%20testability.html) makes software easier to evolve. When a class is hard to construct in a test, it is tempting to reach for a [mock](http://xunitpatterns.com/Mock%20Object.html) library (such as Mockito Kotlin or MockK) to get coverage quickly. Mocks are useful at system boundaries and in legacy code, but leaning on them everywhere comes with real tradeoffs:

1. **Brittle, [change-detector tests](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html).** Mock-heavy tests often assert implementation details, breaking on refactors even when behavior stays identical.
2. **False confidence.** High coverage with mocked dependencies can hide the fact that no real behavior is being verified.
3. **Slower test suites[^1].** Reflection and proxy generation add overhead as mock usage grows.

When every unit test needs a mock library just to construct a class, that friction usually points to tight coupling[^2].

> "There is a deep synergy between testability and good design. All of the pain that we feel when writing unit tests points at underlying design problems."
> -- Michael Feathers

Below, we use [inversion of control](https://en.wikipedia.org/wiki/Inversion_of_control) with [higher-order functions](https://kotlinlang.org/docs/lambdas.html) or [functional interfaces](https://kotlinlang.org/docs/fun-interfaces.html) to make code testable without mocks. The goal is to minimize dependencies[^3], especially on shared app-wide classes or data models the [System Under Test (SUT)](http://xunitpatterns.com/SUT.html) does not own.

**Shared understanding:** Here, *dependency* means a direct import between two functions, classes, or modules.

### The Birthday Feature

Consider a feature that lists employees whose birthday is today[^4]:
1. Load employee records from a database.
2. Display the records matching today's date.

An existing `EmployeeRepository` is already shared across the app, so we add a filtering method:

```kotlin
class EmployeeRepository {

	// New method!
	suspend fun findEmployeesBornOn(month: Month, dayOfMonth: Int): List<Employee> =
		findEmployees()
			.filter { it.birthday.month == month && it.birthday.dayOfMonth == dayOfMonth }

	// Old method, reused.
	suspend fun findEmployees(): List<Employee> =
		TODO("Load employees from a DB")
		
	// 20+ unrelated methods...
}
```

And its shared model:

```kotlin
data class Employee(
	val id: EmployeeId,
	val name: String,
	val birthday: LocalDate,
	
	// 20+ unrelated properties...
)
```

The UI already exists; we need the `ViewModel` connecting it to the repository.

A **typical** `BirthdayViewModel` looks like this:

```kotlin
class BirthdayViewModel(
	repository: EmployeeRepository,
) : ViewModel() {

	private val _employeeBirthdays = MutableStateFlow(emptyList<Employee>())
	val employeeBirthdays = _employeeBirthdays.asStateFlow()

	init {
		viewModelScope.launch {
			val today = LocalDate.now()
			_employeeBirthdays.value = repository
				.findEmployeesBornOn(today.month, dayOfMonth = today.dayOfMonth)
		}
	}
}
```

This creates a few issues:
- `BirthdayViewModel` depends on a shared `Repository` even though it only calls `findEmployeesBornOn`.
- It depends on `Employee`, a shared data model it does not own, even though it only needs `name` and `birthday`.
- Any unrelated change to `EmployeeRepository` or `Employee` affects `BirthdayViewModel`.
- `LocalDate.now()` is hardcoded as a static call, making date-dependent tests awkward.

![no-mocks-allowed-diagram-before](/images/no-mocks-allowed-diagram-before.png)

Instead of coupling the feature to `EmployeeRepository` and `Employee`, we can invert control.

### Function as an Interface

The `ViewModel` only needs two things:

1. Load employee names and birthdays.
2. Read the current date.

In Kotlin, [higher-order functions](https://kotlinlang.org/docs/lambdas.html) let you treat a [function as an interface](https://fsharpforfunandprofit.com/posts/convenience-functions-as-interfaces/)[^5].

Here is `BirthdayViewModel` using function parameters[^6]:

```kotlin
class BirthdayViewModel(
    findEmployees: suspend () -> List<Employee>,
    now: () -> LocalDate,
) : ViewModel() {

	private val _employeeBirthdays = MutableStateFlow(emptyList<Employee>())
	val employeeBirthdays = _employeeBirthdays.asStateFlow()

	init {
		viewModelScope.launch {
			val today = now()
			_employeeBirthdays.value = findEmployees()
				.filter { it.birthday.month == today.month && it.birthday.dayOfMonth == today.dayOfMonth }
		}
	}

    data class Employee(val name: String, val birthday: LocalDate)
}

// Wired inline for brevity; split across modules or use DI in production.
val BirthdayViewModelFactory: ViewModelProvider.Factory = viewModelFactory {
	initializer {
		val application = (this[APPLICATION_KEY] as MyApplication)
		val repository = application.employeeRepository
		BirthdayViewModel(
			findEmployees = suspend {
				// Map shared repo model to feature-owned Employee.
				repository
					.findEmployees()
					.map { BirthdayViewModel.Employee(it.name, it.birthday) }
			},
			now = LocalDate::now,
		)
	}
}
```

What changes:

- Tests pass one-line lambdas for `findEmployees` and `now` with no mocking library.
- `BirthdayViewModel` sees only the exact function and fields it needs.
- Unrelated changes in `EmployeeRepository` or the shared `Employee` model no longer touch `BirthdayViewModel`.

![no-mocks-allowed-diagram-after](/images/no-mocks-allowed-diagram-after.png)

### Wrapping Up

Mocks are not inherently bad, but leaning on them everywhere hides tight coupling. By passing only the functions a class actually needs, you apply "Ports & Adapters"[^7] at the function level: production wires the real repository, and tests pass a one-line fake.

### F.A.Q.

#### 1. This is an article about tests. Why is there not a single test?

Good question. I planned to write a before-and-after with tests, but the draft got featured on [Android Weekly #577](https://androidweekly.net/issues/issue-577), and I *really* wanted to play Final Fantasy 16, so this became the final version.

#### 2. That is interesting, but how does it look in practice?

One of the reviewers shared a real example from their production project:

![Sign-Up Form](/images/no-mocks-allowed-example.jpeg)

#### 3. Should I do this for everything?

No. Software engineering is about tradeoffs. Follow the [Principle of Least Power: Dependency Injection](https://www.lihaoyi.com/post/StrategicScalaStylePrincipleofLeastPower.html#dependency-injection) and add abstraction only when your requirements demand it.

#### 4. You could achieve Ports & Adapters by introducing an interface for the repository. What is the advantage?

True. A repository interface is simpler upfront, and often enough. The downside is that shared interfaces tend to couple unrelated features together. That is not always a problem; it is a tradeoff.

### Credits

Special thanks to [Jacob Rein](https://twitter.com/deathssouls), [Stojan Anastasov](https://twitter.com/s_anastasov), [Fabricio Vergara](https://www.linkedin.com/in/fabriciovergal), [Thiago Souto](https://twitter.com/othiagosouto), and [Guilherme Baptista](https://github.com/guilhermesgb) for reviewing this post.

Special thanks also to [Niek Haarman](https://twitter.com/n_haarman) for the [Twitter thread](https://twitter.com/n_haarman/status/1610908251553501184) that motivated it.

### Further Reading

- [Jetpack: Do Not Mock](https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-core-core-role-release/docs/do_not_mock.md)
- [How to Write Good Tests (Mockito Wiki)](https://github.com/mockito/mockito/wiki/How-to-write-good-tests)
- [Testing on the Toilet: Do Not Overuse Mocks](https://testing.googleblog.com/2013/05/testing-on-toilet-dont-overuse-mocks.html)
- [Testing on the Toilet: Test Behaviour, Not Implementation](https://testing.googleblog.com/2013/08/testing-on-toilet-test-behavior-not.html)
- [Testing on the Toilet: Change-Detector Tests Considered Harmful](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html)
- [Testing Without Mocks (James Shore)](https://www.jamesshore.com/v2/projects/nullables/testing-without-mocks)
- [Fakes Are Great, But Mocks I Hate](https://www.billjings.com/posts/title/fakes-are-great-but-mocks-i-hate/)
- [Joe Blubaugh: Do Not Mock](https://joeblu.com/blog/2023_06_mocks/)
- [Ports and Adapters Architecture](http://wiki.c2.com/?PortsAndAdaptersArchitecture)
- [Ports and Adapters / Hexagonal Architecture](https://www.dossier-andreas.net/software_architecture/ports_and_adapters.html)

[^1]: That is a stretch, I know. Any testing framework or library can introduce overhead; it is not exclusive to mocks.
[^2]: See [How to Write Good Tests](https://github.com/mockito/mockito/wiki/How-to-write-good-tests) for more examples.
[^3]: Minimizing unnecessary dependencies helps, though zero dependencies is rarely practical or desirable.
[^4]: Birthday example is inspired by [Birthday Greetings Kata](http://matteo.vaccari.name/blog/archives/154).
[^5]: Alternatively, use a nested [Functional Interface](https://kotlinlang.org/docs/fun-interfaces.html) instead of [higher-order functions](https://kotlinlang.org/docs/lambdas.html). Useful when you need distinct types for DI libraries like [Dagger](https://dagger.dev/) or [Koin](https://insert-koin.io/).
[^6]: The example is intentionally minimal to focus on the structure.
[^7]: `BirthdayViewModel` is the system, `findEmployees` is the port, and `BirthdayViewModelFactory` wires the adapter. Ports & Adapters works at any level of abstraction (functions, classes, or modules).
