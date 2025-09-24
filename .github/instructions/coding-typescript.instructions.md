---
applyTo: '**/*.{ts,tsx}'
---

# TypeScript Coding Instructions

## Language-Specific Rules
- Never use `console.log`. Use `console.debug`, `console.info`, `console.warn`, or `console.error` as appropriate
- Add, update, and correct JSDoc for classes and functions/methods

## Type System and Safety
- Use strict TypeScript configuration (`strict: true` in tsconfig.json)
- Avoid `any` type; use `unknown` when type is truly unknown
- Use proper TypeScript types and interfaces; define custom types when needed
- `type` is preferred for defining types, while `interface` is preferred for defining object shapes
- Implement proper null/undefined checks with optional chaining (`?.`) and nullish coalescing (`??`)
- Use type guards and discriminated unions for runtime type safety
- Leverage utility types (`Partial<T>`, `Pick<T>`, `Omit<T>`, etc.) for type transformations
- Use `const assertions` for immutable data structures
- Implement proper generic types for reusable components and functions

## Modern TypeScript Features
- Use template literal types for string manipulation at type level
- Implement mapped types for type transformations
- Use conditional types for complex type logic when appropriate
- Use numeric separators for readability in large numbers (e.g., `1_000_000`)

## Code Organization
- Prefer `const` and `let` over `var`
- Use arrow functions for callbacks and functional programming patterns
- Use template literals instead of string concatenation
- Implement proper error handling with try/catch blocks for async operations
- Use modern ES6+ features (destructuring, spread operator, modules)
- Prefer immutable data patterns when possible
- Use proper module imports/exports with explicit types

## Testing and Quality with TDD
- Use modern testing frameworks (Vitest, inbuilt Deno) with proper TypeScript configuration
- Write type-safe tests with proper type assertions
- Use `@types/` packages for third-party library types
- Follow React best practices when applicable (hooks, functional components, proper state management)
- Implement proper error boundaries with TypeScript error types
- **Test Naming**: Use descriptive test names following the pattern `should [expected behavior] when [condition]`
- **TypeScript-Specific AAA**: Structure tests with clear sections using describe/it blocks for Arrange-Act-Assert
- Use `describe` blocks to group related tests and provide context
- Use `it` or `test` for individual test cases with descriptive names
- Use proper TypeScript types in test assertions and mock objects
- Use `vi.mock()` (Vitest) or `jest.mock()` for mocking modules and dependencies in tests only
- Test async functions properly using `async/await` in test functions

## Performance and Best Practices
- Use type-only imports (`import type`) when importing only types
- Implement lazy loading with proper type definitions
- Use declaration merging judiciously and document when used
- Prefer composition over inheritance with proper typing
- Use branded types for domain-specific primitive types when needed
