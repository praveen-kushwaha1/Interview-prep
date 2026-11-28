### Complete Kotlin Interview Questions and Answers with Examples

Since your target is Senior Java Backend Developer and you already have Java/Spring Boot experience, I'll structure this Kotlin interview guide from beginner to advanced level.

The focus will be on:

* Kotlin fundamentals and syntax.

* Java vs Kotlin differences.

* OOP and functional programming.

* Collections, null safety and scope functions.

* Coroutines and concurrency.

* Exception handling and generics.

* Kotlin with Spring Boot.

* Advanced Kotlin and real-world interview scenarios.

Kotlin interview preparation roadmap

LEVEL

Beginner → Senior

### 01

Kotlin Basics

15 questions

### 02

OOP Concepts

12 questions

### 03

Null Safety

8 questions

### 04

Collections & Functional Programming

12 questions

### 05

Scope Functions

8 questions

### 06

Advanced Kotlin

12 questions

### 07

Coroutines & Concurrency

12 questions

### 08

Java vs Kotlin

10 questions

### 09

Kotlin with Spring Boot

12 questions

### 10

Coding & Scenario Questions

15 questions

### 1\. Kotlin Basics

### Q1. What is Kotlin?

Kotlin is a statically typed, modern programming language developed by JetBrains.

It runs on the JVM and is fully interoperable with Java.

Features:

* Null safety

* Concise syntax

* Object-oriented programming

* Functional programming

* Coroutines

* Extension functions

* Smart casting

Example:

```kotlin
fun main() {
    val name = "Praveen"
    println("Hello $name")
}
```

Output:

```text
Hello Praveen
```

### Q2. What are the advantages of Kotlin?

* Less boilerplate code than Java.

* Built-in null safety.

* Supports functional programming.

* Java interoperability.

* Data classes.

* Extension functions.

* Coroutines for asynchronous programming.

### Q3. What is the difference between val and var?

| val                             | var                             |
| ------------------------------- | ------------------------------- |
| Read-only reference             | Mutable reference               |
| Cannot be reassigned            | Can be reassigned               |
| Similar to Java final reference | Similar to normal Java variable |

Example:

```kotlin
fun main() {
    val name = "Praveen"
    var age = 26

    // name = "Rahul" // Compilation error

    age = 27

    println(name)
    println(age)
}
```

Important interview point: `val` does not make an object immutable. It only prevents reassignment of the reference.

### Q4. What is the difference between var, val and const val?

```kotlin
var age = 25

val name = "Praveen"

const val MAX_AGE = 100
```

* `var`: Mutable variable.

* `val`: Read-only reference.

* `const val`: Compile-time constant.

`const val` can be declared at top level or inside an object/companion object, and its value must be a compile-time constant.

### Q5. What are Kotlin data types?

Kotlin provides:

| Type    | Example               |
| ------- | --------------------- |
| Int     | val age = 25          |
| Long    | val number = 100L     |
| Float   | val price = 10.5f     |
| Double  | val salary = 50000.50 |
| Boolean | val active = true     |
| Char    | val grade = 'A'       |
| String  | val name = "Kotlin"   |

### Q6. What is type inference?

Kotlin automatically identifies the variable's data type.

```kotlin
val age = 25
val name = "Kotlin"
val salary: Double = 50000.0
```

Here, Kotlin automatically infers `Int` and `String`.

### Q7. What is string interpolation?

String interpolation allows us to insert variables and expressions inside strings.

```kotlin
fun main() {
    val name = "Praveen"
    val age = 26

    println("My name is $name")
    println("Next year age: ${age + 1}")
}
```

### Q8. What is the difference between == and ===?

This is a frequently asked question.

| Operator | Meaning                                             |
| -------- | --------------------------------------------------- |
| ==       | Structural equality (checks values)                 |
| ===      | Referential equality (checks same object reference) |

Example:

```kotlin
fun main() {
    val a = String(charArrayOf('K', 'o', 't', 'l', 'i', 'n'))
    val b = String(charArrayOf('K', 'o', 't', 'l', 'i', 'n'))

    println(a == b)  // true
    println(a === b) // false
}
```

### Q9. What is the difference between if and when?

`if` is used for conditional execution.

`when` is similar to Java's switch statement but more powerful.

```kotlin
fun main() {
    val marks = 85

    when {
        marks >= 90 -> println("A Grade")
        marks >= 75 -> println("B Grade")
        marks >= 50 -> println("C Grade")
        else -> println("Fail")
    }
}
```

### Q10. What is a range in Kotlin?

A range represents a sequence of values.

```kotlin
fun main() {
    for (i in 1..5) {
        println(i)
    }
}
```

Important operators:

| Operator     | Meaning          |
| ------------ | ---------------- |
| 1..5         | 1 to 5 inclusive |
| 1..<5        | 1 to 4           |
| 1 until 5    | 1 to 4           |
| 5 downTo 1   | 5 to 1           |
| 1..10 step 2 | 1, 3, 5, 7, 9    |

### Q11. What is the difference between while and do-while?

```kotlin
var i = 1

while (i <= 3) {
    println(i)
    i++
}
```

Do-while executes at least once.

```kotlin
var i = 1

do {
    println(i)
    i++
} while (i <= 3)
```

