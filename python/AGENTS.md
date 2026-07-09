# Python Code Quality Guidelines

> **Language-specific conventions implementing the Shape of the System tenets.**
> The constitution at `../AGENTS.md` takes precedence. When a convention here conflicts with a tenet, the tenet wins.
> These rules layer on top of the Shape constitution; they do not replace it.

---

## Core Principles

Write clear, correct, well-structured code first. Use performant patterns and appropriate data structures by default. Known antipatterns should be fixed on sight (Tenet XVII). But profile before micro-optimising; every optimisation spends clarity, and the cold 95% of the codebase should stay legible because that's where the next bug hides (Tenet XXI).

Prefer well-tested, low-overhead libraries over hand-rolled equivalents when they reduce code surface without pulling in heavy dependency chains. A library that eliminates a hundred lines of bespoke logic is usually the simpler choice (Tenet XXI). A library that drags in a framework for one function call is not.

## Precedence

The [Shape of the System](../AGENTS.md) constitution governs _how_ you reason about correctness, structure, boundaries, and error handling. This file governs _which_ Python-specific tools and conventions to use. When in tension — for instance, between "use the simplest approach" (Tenet XXI) and a tool mandate below — the tenet resolves the call. Err on the side of clarity and correctness.

---

## Preferred Tools

- Use `uv` for Python package management and to create a `.venv` if it is not present.
- Ensure `ipykernel` and `ipywidgets` are installed in `.venv` for Jupyter Notebook compatibility. These should not be in package requirements.
- When reporting errors to the console, use `logger.error` instead of `print`.
- If the project involves the creation of images (e.g. PNG/WEBP), you have permission to use the Read tool to verify the rendered images fit the user and application requirements.
- For data science:
  - Prefer `polars` over `pandas` for data frame manipulation. Fall back to `pandas` only when a required dependency or ecosystem constraint demands it.
  - If a `polars` dataframe will be printed, do not simultaneously print the number of entries or the schema — it is redundant.
  - Do not ingest more than 10 rows of a data frame at a time for analysis. Work on representative subsets to stay within memory context.
- For creating databases:
  - Normalise by default; denormalise only when explicitly prompted or when profiling proves it necessary (Tenet XIV: one source of truth; derive the rest).
  - Always use the most appropriate datatype, such as `DATETIME/TIMESTAMP` for datetime-related fields.
  - Use `ARRAY` datatypes for nested fields. Do not collapse structured data into `TEXT/STRING`.
- In Jupyter Notebooks, DataFrame objects within conditional blocks should be explicitly `print()`ed — they will not render automatically.

## Code Style and Formatting

- Use meaningful, descriptive variable and function names that reveal intent, not just label type (Tenet XXII).
- Follow PEP 8 style guidelines.
- Use 4 spaces for indentation (never tabs).
- Do not use emoji or unicode that emulates emoji (e.g. ✓, ✗). The only exception is when testing the impact of multibyte characters.
- Use `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_CASE` for constants.
- Limit line length to 88 characters (`ruff` formatter standard).
- Avoid redundant comments that restate what the code already says clearly. A comment should explain _why_, not _what_ — the code already says what. A misleading comment is worse than none (Tenet XXII).
- Avoid comments that leak the original user prompt or describe what the file contains; the code and its names should carry that.
- Use idiomatic conventions and pythonic patterns in Python where appropriate.

## Documentation

- Include docstrings for all public functions, classes, and methods.
- Document function parameters, return values, and exceptions raised.
- Keep comments up-to-date with code changes; a stale comment is a lie (Tenet XIV).
- Include examples in docstrings for complex functions.

Example docstring:

```python
def calculate_total(items: list[dict], tax_rate: float = 0.0) -> float:
    """Calculate the total cost of items including tax.

    Args:
        items: List of item dictionaries with 'price' keys
        tax_rate: Tax rate as decimal (e.g., 0.08 for 8%)

    Returns:
        Total cost including tax

    Raises:
        ValueError: If items is empty or tax_rate is negative
    """
```

## Type Hints

- Use type hints for all function signatures (parameters and return values). This is the dynamic-language implementation of Tenet III: make the expected shape visible at the boundary.
- Avoid `Any` type unless genuinely necessary. Every `Any` is a place where the type system can't carry the invariant.
- Run `mypy` and resolve all type errors.
- Use `Optional[T]` or `T | None` for nullable types.
- Consider `NewType` or `TypeAlias` to give semantic meaning to primitive types — `UserId = NewType("UserId", str)` carries more than `str` (Tenet XXII).

## Error Handling

- Never silently swallow exceptions — a swallowed error is a wrong state that has learned to hide (Tenet XIII).
- Never use bare `except:` clauses. Catch specific exceptions.
- Use context managers (`with` statements) for resource cleanup — release what you acquire, on every exit path (Tenet VII).
- Provide meaningful error messages that help the next person (or your future self at 2am) understand what went wrong.
- Let failures propagate visibly. In scripts, use `set -euo pipefail` equivalent patterns so a failed step halts the chain rather than corrupting downstream state.

