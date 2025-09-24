---
applyTo: '**/*.cs'
---

# C# Coding Instructions

## Language-Specific Rules
- Never use `Console.WriteLine`. Use `ILogger` with appropriate log levels (`LogDebug`, `LogInformation`, `LogWarning`, `LogError`)
- Prefer functional programming patterns (LINQ, immutability) for clarity and maintainability when appropriate
- Add, update, and correct XML documentation comments for classes and methods
- Utilize asynchronous programming (`async`/`await`) instead of synchronous code unless explicitly requested or existing patterns dictate otherwise

## Type System and Safety
- Use strict compiler settings (enable nullable reference types, warnings as errors)
- Avoid `object` and `dynamic` types; use `object?` or generics when type is truly unknown
- Use proper C# types and interfaces; define custom types when needed
- Use `record` for immutable data structures, `class` for reference types, and `struct` for value types
- Implement proper null/undefined checks with null-conditional (`?.`) and null-coalescing (`??`) operators
- Use type patterns and type guards for runtime type safety
- Leverage built-in types (`Nullable<T>`, `Tuple<T1,T2>`, etc.) for type transformations
- Use `readonly` and `const` for immutable data
- Implement proper generic types for reusable components and functions

## Modern C# Features
- Use interpolated strings (`$"..."`) instead of string concatenation
- Implement pattern matching for type and value checks
- Use records, tuples, and deconstruction for data modeling
- Use numeric separators for readability in large numbers (e.g., `1_000_000`)
- Use target-typed new expressions and other C# 9+ features where appropriate

## Code Organization
- Prefer `var` for local variables when the type is obvious, otherwise use explicit types
- Use expression-bodied members and local functions for clarity
- Use modern C# features (LINQ, async streams, etc.)
- Prefer immutable data patterns when possible
- Use proper namespace organization and file structure
- Use explicit access modifiers (`public`, `private`, `internal`, `protected`)
- Use dependency injection for services and configuration

## Testing and Quality with TDD
- Use modern testing frameworks (xUnit, NUnit, MSTest) with proper configuration
- Write type-safe tests with proper assertions using FluentAssertions or built-in Assert methods
- Use Moq, NSubstitute, or similar libraries for mocking in tests only
- Follow UI framework best practices when applicable (MVVM for WPF, components for Blazor)
- Implement proper error boundaries and exception handling
- **Test Naming**: Use descriptive method names following the pattern `MethodName_Scenario_ExpectedBehavior`
- **C#-Specific AAA**: Structure tests with clear sections using comments or empty lines for Arrange-Act-Assert
- Write parameterized tests using `[Theory]` and `[InlineData]` for testing multiple scenarios
- Use `async Task` for testing asynchronous methods with proper assertions

## Performance and Best Practices
- Use `Span<T>`, `Memory<T>`, and value types for performance-critical code
- Implement lazy loading and caching with proper type definitions
- Use partial classes and methods judiciously and document when used
- Prefer composition over inheritance with proper typing
- Use domain-specific types (e.g., value objects) for primitive obsession