### Q12. What is Unit in Kotlin?

`Unit` represents no meaningful return value.

Similar to `void` in Java.

```kotlin
fun display(): Unit {
    println("Hello Kotlin")
}
```

You can omit the return type:

```kotlin
fun display() {
    println("Hello Kotlin")
}
```

### Q13. What is Nothing in Kotlin?

`Nothing` represents a value that never exists because the function never completes normally.

```kotlin
fun fail(message: String): Nothing {
    throw IllegalArgumentException(message)
}
```

Useful for functions that always throw exceptions or never return.

### Q14. What is the difference between break and continue?

```kotlin
for (i in 1..5) {
    if (i == 3) continue
    if (i == 5) break

    println(i)
}
```

Output:

```text
1
2
4
```

### Q15. What is a function in Kotlin?

A function is a reusable block of code.

```kotlin
fun add(a: Int, b: Int): Int {
    return a + b
}

fun main() {
    println(add(10, 20))
}
```

You can also use a single-expression function:

```kotlin
fun add(a: Int, b: Int) = a + b
```

### 2\. Kotlin OOP Concepts

### Q16. What are the four pillars of OOP?

* Encapsulation

* Inheritance

* Polymorphism

* Abstraction

Kotlin supports all four concepts.

### Q17. What is a class in Kotlin?

A class is a blueprint for creating objects.

```kotlin
class Employee(
    val id: Int,
    val name: String
) {
    fun display() {
        println("$id - $name")
    }
}

fun main() {
    val employee = Employee(101, "Praveen")
    employee.display()
}
```

### Q18. What is a constructor?

A constructor initializes an object.

Kotlin supports:

* Primary constructor

* Secondary constructor

```kotlin
class Employee(
    val name: String
) {
    var salary: Double = 0.0

    constructor(name: String, salary: Double) : this(name) {
        this.salary = salary
    }
}
```

### Q19. What is an init block?

The `init` block executes during object initialization, after the primary constructor parameters are available and before secondary constructor bodies.

```kotlin
class Employee(val name: String) {

    init {
        println("Employee created: $name")
    }
}
```

### Q20. Is inheritance supported in Kotlin?

Yes. However, Kotlin classes are final by default.

Use the `open` keyword to allow inheritance.

```kotlin
open class Animal {
    open fun sound() {
        println("Animal sound")
    }
}

class Dog : Animal() {
    override fun sound() {
        println("Dog barks")
    }
}
```

### Q21. What is an abstract class?

An abstract class cannot be instantiated directly.

```kotlin
abstract class Vehicle {

    abstract fun start()

    fun stop() {
        println("Vehicle stopped")
    }
}

class Car : Vehicle() {

    override fun start() {
        println("Car started")
    }
}
```

### Q22. What is an interface?

An interface defines a contract that implementing classes must follow.

```kotlin
interface Payment {
    fun pay(amount: Double)

    fun receipt() {
        println("Payment completed")
    }
}

class UpiPayment : Payment {
    override fun pay(amount: Double) {
        println("Paid $amount using UPI")
    }
}
```

### Q23. Abstract class vs Interface?

| Abstract class                         | Interface                                                                               |
| -------------------------------------- | --------------------------------------------------------------------------------------- |
| Can have constructors                  | Cannot have constructors                                                                |
| Can maintain state                     | Can have abstract and concrete properties, but cannot hold backing-field instance state |
| Supports abstract and concrete methods | Supports abstract and concrete methods                                                  |
| A class can extend only one class      | A class can implement multiple interfaces                                               |

### Q24. What is a data class?

A data class is designed to hold data.

Kotlin automatically generates:

* `equals()`

* `hashCode()`

* `toString()`

* `copy()`

* `componentN()`

```kotlin
data class Employee(
    val id: Int,
    val name: String,
    val salary: Double
)

fun main() {
    val emp1 = Employee(101, "Praveen", 50000.0)

    val emp2 = emp1.copy(salary = 60000.0)

    println(emp1)
    println(emp2)
}
```

### Q25. What is an object declaration?

An object declaration creates a singleton.

```kotlin
object DatabaseConnection {

    fun connect() {
        println("Database connected")
    }
}

fun main() {
    DatabaseConnection.connect()
}
```

### Q26. What is a companion object?

A companion object provides members associated with a class rather than individual instances.

```kotlin
class Employee {

    companion object {
        const val COMPANY = "ABC Technologies"

        fun companyName() {
            println(COMPANY)
        }
    }
}

fun main() {
    Employee.companyName()
}
```

### Q27. What is an enum class?

An enum represents a fixed set of constants.

```kotlin
enum class Status {
    PENDING,
    APPROVED,
    REJECTED
}

fun main() {
    val status = Status.APPROVED

    println(status)
}
```

### Q28. What is a sealed class?

A sealed class restricts which classes can directly inherit from it.

It is useful for representing a fixed set of states.

```kotlin
sealed class ApiResponse

data class Success(val data: String) : ApiResponse()

data class Error(val message: String) : ApiResponse()

object Loading : ApiResponse()

fun handleResponse(response: ApiResponse) {
    when (response) {
        is Success -> println(response.data)
        is Error -> println(response.message)
        Loading -> println("Loading...")
    }
}
```

