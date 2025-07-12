# Result Pattern – Overview

Welcome to the Result Pattern documentation. This pattern helps you write explicit, expressive, and reliable code for handling success/failure flows without relying on exceptions or null checks.

## What is the Result Pattern?

The Result Pattern is a programming design pattern used to handle operations that can either succeed or fail, providing a more explicit and type-safe alternative to throwing exceptions or returning null values.
At its core, the pattern looks like this:

### Core Concept

Instead of using exceptions or special return values to indicate failure, the Result Pattern wraps the outcome of an operation in a container type that explicitly represents either success or failure. This makes error handling more predictable and forces developers to consciously handle both scenarios.

### Basic Structure
A Result type typically has two variants:

- Success/Ok: Contains the successful result value
- Failure/Error: Contains error information

### Implementation Examples
```csharp
public class Result
{
    public bool IsSuccess { get; }
    public string? Error { get; }
}
```
```csharp
public class Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public string? Error { get; }
}
```
```csharp
public class Result<T, E>
{
    public bool IsSuccess { get; }
    public T Value { get; }
    public E Error { get; }
    
    private Result(T value, E error, bool isSuccess)
    {
        Value = value;
        Error = error;
        IsSuccess = isSuccess;
    }
    
    public static Result<T, E> Success(T value) => new Result<T, E>(value, default(E), true);
    public static Result<T, E> Failure(E error) => new Result<T, E>(default(T), error, false);
}
```
This allows developers to handle outcomes with predictability and clarity.

## When Should You Use the Result Pattern?

The Result Pattern is particularly valuable in scenarios where failures are expected and recoverable, such as file I/O operations, network requests, parsing user input, or any operation that depends on external resources. It provides a middle ground between the unpredictability of exceptions and the ambiguity of null returns, making error handling both explicit and composable.

| Use Case                                  | Why It's a Good Fit                                 |
|-------------------------------------------|-----------------------------------------------------|
| Replacing exception-based flow            | Avoids control flow via `try`/`catch`               |
| Validations, parsing, or remote calls     | These often fail and need graceful handling         |
| Functional-style chaining                 | Enables pipelines via `.Bind()` or `.Map()`         |
| Domain-driven design (DDD) and CQRS       | Encapsulates decisions and feedback from actions    |
| Fluent error handling and fallback logic  | Supports `.Match()`, `.OnSuccess()`, etc.           |

## Benefits of the Result Pattern

* Explicit Error Handling
  The type system forces you to handle both success and failure cases, making errors visible in the function signature.
* No Hidden Exceptions
  Unlike exceptions that can be thrown from anywhere, Result types make potential failures explicit and compile-time checkable.
* Composability
  Results can be chained together using methods like .Map(), .FlatMap(), or .Bind(), allowing you to build complex operations while maintaining error handling.
* Better Testing
  It's easier to test both success and failure paths when they're explicitly modeled in the type system.
* Predictable Control Flow
  You know when something failed — no surprises from uncaught exceptions.
* Improved Readability
  Clear branching between success and failure logic.
* Encapsulation of Errors
  Carry error messages, codes, or types in a structured way.

## Common Usage Patterns

* Railway-Oriented Programming
  Chaining operations where each step can fail, automatically short-circuiting on the first error.
* Validation
  Collecting multiple validation errors before deciding whether an operation should proceed.
* Resource Management
  Handling operations that might fail due to resource constraints or external dependencies.

## Typical Structure
```csharp
var result = DoSomething();

if (result.IsSuccess)
{
    var value = result.Value;
    // proceed with value
}
else
{
    Console.WriteLine(result.Error);
    // handle error
}
```

## Theoretical Background

Read more: [Theoretical Background of the Result Pattern](https://github.com/luigi-sw/LCSoft.Results/wiki/Theoretical-Background-of-the-Result-Pattern)

## Exceptions vs. Result

Read more: [Exceptions vs Result Pattern](https://github.com/luigi-sw/LCSoft.Results/wiki/Exceptions-vs-Result-Pattern)

| Use When...                                | Use...          |
|--------------------------------------------|-----------------|
| Failures are rare and unexpected           | Exceptions      |
| Failures are expected (e.g., validation)   | Result pattern  |

## See Also
* [Theoretical Background of the Result Pattern](https://github.com/luigi-sw/LCSoft.Results/wiki/Theoretical-Background-of-the-Result-Pattern)
* [Exceptions vs Result Pattern](https://github.com/luigi-sw/LCSoft.Results/wiki/Exceptions-vs-Result-Pattern)