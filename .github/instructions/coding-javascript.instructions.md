---
applyTo: '**/*.{js,jsx,json}'
---

# JavaScript Coding Instructions

## Language-Specific Rules
- Never use `console.log`. Use `console.debug`, `console.info`, `console.warn`, or `console.error` as appropriate
- `var` can be use when the script is clearly for Google Analytics only

## Modern JavaScript Features
- Prefer `const` and `let` over `var`
- Use arrow functions for callbacks and functional programming patterns
- Use template literals instead of string concatenation
- Use modern ES6+ features (destructuring, spread operator, modules)
- Prefer immutable data patterns when possible
- Use proper module imports/exports
- Use numeric separators for readability in large numbers (e.g., `1_000_000`)

## Error Handling and Safety
- Implement proper error handling with try/catch blocks for async operations
- Implement proper null/undefined checks
- Use optional chaining (`?.`) and nullish coalescing (`??`) operators
- Validate inputs and sanitize outputs

## Testing and Quality with TDD
- Use modern testing frameworks (Jest, Vitest) with proper test structure
- Write comprehensive unit and integration tests following TDD principles
- Use proper mocking strategies in test files only
- **Test Naming**: Use descriptive test names following the pattern `should [expected behavior] when [condition]`
- **JavaScript-Specific AAA**: Structure tests with clear sections using describe/it blocks for Arrange-Act-Assert
- Use `describe` blocks to group related tests and provide context
- Use `it` or `test` for individual test cases with descriptive names
- Use `jest.mock()` or equivalent for mocking modules and dependencies in tests only
- Test async functions properly using `async/await` in test functions

## Framework Specific
- Follow React best practices when applicable (hooks, functional components, proper state management)
- Use JSDoc comments for type documentation in plain JavaScript projects