Interview use case: API response handling, payment status and error states.

### 3\. Kotlin Null Safety

Null safety is one of Kotlin's biggest advantages over Java.

### Q29. What is null safety?

Kotlin prevents assigning null to a normal non-nullable variable.

```kotlin
var name: String = "Kotlin"

// name = null // Compilation error
```

To allow null:

```kotlin
var name: String? = "Kotlin"

name = null
```

### Q30. What is the safe call operator (?.)?

It safely accesses a property or method of a nullable object.

```kotlin
val name: String? = null

println(name?.length)
```

Output:

```text
null
```

### Q31. What is the Elvis operator (?:)?

It provides a default value when the expression on the left is null.

```kotlin
val name: String? = null

val result = name ?: "Guest"

println(result)
```

Output:

```text
Guest
```

### Q32. What is the not-null assertion operator (!!)?

It tells Kotlin that a nullable value is definitely not null.

```kotlin
val name: String? = null

println(name!!.length)
```

This throws `NullPointerException`.

Avoid using `!!` unless you are absolutely certain the value cannot be null.

### Q33. What is the let function with null safety?

`let` can execute code only when a nullable value is non-null.

```kotlin
val name: String? = "Praveen"

name?.let {
    println("Name: $it")
}
```

### Q34. What is smart casting?

Kotlin automatically casts a variable after checking its type or nullability when the compiler can guarantee that it remains unchanged.

```kotlin
fun printLength(value: Any) {
    if (value is String) {
        println(value.length)
    }
}
```

### Q35. What is the difference between nullable and non-nullable types?

```kotlin
val name: String = "Kotlin"

val city: String? = null
```

* `String`: Cannot hold null.

* `String?`: Can hold null.

### Q36. How do you handle nullable values in Kotlin?

Common approaches:

* Safe call `?.`

* Elvis operator `?:`

* `let`

* Null checks

* `requireNotNull()`

* `checkNotNull()`

### 4\. Kotlin Collections and Functional Programming

### Q37. What are collections in Kotlin?

Kotlin provides three main collection interfaces:

* List

* Set

* Map

Collections have read-only and mutable variants.

```kotlin
val list = listOf(10, 20, 30)

val mutableList = mutableListOf(10, 20, 30)

mutableList.add(40)
```

### Q38. Difference between List and MutableList?

| List                                                | MutableList         |
| --------------------------------------------------- | ------------------- |
| Read-only interface                                 | Mutable interface   |
| Cannot add or remove elements through the interface | Supports add/remove |
| listOf()                                            | mutableListOf()     |

Important: Read-only does not necessarily mean deeply immutable.

### Q39. What is map()?

Transforms every element in a collection.

```kotlin
val numbers = listOf(1, 2, 3, 4)

val result = numbers.map {
    it * 2
}

println(result)
```

Output:

```text
[2, 4, 6, 8]
```

### Q40. What is filter()?

Returns elements that satisfy a condition.

```kotlin
val numbers = listOf(10, 15, 20, 25, 30)

val result = numbers.filter {
    it > 20
}

println(result)
```

Output:

```text
[25, 30]
```

### Q41. What is reduce()?

Combines collection elements into a single result.

```kotlin
val numbers = listOf(1, 2, 3, 4)

val result = numbers.reduce { total, number ->
    total + number
}

println(result)
```

Output:

```text
10
```

### Q42. What is fold()?

Similar to reduce, but it accepts an initial value.

```kotlin
val numbers = listOf(1, 2, 3, 4)

val result = numbers.fold(100) { total, number ->
    total + number
}

println(result)
```

Output:

```text
110
```

### Q43. What is the difference between map and flatMap?

`map()` transforms elements.

`flatMap()` transforms and flattens nested collections.

```kotlin
val numbers = listOf(1, 2, 3)

val result = numbers.map {
    listOf(it, it * 10)
}

println(result)
```

Output:

```text
[[1, 10], [2, 20], [3, 30]]
```

Using `flatMap()`:

```kotlin
val result = numbers.flatMap {
    listOf(it, it * 10)
}

println(result)
```

Output:

```text
[1, 10, 2, 20, 3, 30]
```

### Q44. What is forEach()?

Executes an operation for every element.

```kotlin
val names = listOf("Java", "Kotlin", "Spring")

names.forEach {
    println(it)
}
```

### Q45. What is groupBy()?

Groups collection elements based on a key.

```kotlin
data class Employee(
    val name: String,
    val department: String
)

val employees = listOf(
    Employee("Amit", "IT"),
    Employee("Rahul", "HR"),
    Employee("Praveen", "IT")
)

val result = employees.groupBy {
    it.department
}

println(result)
```

### Q46. What is distinct()?

Removes duplicate elements.

```kotlin
val numbers = listOf(1, 2, 2, 3, 3, 4)

println(numbers.distinct())
```

Output:

```text
[1, 2, 3, 4]
```

### Q47. What is associateBy()?

Creates a map using a selected property as the key.

```kotlin
data class Employee(
    val id: Int,
    val name: String
)

val employees = listOf(
    Employee(101, "Amit"),
    Employee(102, "Praveen")
)

val result = employees.associateBy {
    it.id
}
```

### Q48. What is the difference between Sequence and Collection?

