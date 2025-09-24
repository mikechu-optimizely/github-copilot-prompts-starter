---
applyTo: '**/*.go'
---

# Golang Coding Instructions

## Language-Specific Rules
- Never use `fmt.Println` for logging. Use structured logging libraries like `log` or `zap` as appropriate
- Prefer idiomatic Go patterns for clarity and maintainability
- Add, update, and correct comments for functions, methods, and structs using GoDoc conventions
- Utilize goroutines and channels for concurrency when appropriate

## Type System and Safety
- Use strict Go conventions for type safety
- Avoid using `interface{}` unless absolutely necessary; prefer concrete types
- Use proper Go types and define custom types when needed
- Implement proper nil checks and error handling
- Use type assertions and type switches judiciously for runtime type safety
- Leverage Go's built-in types and standard library for common operations
- Use `const` and `var` for defining constants and variables appropriately
- Implement proper generic types for reusable components and functions (Go 1.18+)

## Modern Go Features
- Use Go modules for dependency management
- Implement context (`context.Context`) for managing request lifecycles
- Use `defer` for cleanup operations
- Prefer `sync` package for concurrency primitives
- Use `errors` package for error wrapping and handling (Go 1.13+)

## Code Organization
- Prefer `const` and `var` over hardcoded values
- Use functions and methods for modularity and reusability
- Use Go's `struct` and `interface` for object-oriented patterns
- Implement proper error handling with `if err != nil` checks
- Use modern Go features (slices, maps, channels)
- Prefer immutable data patterns when possible
- Use proper package imports with explicit paths

## Testing and Quality with TDD
- Use Go's built-in testing framework (`testing`) with proper test cases
- Write type-safe tests with proper assertions
- Use mocking libraries like `gomock` or `testify` judiciously
- Follow Go best practices for structuring tests (table-driven tests, benchmarks)
- Implement proper error boundaries with Go error types
- **Test Naming**: Use descriptive function names following the pattern `TestFunctionName_Scenario_ExpectedBehavior`
- **Table-Driven Tests**: Use Go's idiomatic table-driven test pattern for testing multiple scenarios
- Use `t.Run()` for subtests to provide better test organization and parallel execution
- Use `testify/assert` or `testify/require` for more expressive assertions
- Test error conditions explicitly using Go's multiple return value pattern
- Use `testing.T.Helper()` in test helper functions to improve error reporting

## Performance and Best Practices
- Use `sync.Pool` for object reuse when appropriate
- Implement lazy loading with proper type definitions
- Use Go's profiling tools (`pprof`) for performance analysis
- Prefer composition over inheritance with proper typing
- Use Go's `time` package for handling time-based operations