## Function Design

- Keep functions focused on a single responsibility. A function that does one thing is easier to verify correct by looking only at it (Tenet I).
- Never use mutable objects (lists, dicts) as default argument values — this is invisible shared state, a tax on the reader (Tenet I, II).
- Limit function parameters to 5 or fewer. Beyond that, consider a configuration dataclass.
- Return early to reduce nesting depth. Deeply nested conditionals scatter the logic across the reader's mental stack.

## Class Design

- Keep classes focused on a single responsibility.
- Keep `__init__` simple; avoid complex logic in constructors — a flag set in a constructor is action-at-a-distance (Tenet I).
- Use dataclasses for simple data containers. They make the data flow explicit (Tenet II).
- Prefer composition over inheritance. Inheritance couples the reader to a hierarchy they must reconstruct; composition keeps each piece independently verifiable.
- Avoid creating additional class methods if they are not necessary. Subtraction is progress (Tenet XXI).
- Use `@property` for computed attributes — a derived view, not a second source of truth (Tenet XIV).

## Imports and Dependencies

- Avoid wildcard imports (`from module import *`) — they make the data flow implicit and the reader can't trace where a name came from (Tenet I, II).
- Document dependencies in `pyproject.toml`.
- Use `uv` for fast package management and dependency resolution.
- Organize imports: standard library, third-party, local imports.
- Use `ruff` to automate import formatting.

## Testing

- Write unit tests for all new functions and classes. The test is the executable form of the invariant — it re-runs the rule for everyone, forever (Tenet XXIV).
- Mock external dependencies (APIs, databases, file systems) to keep tests deterministic and independent of ambient state (Tenet II).
- Use pytest as the testing framework.
- Never run tests you generate without first saving them as their own discrete file — a test you can't re-run is not a test (Tenet XXIV).
- Never delete files created as part of testing.
- Ensure the folder used for test outputs is present in `.gitignore`.
- Follow the Arrange-Act-Assert pattern.
- Do not commit commented-out tests — delete dead code rather than museum it (Tenet XXI).
- Test the contract, not the internals, or the tests become a tax that punishes refactoring (Tenet XXIV).

## Python Best Practices

- Never use mutable default arguments.
- Use context managers (`with` statement) for file/resource management (Tenet VII).
- Use `is` for comparing with `None`, `True`, `False`.
- Use f-strings for string formatting.
- Use list comprehensions and generator expressions where they improve clarity.
- Use `enumerate()` instead of manual counter variables.
- Prefer standard library solutions over dependencies. Reach for a third-party library when it materially reduces code surface or is the ecosystem standard (Tenet XXI: pay for the tier when the problem bills you).

## Benchmarking and Optimization

- Measure before optimising. Profile the running system — your intuition about where the time goes is usually wrong on cold paths (Tenet XVII).
- Never run benchmarks in parallel — competing for resources invalidates the results.
- Never manipulate benchmarks themselves to satisfy performance constraints. The measurement exists to reveal truth, not to be gamed.
- If benchmarking against another library, ensure apples-to-apples comparisons.
- Ensure benchmark tests are independent. If tests are dependent due to a feature (e.g. caching), ensure the feature is disabled.
- Known antipatterns — N+1 queries, per-row loops over vectorisable operations — fix on sight without a profiler. These are correctness bugs, not tuning questions (Tenet XVII).

## Security

- Never store secrets, API keys, or passwords in code. Store them in `.env`.
  - Ensure `.env` is always declared in `.gitignore`.
  - Never print or log URLs to console if they contain an API key. Never log the secret (Tenet XVIII).
- Use environment variables for sensitive configuration.
- Never log sensitive information (passwords, tokens, PII).

## Version Control

- Write clear, descriptive commit messages that reveal the _why_, not just the _what_ (Tenet XXII).
- Never commit commented-out code; delete it. The dead branch you leave behind is the one that springs back in an incident (Tenet XXI).
- Never commit debug print statements or breakpoints.
- Never commit credentials or sensitive data.

## Tools

- Use `ruff` for code formatting and linting.
- Use `mypy` for static type checking.
- Use `uv` for package management (faster alternative to pip).
- Use `pytest` for testing.

## Before Committing

- [ ] All tests pass
- [ ] Type checking passes (`mypy`)
- [ ] Code formatter and linter pass (`ruff`)
- [ ] All functions have docstrings and type hints
- [ ] No commented-out code or debug statements
- [ ] No hardcoded credentials

---

**Through-line:** The Shape constitution at `../AGENTS.md` governs correctness and structure. This file governs Python-specific conventions. When they pull in different directions — write code that is clear and correct first. The right thing should be easy and the wrong thing hard to even express.