| Collection                                              | Sequence                                                |
| ------------------------------------------------------- | ------------------------------------------------------- |
| Operations generally execute eagerly                    | Intermediate operations execute lazily                  |
| Intermediate operations create intermediate collections | Intermediate operations are chained                     |
| Good for smaller or simple operations                   | Can reduce intermediate allocations for large pipelines |

Example:

```kotlin
val result = listOf(1, 2, 3, 4, 5)
    .asSequence()
    .filter { it % 2 == 0 }
    .map { it * 10 }
    .toList()

println(result)
```

### 5\. Kotlin Scope Functions

This is a very important topic for interviews.

Kotlin provides five major scope functions.

| Function | Object reference | Return value    |
| -------- | ---------------- | --------------- |
| let      | it               | Lambda result   |
| run      | this             | Lambda result   |
| with     | this             | Lambda result   |
| apply    | this             | Original object |
| also     | it               | Original object |

### Q49. What is let()?

Used for null checks and transformations.

```kotlin
val name: String? = "Praveen"

name?.let {
    println(it.uppercase())
}
```

### Q50. What is apply()?

Used to initialize an object.

```kotlin
data class Employee(
    var name: String = "",
    var age: Int = 0
)

val employee = Employee().apply {
    name = "Praveen"
    age = 26
}
```

### Q51. What is also()?

Used for additional operations such as logging or debugging.

```kotlin
val numbers = mutableListOf(1, 2, 3)
    .also {
        println("Before adding: $it")
    }
    .apply {
        add(4)
    }

println(numbers)
```

### Q52. What is run()?

Used to execute a block and return its result.

```kotlin
val result = "Kotlin".run {
    uppercase() + " LANGUAGE"
}

println(result)
```

### Q53. What is with()?

Used to perform multiple operations on an object.

```kotlin
val employee = Employee("Praveen", "IT")

with(employee) {
    println(name)
    println(department)
}
```

### 6\. Advanced Kotlin Concepts

### Q54. What are extension functions?

Extension functions allow you to add functions to existing classes without modifying their source code.

```kotlin
fun String.greet(): String {
    return "Hello $this"
}

fun main() {
    println("Praveen".greet())
}
```

### Q55. What are higher-order functions?

A function that accepts another function as an argument or returns a function.

```kotlin
fun calculate(
    a: Int,
    b: Int,
    operation: (Int, Int) -> Int
): Int {
    return operation(a, b)
}

fun main() {
    val result = calculate(10, 20) { x, y ->
        x + y
    }

    println(result)
}
```

### Q56. What is a lambda expression?

A lambda is an anonymous function.

```kotlin
val add = { a: Int, b: Int ->
    a + b
}

println(add(10, 20))
```

### Q57. What is an inline function?

An inline function asks the compiler to substitute the function body at the call site where possible.

```kotlin
inline fun execute(action: () -> Unit) {
    action()
}

fun main() {
    execute {
        println("Executing inline function")
    }
}
```

Useful for reducing lambda-related overhead in suitable cases.

### Q58. What is a reified type parameter?

Reified type parameters allow you to access the generic type at runtime inside an inline function.

```kotlin
inline fun <reified T> checkType(value: Any): Boolean {
    return value is T
}

fun main() {
    println(checkType<String>("Kotlin"))
}
```

### Q59. What are generics in Kotlin?

Generics allow classes and functions to work with different data types while maintaining type safety.

```kotlin
class Box<T>(val value: T)

fun main() {
    val intBox = Box(100)
    val stringBox = Box("Kotlin")

    println(intBox.value)
    println(stringBox.value)
}
```

### Q60. What are in and out keywords?

They represent variance in Kotlin generics.

* `out`: Covariance. Produces values of type T.

* `in`: Contravariance. Consumes values of type T.

```kotlin
interface Producer<out T> {
    fun produce(): T
}

interface Consumer<in T> {
    fun consume(value: T)
}
```

### Q61. What is delegation?

Delegation allows a class to delegate the implementation of an interface to another object.

```kotlin
interface Printer {
    fun print()
}

class RealPrinter : Printer {
    override fun print() {
        println("Printing document")
    }
}

class PrinterService(
    printer: Printer
) : Printer by printer
```

### Q62. What is lazy initialization?

The `by lazy` delegate initializes a property only when it is accessed for the first time.

```kotlin
val database by lazy {
    println("Connecting database")
    "Database Connected"
}

fun main() {
    println(database)
    println(database)
}
```

The initialization block runs only once per property instance.

### Q63. What is lateinit?

`lateinit` allows delayed initialization of a non-null mutable property.

```kotlin
class EmployeeService {
    lateinit var employeeName: String

    fun initialize() {
        employeeName = "Praveen"
    }
}
```

Important:

* Only applicable to `var`.

* Cannot be used with primitive types as declared non-null properties.

* Accessing before initialization throws `UninitializedPropertyAccessException`.

### Q64. Difference between lateinit and lazy?

| lateinit                                          | lazy                                     |
| ------------------------------------------------- | ---------------------------------------- |
| Used with var                                     | Used with val                            |
| Manual initialization                             | Automatic initialization on first access |
| Can be initialized later                          | Initialized once                         |
| Commonly used in dependency injection and testing | Commonly used for expensive properties   |

