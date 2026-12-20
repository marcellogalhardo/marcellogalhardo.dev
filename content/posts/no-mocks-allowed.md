---
title: "No Mocks Allowed"
date: 2023-06-28T18:34:00+01:00
draft: false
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

Mocks are useful at system boundaries and in legacy code you cannot easily refactor. When every unit test needs a mock library just to construct a class, that friction usually points to tight coupling[^2].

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
	suspend fun findEmployeesBornOn(month: Int, day: Int): List<Employee> =
		findEmployees()
			.filter { it.month == month && it.day == day }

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

Further reading:

- [Ports and Adapters Architecture](http://wiki.c2.com/?PortsAndAdaptersArchitecture)
- [Ports and Adapters / Hexagonal Architecture](https://www.dossier-andreas.net/software_architecture/ports_and_adapters.html)
- [Testing on the Toilet: Do Not Overuse Mocks](https://testing.googleblog.com/2013/05/testing-on-toilet-dont-overuse-mocks.html)
- [Testing on the Toilet: Test Behaviour, Not Implementation](https://testing.googleblog.com/2013/08/testing-on-toilet-test-behavior-not.html)
- [Testing on the Toilet: Change-Detector Tests Considered Harmful](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html)
- [Jetpack: Do Not Mock](https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-core-core-role-release/docs/do_not_mock.md)
- [Joe Blubaugh: Do Not Mock](https://joeblu.com/blog/2023_06_mocks/)
- [Fakes Are Great, But Mocks I Hate](https://www.billjings.com/posts/title/fakes-are-great-but-mocks-i-hate/)
- [Testing Without Mocks](https://www.jamesshore.com/v2/projects/nullables/testing-without-mocks)
- [How to Write Good Tests](https://github.com/mockito/mockito/wiki/How-to-write-good-tests)

### Frequently Asked Questions

1. That is an article about tests. Why is there not a single test?

Good question. I did plan to write a before and after with tests, but the draft of my article got featured on [Android Weekly #577](https://androidweekly.net/issues/issue-577) (?), and I _really-really want to play Final Fantasy 16_ so I guess this is now the final version.

2. That is interesting but how does it look in practice?

One of the article's reviewers has been kind and shared a real use case from their production project:

![Sign-Up Form](/images/no-mocks-allowed-example.jpeg)

3. Should I do that for everything?

Software engineering is about trade-offs. I recommend following the [Principle of Least Power: Dependency Injection](https://www.lihaoyi.com/post/StrategicScalaStylePrincipleofLeastPower.html#dependency-injection) and build up as your requirements force you to introduce more complexity.

4. You could achieve Ports & Adapters by introducing an interface to the repository. What is the advantage?

True. A single repository interface is less complex. But they are often shared between multiple features creating a coupling between the components of our system. That is not necessarily a problem, it is a trade-off.

### Credits

Special thanks to [Jacob Rein](https://twitter.com/deathssouls), [Stojan Anastasov](https://twitter.com/s_anastasov), [Fabricio Vergara](https://www.linkedin.com/in/fabriciovergal), [Thiago Souto](https://twitter.com/othiagosouto) and [Guilherme Baptista](https://github.com/guilhermesgb) for their proofread review! 🔍

And a special thank you to [Niek Haarman](https://twitter.com/n_haarman) for the [Twitter thread](https://twitter.com/n_haarman/status/1610908251553501184) that motivated me to write the blog post.

---

> ℹ️ If you enjoyed the article you might enjoy following me on [Bluesky](https://bsky.app/profile/marcellogalhardo.dev). ℹ️

[^1]: That is a stretch, I know. Any testing framework or library can introduce overhead. It's not exclusive to mocks.
[^2]: See [How to Write Good Tests](https://github.com/mockito/mockito/wiki/How-to-write-good-tests) for more examples.
[^3]: While it is important to minimize unnecessary dependencies, in practical scenarios, it is not always possible or even desirable to have zero dependencies.
[^4]: Birthday example is inspired by [Birthday Greetings Kata](http://matteo.vaccari.name/blog/archives/154).
[^5]: Alternatively, you can use a nested [Functional Interface](https://kotlinlang.org/docs/fun-interfaces.html) instead of a [higher-order functions](https://kotlinlang.org/docs/lambdas.html). That is useful when you need distinguished types, such as when using libraries such as [Dagger](https://dagger.dev/) or [Koin](https://insert-koin.io/).
[^6]: I know the example is too simple, there isn't much to test. But I hope you get the point.
[^7]: `BirthdayViewModel` is the system, `findEmployeeNamesBornToday` is a port, and `createFindEmployeeNamesBornToday` creates the adapter. Mastering Ports & Adapters is a powerful skill which can be applied to *any level of abstraction* (functions, classes, or entire modules!) as you see fit.
