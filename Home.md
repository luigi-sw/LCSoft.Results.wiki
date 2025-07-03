# 🧩 Result Pattern – Overview

Welcome to the Result Pattern documentation. This pattern helps you write explicit, expressive, and reliable code for handling success/failure flows without relying on exceptions or null checks.

## 📌 What is the Result Pattern?

The Result Pattern is a design pattern used to represent the outcome of an operation. It encapsulates both success values and failure states, usually without throwing exceptions.

At its core, the pattern looks like this:

```csharp
public class Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public string? Error { get; }
}
```
This allows developers to handle outcomes with predictability and clarity.

## ✅ When Should You Use the Result Pattern?

| Use Case                                  | Why It's a Good Fit                                 |
|-------------------------------------------|-----------------------------------------------------|
| Replacing exception-based flow            | Avoids control flow via `try`/`catch`               |
| Validations, parsing, or remote calls     | These often fail and need graceful handling         |
| Functional-style chaining                 | Enables pipelines via `.Bind()` or `.Map()`         |
| Domain-driven design (DDD) and CQRS       | Encapsulates decisions and feedback from actions    |
| Fluent error handling and fallback logic  | Supports `.Match()`, `.OnSuccess()`, etc.           |

## 💡 Benefits of the Result Pattern
* Predictable Control Flow
  You know when something failed — no surprises from uncaught exceptions.
* Improved Readability
  Clear branching between success and failure logic.
* Encapsulation of Errors
  Carry error messages, codes, or types in a structured way.
* Composable Operations
  Chain together dependent operations with .Bind() or .Map().

## 📦 Typical Structure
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

## 🔁 Functional Usage (Fluent APIs)
The pattern supports functional composition:

```csharp
result
    .OnSuccess(val => Console.WriteLine(val))
    .OnFailure(() => Log.Error("Operation failed"))
    .Match(
        success => $"Hello {success.Name}",
        ()     => "Could not get name"
    );
```

## 🧠 Theoretical Background
This pattern comes from functional programming concepts like:

* Monads (Result<T> is similar to Option, Either, etc.)
* Railway-Oriented Programming: Each function either succeeds or fails and feeds into the next.
* Explicit Error Handling: Prefers returning structured types over throwing exceptions.

## ⚠️ Exceptions vs. Result


| Use When...                                | Use...          |
|--------------------------------------------|-----------------|
| Failures are rare and unexpected           | Exceptions      |
| Failures are expected (e.g., validation)   | Result pattern  |

## 🔗 See Also
* Map<TDest>()
* Bind()
* OnSuccess() / OnFailure()
* Result vs Exceptions