### Q65. What is operator overloading?

Kotlin allows predefined operators to be implemented for custom classes.

```kotlin
data class Point(
    val x: Int,
    val y: Int
) {
    operator fun plus(other: Point): Point {
        return Point(
            x + other.x,
            y + other.y
        )
    }
}

fun main() {
    val p1 = Point(10, 20)
    val p2 = Point(30, 40)

    println(p1 + p2)
}
```

### 7\. Kotlin Coroutines and Concurrency

Very important for senior backend interviews

### Q66. What are coroutines?

Coroutines are lightweight units of asynchronous programming supported by Kotlin.

They allow suspending and resuming execution without blocking the underlying thread while waiting for a suspending operation.

Example:

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking {

    launch {
        delay(1000)
        println("Coroutine executed")
    }

    println("Main function")
}
```

### Q67. What is suspend function?

A suspend function can suspend execution without blocking the underlying thread when used with a compatible suspending operation.

```kotlin
suspend fun fetchUser(): String {
    delay(1000)
    return "Praveen"
}
```

### Q68. What is launch?

`launch` starts a coroutine and returns a `Job`.

```kotlin
runBlocking {
    val job = launch {
        delay(1000)
        println("Task completed")
    }

    job.join()
}
```

### Q69. What is async?

`async` starts a coroutine and returns a `Deferred<T>` that provides a result through `await()`.

```kotlin
runBlocking {

    val result = async {
        delay(1000)
        100
    }

    println(result.await())
}
```

### Q70. Difference between launch and async?

| launch                                                             | async                                      |
| ------------------------------------------------------------------ | ------------------------------------------ |
| Returns Job                                                        | Returns Deferred                           |
| Does not return a computed result                                  | Returns a result through await             |
| Used for fire-and-forget style tasks within structured concurrency | Used for concurrent result-producing tasks |

### Q71. What is delay()?

Suspends a coroutine for a specified time without blocking the underlying thread.

```kotlin
runBlocking {
    println("Start")

    delay(2000)

    println("End")
}
```

### Q72. Difference between Thread.sleep() and delay()?

| Thread.sleep()                 | delay()                            |
| ------------------------------ | ---------------------------------- |
| Blocks current thread          | Suspends coroutine                 |
| Java/JVM blocking operation    | Coroutine suspending operation     |
| Consumes thread while sleeping | Frees thread to perform other work |

### Q73. What is runBlocking?

`runBlocking` starts a coroutine and blocks the current thread until its body and children complete.

It is useful for simple examples and bridging blocking code to coroutines, but should generally not be used inside normal asynchronous application request processing.

### Q74. What is CoroutineScope?

A CoroutineScope defines the lifecycle and context of coroutines.

```kotlin
val scope = CoroutineScope(Dispatchers.Default)

scope.launch {
    println("Background task")
}
```

In production, manage the scope lifecycle and cancel it when its owner is destroyed.

### Q75. What are dispatchers?

Dispatchers determine which threads execute coroutine work.

| Dispatcher             | Usage                                    |
| ---------------------- | ---------------------------------------- |
| Dispatchers.Main       | UI operations                            |
| Dispatchers.IO         | Blocking I/O operations                  |
| Dispatchers.Default    | CPU-intensive operations                 |
| Dispatchers.Unconfined | Advanced, specialized execution behavior |

### Q76. What is structured concurrency?

Structured concurrency ensures that child coroutines belong to a parent scope.

Benefits:

* Proper lifecycle management.

* Cancellation propagation.

* Exception handling.

* Avoids unmanaged background tasks.

### Q77. What is coroutine cancellation?

Coroutines can be cancelled through their Job.

```kotlin
runBlocking {
    val job = launch {
        repeat(10) {
            delay(500)
            println("Working...")
        }
    }

    delay(1200)
    job.cancelAndJoin()

    println("Cancelled")
}
```

### Q78. What is SupervisorJob?

`SupervisorJob` allows child coroutines to fail independently without automatically cancelling their sibling coroutines.

Useful when independent background tasks should not fail together.

### Q79. How do you handle exceptions in coroutines?

Common techniques:

* try-catch around suspending operations.

* CoroutineExceptionHandler for uncaught exceptions in suitable coroutine contexts.

* SupervisorJob and supervisorScope.

* Proper exception propagation through async/await.

Example:

```kotlin
runBlocking {
    try {
        val result = async {
            throw IllegalArgumentException("Something went wrong")
        }

        result.await()

    } catch (ex: Exception) {
        println(ex.message)
    }
}
```

### 8\. Java vs Kotlin Interview Questions

### Q80. Difference between Java and Kotlin?

| Java                                 | Kotlin                                                     |
| ------------------------------------ | ---------------------------------------------------------- |
| More boilerplate                     | Concise syntax                                             |
| No built-in null safety              | Built-in null safety                                       |
| Uses switch                          | Uses when                                                  |
| No built-in data class equivalent    | Data classes                                               |
| Traditional static members           | Companion objects and top-level declarations               |
| Supports checked exceptions          | Does not enforce checked exceptions                        |
| No native coroutine language feature | Supports coroutines through libraries and language support |

### Q81. Can Kotlin call Java code?

Yes. Kotlin is fully interoperable with Java on the JVM.

For example, Kotlin can instantiate Java classes, invoke methods and use Java libraries.

### Q82. Can Java call Kotlin code?

Yes.

Kotlin classes compile to JVM bytecode.

Some Kotlin features have Java interoperability considerations, such as:

* Top-level functions.

* Default parameters.

* Extension functions.

* Companion object members.

### Q83. What is @JvmStatic?

It generates a static JVM method for a companion object or object member.

```kotlin
class Employee {

