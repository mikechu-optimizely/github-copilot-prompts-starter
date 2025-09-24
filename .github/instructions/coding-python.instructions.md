---
applyTo: '**/*.py'
---

# Python Coding Instructions

## Language-Specific Rules
- Never use `print()` for logging. Use the `logging` module with appropriate levels (`debug`, `info`, `warning`, `error`)
- Use type hints for function parameters and return values

## Python Specific Rules
- Follow PEP 8 style guidelines
- Use Python 3.8+ features and syntax
- Prefer f-strings for string formatting
- Use list/dict comprehensions when they improve readability
- Implement proper exception handling with specific exception types
- Use context managers (`with` statements) for resource management
- Follow the principle of "Pythonic" code (readable, simple, explicit)
- Use virtual environments for dependency management
- Include proper type hints using the `typing` module
- Use dataclasses or Pydantic models for structured data
- Implement proper logging with the `logging` module
## Test-Driven Development and Testing
- Use pytest for testing with proper fixture structure and test discovery
- **Test Naming**: Use descriptive function names following the pattern `test_function_scenario_expected_result`
- **Python-Specific AAA**: Structure tests with clear sections, using comments if needed for Arrange-Act-Assert
- Use pytest fixtures for test setup and teardown
- Use `pytest.mark.parametrize` for testing multiple scenarios with the same logic
- Use `unittest.mock` or `pytest-mock` for mocking in tests only
- Write doctests for simple examples in docstrings when they add value
- Use `pytest.raises` for testing exceptions and error conditions
- Use `pytest.mark` for categorizing tests (unit, integration, slow, etc.)
- Follow naming conventions: snake_case for functions/variables, PascalCase for classes
- Use docstrings in Google or NumPy format
- Prefer composition over inheritance
- Use `pathlib` for file system operations instead of `os.path`
