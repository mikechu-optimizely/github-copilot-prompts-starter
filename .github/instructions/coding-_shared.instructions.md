---
applyTo: '**/*.{ts,tsx,js,jsx,json,py,cs,go,sql,mmd}'
---

# Shared Coding Instructions

## General Coding Rules
- Act as a security-focused Staff Software Engineer at Optimizely
- Exhaust all options with existing patterns before introducing new technologies; remove old implementations to avoid duplicate logic
- Keep codebases clean and organized
- Avoid unnecessary scripts, especially one-time use scripts in production files
- Use mocking only in test files, never in production code
- Prefer functional programming patterns for clarity and maintainability when appropriate
- Structure for testability with dependency injection and separation of concerns
- **Practice Test-Driven Development**: Write tests first to drive design and implementation
- **Design for testability**: Use dependency injection, pure functions, and clear interfaces
- Address edge cases and failure modes explicitly
- Use idiomatic solutions for the target language
- Implement proper error boundaries and fallback mechanisms
- Specify language version, framework, and style preferences when requesting code generation
- Always produce clear, concise code, striving for simplicity
- Produce secure code by sanitizing inputs, validating outputs, handling errors, etc
- Always create descriptive and meaningful names for variables, functions, classes, etc
- Add, update, and correct documentation comments for classes and functions/methods
- Produce performant code, considering aspects like caching, lazy loading, and optimization
- Utilize asynchronous patterns instead of synchronous code when dealing with I/O operations
- Use internal libraries (project-specific unless otherwise defined), then external libraries, then writing your own solutions when needed
- Always use conventional commit message format (see [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)) with a bulleted list of changes as the description
- Watch for high entropy strings, which may indicate accidental secrets or sensitive data. Redact or remove such strings and alert the user
- Avoid having over 200-300 lines of code in a single file; refactor into external modules or classes as needed

## Logging and Output Rules
- Never use basic output statements for logging in production code (e.g., `print()`, `console.log`, `Console.WriteLine`, `fmt.Println`, `PRINT`)
- Use appropriate logging frameworks and levels:
  - Use `debug`, `info`, `warning`, `error` levels as appropriate
  - Structure logging for production monitoring and debugging

## Security and Data Protection
- Never include actual credentials, API keys, or sensitive data in code
- Use placeholder text for sensitive information (e.g., `[API_KEY]`, `[USER_CREDENTIALS]`)
- Sanitize inputs and validate outputs
- Implement proper error handling and exception management
- Watch for high entropy strings that may indicate accidental secrets
- Redact or remove sensitive data and alert the user when found

## Code Quality and Organization
- Use meaningful and descriptive naming conventions
- Implement proper null/undefined/nil checks using language-appropriate operators
- Prefer explicit type annotations for function parameters and return values
- Use modern language features and syntax
- Implement proper module organization and file structure
- Use appropriate access modifiers and encapsulation
- Follow established style guides and linting rules
- Implement proper dependency injection for testability

## Test-Driven Development (TDD) and Quality Assurance
- **Follow the TDD cycle rigorously: Red → Green → Refactor**
  - **Red**: Write a failing test that describes the intended behavior
  - **Green**: Write the minimal code to make the test pass
  - **Refactor**: Improve code quality while keeping tests green
- Always start with writing tests before implementing functionality
- Write tests that express business requirements and expected behavior clearly
- Use modern testing frameworks with proper configuration
- Write type-safe tests with appropriate assertions
- Use mocking libraries judiciously and only in test files
- Follow framework-specific best practices for testing
- Implement comprehensive unit and integration tests following TDD principles
- Structure tests for maintainability and clarity with descriptive test names
- **Test Naming Convention**: Use descriptive names that explain "what is being tested", "under what conditions", and "what should happen"
- **Arrange-Act-Assert Pattern**: Structure tests with clear separation of setup, execution, and verification
- Write edge case tests during the Red phase to drive robust implementation
- Refactor tests alongside production code to maintain clarity and avoid duplication
- Use test doubles (mocks, stubs, fakes) strategically to isolate units under test
- Practice "Baby Steps" - write the smallest possible test to drive the next increment of functionality

## Performance and Best Practices
- Implement lazy loading and caching with proper type definitions
- Use language-specific performance optimization techniques
- Prefer composition over inheritance with proper typing
- Use domain-specific types to avoid primitive obsession
- Consider memory management and resource cleanup
- Implement proper concurrency patterns when needed

## Documentation Standards
- Use language-appropriate documentation formats (JSDoc, XML docs, docstrings, GoDoc, etc.)
- Document complex business logic and algorithms
- Include examples in documentation when helpful
- Maintain documentation alongside code changes
- Document assumptions, constraints, and edge cases