    companion object {
        @JvmStatic
        fun display() {
            println("Employee")
        }
    }
}
```

### Q84. What is @JvmOverloads?

It generates Java-friendly overloads for functions or constructors with default parameter values.

```kotlin
class Employee {

    @JvmOverloads
    fun display(name: String, age: Int = 25) {
        println("$name $age")
    }
}
```

### Q85. What is @JvmField?

It exposes a Kotlin property as a JVM field instead of using normal property accessor methods.

```kotlin
class Employee {
    companion object {
        @JvmField
        val company = "ABC"
    }
}
```

### Q86. Does Kotlin support checked exceptions?

No. Kotlin does not enforce checked exceptions at compile time.

You can still throw and catch exceptions.

```kotlin
fun readFile() {
    throw RuntimeException("File error")
}
```

### Q87. What is a platform type?

A platform type comes from Java code where Kotlin cannot determine nullability reliably.

For example, a Java method returning a reference without nullability annotations may be treated as having flexible nullability in Kotlin.

This can lead to runtime null pointer issues if handled incorrectly.

### Q88. What is the difference between Kotlin Array and List?

* Array is a fixed-size indexed container.

* List is a collection interface.

* MutableList supports collection modifications.

```kotlin
val array = arrayOf(1, 2, 3)

val list = listOf(1, 2, 3)
```

### Q89. Does Kotlin support static methods?

Kotlin does not have Java-style static methods as a language construct.

Instead, it uses:

* Top-level functions.

* Object declarations.

* Companion objects.

* `@JvmStatic` for Java interoperability.

### 9\. Kotlin with Spring Boot

Since you are targeting Java backend positions, pay particular attention to these questions.

### Q90. Can we develop Spring Boot applications using Kotlin?

Yes. Spring Boot supports Kotlin.

Dependencies commonly include:

* Spring Boot Web

* Spring Data JPA

* Spring Security

* Kotlin reflection

* Kotlin Spring compiler plugin

### Q91. Why do we use kotlin-spring plugin?

Kotlin classes are final by default, whereas Spring often needs proxyable classes for features such as:

* `@Transactional`

* `@Configuration`

* `@Component`

* `@Service`

The Kotlin Spring plugin automatically opens relevant annotated classes and methods for proxying.

### Q92. What is kotlin-jpa plugin?

JPA entities need no-argument constructors in common JPA configurations.

The Kotlin JPA plugin helps generate synthetic no-argument constructors for JPA-annotated classes.

### Q93. How do you create a Spring Boot REST controller in Kotlin?

```kotlin
@RestController
@RequestMapping("/employees")
class EmployeeController {

    @GetMapping
    fun getEmployees(): List<String> {
        return listOf(
            "Praveen",
            "Amit",
            "Rahul"
        )
    }
}
```

### Q94. How do you implement constructor injection in Kotlin?

Constructor injection is the recommended approach.

```kotlin
@Service
class EmployeeService(
    private val employeeRepository: EmployeeRepository
) {

    fun getEmployees(): List<Employee> {
        return employeeRepository.findAll()
    }
}
```

No need for `@Autowired` on a single constructor in modern Spring.

### Q95. How do you create a JPA entity in Kotlin?

```kotlin
import jakarta.persistence.*

@Entity
@Table(name = "employees")
class Employee(

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    var id: Long? = null,

    @Column(nullable = false)
    var name: String = ""
)
```

In production, configure the Kotlin JPA/no-arg and Spring plugins correctly. Avoid blindly using data classes for JPA entities because generated equality, hashing and copying can conflict with entity lifecycle and proxy behavior.

### Q96. What is the difference between Kotlin data class and JPA entity?

| Data class                     | JPA entity                                |
| ------------------------------ | ----------------------------------------- |
| Designed to hold data          | Designed to represent persistent entities |
| Generates equals/hashCode/copy | Requires careful equality implementation  |
| Usually immutable properties   | Often mutable properties                  |
| Good for DTOs                  | Good for database persistence             |

### Q97. What is a DTO in Kotlin?

DTO stands for Data Transfer Object.

It transfers data between application layers or API clients.

```kotlin
data class EmployeeRequest(
    val name: String,
    val salary: Double
)
```

### Q98. How do you implement exception handling in Spring Boot Kotlin?

```kotlin
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(RuntimeException::class)
    fun handleException(
        ex: RuntimeException
    ): ResponseEntity<String> {

        return ResponseEntity
            .badRequest()
            .body(ex.message ?: "Something went wrong")
    }
}
```

### Q99. How do you implement validation in Kotlin?

```kotlin
data class EmployeeRequest(

    @field:NotBlank
    val name: String,

    @field:Positive
    val salary: Double
)
```

Controller:

```kotlin
@PostMapping
fun createEmployee(
    @Valid @RequestBody request: EmployeeRequest
): String {
    return "Employee created: ${request.name}"
}
```

Note: Kotlin property annotations sometimes require use-site targets such as `@field:`.

### Q100. What are the benefits of Kotlin in microservices?

* Less boilerplate code.

* Null safety.

* Data classes for DTOs.

* Coroutines for asynchronous workflows.

* Java library interoperability.

* Concise business logic.

* Spring Boot support.

### 10\. Kotlin Coding Interview Questions

These are important practical exercises. Try writing the code yourself before checking the solutions.

### Q101. Reverse a string

```kotlin
fun main() {
    val name = "Kotlin"

    val reversed = name.reversed()

    println(reversed)
}
```

Output:

```text
niltoK
```

### Q102. Check palindrome string

```kotlin
fun main() {
    val input = "madam"

    val result = input == input.reversed()

    println(result)
}
```

Output: `true`

### Q103. Find even numbers from a list

```kotlin
fun main() {
    val numbers = listOf(1, 2, 3, 4, 5, 6)

    val result = numbers.filter {
        it % 2 == 0
    }

    println(result)
}
```

### Q104. Find the maximum number

```kotlin
fun main() {
    val numbers = listOf(10, 50, 20, 80, 30)

    println(numbers.maxOrNull())
}
```

### Q105. Find duplicate elements

```kotlin
fun main() {
    val numbers = listOf(1, 2, 3, 2, 4, 3, 5)

    val duplicates = numbers
        .groupingBy { it }
        .eachCount()
        .filterValues { it > 1 }
        .keys

    println(duplicates)
}
```

Output:

```text
[2, 3]
```

### Q106. Find the frequency of each character

```kotlin
fun main() {
    val input = "kotlin"

    val result = input.groupingBy {
        it
    }.eachCount()

    println(result)
}
```

### Q107. Find the sum of numbers

```kotlin
fun main() {
    val numbers = listOf(10, 20, 30, 40)

    println(numbers.sum())
}
```

### Q108. Find the second-highest number

```kotlin
fun main() {
    val numbers = listOf(10, 20, 30, 40, 40)

    val secondHighest = numbers
        .distinct()
        .sortedDescending()
        .getOrNull(1)

    println(secondHighest)
}
```

### Q109. Sort employees by salary

```kotlin
data class Employee(
    val name: String,
    val salary: Double
)

fun main() {
    val employees = listOf(
        Employee("Amit", 50000.0),
        Employee("Praveen", 70000.0),
        Employee("Rahul", 60000.0)
    )

    val result = employees.sortedByDescending {
        it.salary
    }

    result.forEach {
        println("${it.name}: ${it.salary}")
    }
}
```

### Q110. Convert a list into a map

```kotlin
data class Employee(
    val id: Int,
    val name: String
)

fun main() {
    val employees = listOf(
        Employee(101, "Amit"),
        Employee(102, "Praveen"),
        Employee(103, "Rahul")
    )

    val result = employees.associateBy {
        it.id
    }

    println(result)
}
```

### Q111. Find the first non-repeated character

```kotlin
fun main() {
    val input = "swiss"

    val result = input.firstOrNull { char ->
        input.count { it == char } == 1
    }

    println(result)
}
```

Output: `w`

### Q112. Remove null values from a list

```kotlin
fun main() {
    val names: List<String?> =
        listOf("Java", null, "Kotlin", null, "Spring")

    val result = names.filterNotNull()

    println(result)
}
```

### Q113. Find the common elements between two lists

```kotlin
fun main() {
    val list1 = listOf(1, 2, 3, 4)
    val list2 = listOf(3, 4, 5, 6)

    val result = list1.intersect(list2)

    println(result)
}
```

### Q114. Flatten a nested list

```kotlin
fun main() {
    val numbers = listOf(
        listOf(1, 2),
        listOf(3, 4),
        listOf(5, 6)
    )

    println(numbers.flatten())
}
```

### Q115. Find the employees whose salary is greater than 50,000

```kotlin
data class Employee(
    val name: String,
    val salary: Double
)

fun main() {
    val employees = listOf(
        Employee("Amit", 40000.0),
        Employee("Praveen", 70000.0),
        Employee("Rahul", 60000.0)
    )

    val result = employees.filter {
        it.salary > 50000
    }

    result.forEach {
        println(it.name)
    }
}
```

### 11\. Senior-Level Scenario-Based Questions

These questions test practical backend development knowledge rather than just syntax.

| No. | Interview question                                                    | What interviewer expects                               |
| --- | --------------------------------------------------------------------- | ------------------------------------------------------ |
| 1   | How do you prevent NullPointerException in Kotlin?                    | Null safety, safe calls, Elvis                         |
| 2   | How do you handle API failures?                                       | Exceptions, sealed responses                           |
| 3   | How do you execute multiple API calls concurrently?                   | Coroutines, async/await                                |
| 4   | How do you prevent coroutine leaks?                                   | Structured concurrency                                 |
| 5   | How do you handle database transactions?                              | Spring @Transactional                                  |
| 6   | How do you implement global exception handling?                       | @RestControllerAdvice                                  |
| 7   | How do you optimize collection processing?                            | Sequence, complexity                                   |
| 8   | How do you handle shared mutable state?                               | Mutex, atomic types, synchronization                   |
| 9   | How do you implement immutable DTOs?                                  | Data classes and val                                   |
| 10  | How do you implement retry mechanisms?                                | Retry policies, Resilience4j                           |
| 11  | How do you integrate Kotlin with Java services?                       | JVM interoperability                                   |
| 12  | How do you handle backward compatibility?                             | API contracts, versioning                              |
| 13  | How do you implement pagination?                                      | Spring Data Pageable                                   |
| 14  | How do you test suspending functions?                                 | kotlinx-coroutines-test                                |
| 15  | How do you handle transaction boundaries in coroutine-based services? | Thread/context propagation and transaction integration |

### 12\. Important Java vs Kotlin Code Comparison

Since you already know Java, this comparison will help you learn Kotlin faster.

Example: Creating an Employee

Java

```java
public class Employee {
    private final int id;
    private final String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

Kotlin

```kotlin
data class Employee(
    val id: Int,
    val name: String
)
```

Less boilerplate

Kotlin automatically generates several commonly needed methods.

Example: Filtering employees

Java:

```java
List<Employee> result = employees.stream()
    .filter(e -> e.getSalary() > 50000)
    .collect(Collectors.toList());
```

Kotlin:

```kotlin
val result = employees.filter {
    it.salary > 50000
}
```

### 13\. Recommended Study Plan

For your Java backend experience, I recommend spending 10 days learning Kotlin.

| Day | Topics                             | Practice               |
| --- | ---------------------------------- | ---------------------- |
| 1   | Variables, data types, functions   | 10 basic programs      |
| 2   | Classes, objects, constructors     | Employee management    |
| 3   | OOP, inheritance, interfaces       | Payment system         |
| 4   | Null safety, smart casting         | Nullable API responses |
| 5   | Collections, map, filter, reduce   | Java Stream conversion |
| 6   | Scope functions, lambdas           | Data transformation    |
| 7   | Generics, extension functions      | Generic repository     |
| 8   | Coroutines and dispatchers         | Concurrent API calls   |
| 9   | Java interoperability, Spring Boot | REST CRUD application  |
| 10  | Coding and interview revision      | Mock interview         |

### 14\. Practical Kotlin Projects for Your Resume

After completing the theory, build these projects.

![Kotlin CRUD Rest Api using Spring Boot, Hibernate, Postgres, Docker and Docker Compose - DEV Community](https://images.openai.com/static-rsc-4/D8MCBoaOK1ayIHgVbU_Fu8DRpmovOWp4tsEYRSgNZQ0NUsIEk0nzBN3xhBTGfme0wIgM3tud9qmgXajDMwGf8VwEBAd24Ofad3LJPaiCf9_WMtlkt1ChLB27WYb2bkdaTQ7AzIYBk2iVjFNXtsMyYoxuZdlx18kVgCIsNRWUGdcBc2x0EKbaWl6Xw815QFTr?purpose=fullsize)

1\. Employee Management Microservice

* Kotlin + Spring Boot

* Spring Data JPA

* MySQL

* REST APIs

* Validation and exception handling

![How banks can shape the next generation of digital wallets | G+D Spotlight](https://images.openai.com/static-rsc-4/gfsxkloVjsvjyE8EOb3UAoajOOmlbR1OW14fsmG_y34XX4I417xvlj1_Gspk6RaPq4Rg8896Yf2s-R4OXQyv51aZ23iePosSAgedvfQh5Hzy9Jw2rTG3o7wONv3kIHSPbjpS-4EaywDqitjiZc3f2whmRM9uqa7cRYGCqQ3EsxagJqq1fo4sGJru5Wcr8ott?purpose=fullsize)

2\. Digital Wallet Application

* Kotlin + Spring Boot

* Transaction management

* Idempotency

* Concurrent fund transfers

* JWT authentication

![Api Architecture Diagram Templates | Diagramming AI](https://images.openai.com/static-rsc-4/OX6MhYSlUMsJ7IzJHr4rKlETRHB81Ejb8PnzToQ-xouKYxT-jZMPIuxXrzEYPgU8B1L7A6Xt5ZIVHHr6MypAHilW7QzgffOZK1tHGCdm3NyvrNwTGymSasIpKIRjQVE82gaMvF1-T396z-BqPtrYboVGgKOJoQVOrkM6zlf3DwALo6DxOjU3ngE3lhxDoWk_?purpose=fullsize)

3\. Kotlin Microservices Application

* API Gateway

* Service discovery

* OpenFeign

* Kafka

* Resilience4j

* Docker

### How much of this guide should you master?

For a Senior Java Backend Developer interview:

* Must master: Kotlin basics, null safety, OOP, collections, scope functions, Java interoperability.

* Important: Coroutines, generics, extension functions, Spring Boot integration.

* Advanced: Coroutine cancellation, structured concurrency, variance, JVM annotations, performance.

My recommendation: Don't just memorize these 115 questions. Write the code, run it in IntelliJ, and understand why Kotlin behaves differently from Java.

I can also turn this into a complete PR-wise Kotlin Practical Learning repository, with `PR-001` to `PR-015`, runnable code, detailed comments, interview questions, and Git commit descriptions.
