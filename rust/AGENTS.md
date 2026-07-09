# Rust Code Quality Guidelines

> **Language-specific conventions implementing the Shape of the System tenets.**
> The constitution at `../AGENTS.md` takes precedence. When a convention here conflicts with a tenet, the tenet wins.
> These rules layer on top of the Shape constitution; they do not replace it.

---

## Core Principles

Write clear, correct, well-structured code first. Rust's type system already carries many invariants at compile time — lean into it (Tenet III). Use performant patterns and appropriate data structures by default. Known antipatterns must be fixed on sight (Tenet XVII). But profile before micro-optimising; every optimisation spends clarity, and the cold 95% should stay legible because that's where the next bug hides (Tenet XXI).

Prefer well-tested, low-overhead crates over hand-rolled equivalents when they reduce code surface without pulling in heavy dependency chains. A crate that eliminates a hundred lines of bespoke logic is usually the simpler choice (Tenet XXI). A crate that drags in a framework for one function call is not.

Assume the reader is a well-rounded developer, but a Rust novice. Include additional code comments around Rust-specific nuances that a developer coming from another language may not recognise — especially ownership, lifetimes, and the borrow checker. This is Tenet I in practice: make the code verifiable by someone who doesn't hold the whole language model in their head.

## Precedence

The [Shape of the System](../AGENTS.md) constitution governs _how_ you reason about correctness, structure, boundaries, and error handling. This file governs _which_ Rust-specific tools and conventions to use. When in tension — for instance, between "write the simplest thing" (Tenet XXI) and a tool mandate below — the tenet resolves the call. Err on the side of clarity and correctness.

---

## Preferred Tools

- Use `cargo` for project management, building, and dependency management.
- Use `indicatif` to track long-running operations with progress bars. The message should be contextually sensitive.
- Use `serde` with `serde_json` for JSON serialization/deserialization.
- USe `dioxus` for full-stack web applications.
- Use `ratatui` and `crossterm` for terminal applications/TUIs.
  - Include logical and intuitive mouse controls for all TUIs.
  - Always account for interface scrolling offsets when calculating click locations.
- Use `axum` for creating any web servers or HTTP APIs.
  - Keep request handlers async, returning `Result<Response, AppError>` to centralize error handling — make failure visible and impossible to swallow (Tenet XIII).
  - Use layered extractors and shared state structs instead of global mutable data (Tenet I, II).
  - Add `tower` middleware (timeouts, tracing, compression) for observability and resilience. Every cross-boundary wait needs a deadline (Tenet VI).
  - Offload CPU-bound work to `tokio::task::spawn_blocking` or background services to keep the responsive path free (Tenet V).
- When reporting errors to the console, use `tracing::error!` or `log::error!` instead of `println!`.
- If the project involves the creation of images (e.g. PNG/WEBP), you have permission to use the Read tool to verify the rendered images fit the user and application requirements.
- If designing applications with a web-based front end interface (e.g. compiling to WASM or using `dioxus`):
  - All deep computation must occur within Rust processes (i.e. the WASM binary or the `dioxus` app Rust process). Never use JavaScript for deep computation.
  - The front-end must use Pico or Tailwind CSS and vanilla JavaScript. Never use jQuery or any component-based frameworks such as React.
  - The front-end should prioritize speed and common HID guidelines.
  - The app should use adaptive light/dark themes by default, with a toggle to switch the themes.
  - The typography/theming of the application must be modern and unique, similar to that of popular single-page web/mobile applications. Always add an appropriate font for headers and body text. You may reference fonts from Google Fonts or dioxus/shadcn for UI components.
  - Never use the Pico CSS defaults as-is: a separate CSS/SCSS file is encouraged. The design must logically complement the semantics of the application use case.
  - Always rebuild the WASM binary if any underlying Rust code that affects it is touched.
- For data processing:
  - Prefer `polars` over other data frame libraries for tabular data manipulation.
  - Do not ingest more than 10 rows of a data frame at a time for analysis. Work on representative subsets to stay within memory context.
- If using Python to implement Rust code using PyO3/`maturin`:
  - Rebuild the Python package with `maturin` after finishing all Rust code changes.
  - Always use `uv` for Python package management and to create a `.venv` if it is not present. Never use the base system Python installation.
  - Ensure `.venv` is added to `.gitignore`.
  - Ensure `ipykernel` and `ipywidgets` are installed in `.venv` for Jupyter Notebook compatibility. These should not be in package requirements.
  - Keep functions focused on a single responsibility (Tenet I).
  - Never use mutable objects (lists, dicts) as default argument values (Tenet I, II).
  - Limit function parameters to 5 or fewer.
  - Return early to reduce nesting.
  - Use type hints for all function signatures (Tenet III).
  - Avoid `Any` type unless absolutely necessary.
  - Run `mypy` and resolve all type errors.
  - Use `Optional[T]` or `T | None` for nullable types.

## Code Style and Formatting

- Use meaningful, descriptive variable and function names that reveal intent, not just label type (Tenet XXII).
- Follow Rust API Guidelines and idiomatic Rust conventions. Use 4 spaces for indentation (never tabs).
- Do not use emoji or unicode that emulates emoji (e.g. ✓, ✗). The only exception is when testing the impact of multibyte characters.
- Use `snake_case` for functions/variables/modules, `PascalCase` for types/traits, `SCREAMING_SNAKE_CASE` for constants.
- Limit line length to 100 characters (`rustfmt` default).
- Avoid redundant comments that restate what the code already says clearly. A comment should explain _why_, not _what_ — the code already says what. A misleading comment is worse than none (Tenet XXII).
- Avoid comments that leak the original user prompt or describe what the file contains; the code and its names should carry that.

## Documentation

- Include doc comments for all public functions, structs, enums, and methods.
- Document function parameters, return values, and errors.
- Keep comments up-to-date with code changes; a stale comment is a lie (Tenet XIV).
- Include examples in doc comments for complex functions.

Example doc comment:

````rust
/// Calculate the total cost of items including tax.
///
/// # Arguments
///
/// * `items` - Slice of item structs with price fields
/// * `tax_rate` - Tax rate as decimal (e.g., 0.08 for 8%)
///
/// # Returns
///
/// Total cost including tax
///
/// # Errors
///
/// Returns `CalculationError::EmptyItems` if items is empty
/// Returns `CalculationError::InvalidTaxRate` if tax_rate is negative
///
/// # Examples
///
/// ```
/// let items = vec![Item { price: 10.0 }, Item { price: 20.0 }];
/// let total = calculate_total(&items, 0.08)?;
/// assert_eq!(total, 32.40);
/// ```
pub fn calculate_total(items: &[Item], tax_rate: f64) -> Result<f64, CalculationError> {
````

## Type System

- Leverage Rust's type system to make illegal states unrepresentable (Tenet III). This is Rust's superpower — use it.
- Represent optionality with `Option<T>`, fallibility with `Result<T, E>`, and mutually exclusive states with enums carrying data.
- Never use `.unwrap()` in library code; use `.expect()` only for invariant violations with a descriptive message that explains _why_ this state is impossible. An unwrap with no message is a swallowed failure waiting to happen (Tenet XIII).
- Use meaningful custom error types with `thiserror`. A bespoke error type carries more information than a string (Tenet III, XXII).
- Use newtypes to distinguish semantically different values of the same underlying type — `struct UserId(u64)` carries more than `u64` (Tenet XXII).
- Prefer `Option<T>` over sentinel values like `-1` or empty strings. The type should refuse the invalid state.

## Error Handling

- Never use `.unwrap()` in production code paths. An unwrap that panics is a failure mode hidden from the caller (Tenet XIII).
- Use `Result<T, E>` for fallible operations — the return type makes failure visible at the call site.
- Use `thiserror` for defining error types and `anyhow` for application-level errors where the exact error variant doesn't need to be matched.
- Propagate errors with `?` operator where appropriate. The `?` is the idiomatic way to make failure visible without ceremony (Tenet XIII).
- Provide meaningful error messages with context using `.context()` from `anyhow`.

## Function Design

- Keep functions focused on a single responsibility. A function that does one thing is easier to verify correct by looking only at it (Tenet I).
- Prefer borrowing (`&T`, `&mut T`) over ownership when possible. Borrowing makes the data flow explicit — the caller retains ownership, the callee's reach is bounded (Tenet I, XVI).
- Limit function parameters to 5 or fewer; use a config struct for more. Parameter soup obscures the data flow (Tenet II).
- Return early to reduce nesting depth. Deeply nested conditionals scatter the logic across the reader's mental stack.
- Use iterators and combinators over explicit loops where clearer. An iterator chain that reads as a pipeline often reveals intent better than a manual loop with a mutable accumulator (Tenet II, XXII).

## Struct and Enum Design

- Keep types focused on a single responsibility.
- Derive common traits: `Debug`, `Clone`, `PartialEq` where appropriate. These are the Rust equivalent of making the data flow legible (Tenet II).
- Use `#[derive(Default)]` when a sensible default exists — but only when "empty" is a meaningful state, not a trap (Tenet III).
- Prefer composition over inheritance-like patterns. Composition keeps each piece independently verifiable (Tenet I).
- Use the builder pattern for complex struct construction when the struct has many optional fields — a builder makes the construction explicit and avoids a constructor with ten parameters (Tenet II).
- Make fields private by default; provide accessor methods when needed. This is least privilege at the type level (Tenet XVI).

## Testing

- Write unit tests for all new functions and types. The test is the executable form of the invariant — it re-runs the rule for everyone, forever (Tenet XXIV).
- Mock external dependencies (APIs, databases, file systems) to keep tests deterministic and independent of ambient state (Tenet II).
- Use the built-in `#[test]` attribute and `cargo test`.
- Follow the Arrange-Act-Assert pattern.
- Do not commit commented-out tests — delete dead code rather than museum it (Tenet XXI).
- Use `#[cfg(test)]` modules for test code.
- Test the contract, not the internals, or the tests become a tax that punishes refactoring (Tenet XXIV).

## Imports and Dependencies

- Avoid wildcard imports (`use module::*`) except for preludes, test modules (`use super::*`), and prelude re-exports. Wildcard imports hide where names come from (Tenet I, II).
- Document dependencies in `Cargo.toml` with version constraints.
- Use `cargo` for dependency management.
- Organize imports: standard library, external crates, local modules.
- Use `rustfmt` to automate import formatting.

## Memory and Performance

- Prefer borrowing over ownership; let the borrow checker guide you. Rust's ownership model is Tenet VII (release what you acquire) and Tenet XVI (least privilege) built into the language.
- Prefer `&str` over `String` for function parameters that don't need ownership.
- Use `Cow<'_, str>` when ownership is conditionally needed.
- Use `Vec::with_capacity()` when the size is known in advance — this is the Rust form of bounding what callers can create (Tenet VII).
- Prefer stack allocation over heap when appropriate.
- Use `Arc` and `Rc` judiciously; prefer borrowing. Shared ownership is shared state with implicit lifetimes (Tenet I).
- Profile before micro-optimising allocations — the borrow checker and LLVM already eliminate most of them. An unnecessary allocation in a cold path is not a bug; an allocation in a hot loop that profiling identifies is (Tenet XVII).

## Benchmarking and Optimization

- Measure before optimising. Profile the running system — your intuition about where the time goes is usually wrong on cold paths (Tenet XVII).
- Never run benchmarks in parallel — competing for resources invalidates the results.
- Never manipulate benchmarks themselves to satisfy performance constraints. The measurement exists to reveal truth, not to be gamed.
- Never run benchmarks with `target-cpu=native` or any other `RUSTFLAGS` — the measurement should reflect real-world conditions.
- If benchmarking against another crate or library, ensure apples-to-apples comparisons.
- Ensure benchmark tests are independent. If tests are dependent due to a feature (e.g. caching), ensure the feature is disabled.
- Known antipatterns — unnecessary allocations in hot loops, super-linear complexity in caller-controlled input — fix on sight without a profiler. These are correctness bugs, not tuning questions (Tenet XVII).

## Concurrency

- Use `Send` and `Sync` bounds appropriately — the type system carries the concurrency contract (Tenet III).
- Prefer `tokio` for async runtime in async applications.
- Use `rayon` for CPU-bound parallelism.
- Avoid `Mutex` when `RwLock` or lock-free alternatives are appropriate. A `Mutex` that serialises all access where reads could be concurrent is a performance bug hiding as correctness.
- Use channels (`mpsc`, `crossbeam`) for message passing. Explicit message passing makes the data flow between concurrent tasks visible (Tenet II).
- Every concurrent wait across a boundary should have a deadline — use `tokio::time::timeout` (Tenet VI).

## Security

- Never store secrets, API keys, or passwords in code. Store them in `.env`.
  - Ensure `.env` is declared in `.gitignore`.
- Use environment variables for sensitive configuration via `dotenvy` or `std::env`.
- Never log sensitive information (passwords, tokens, PII). Never log the secret (Tenet XVIII).
- Use `secrecy` crate for sensitive data types — a newtype that refuses to be printed or logged (Tenet III applied to secrets).

## Version Control

- Write clear, descriptive commit messages that reveal the _why_, not just the _what_ (Tenet XXII).
- Never commit commented-out code; delete it. The dead branch you leave behind is the one that springs back in an incident (Tenet XXI).
- Never commit debug `println!` statements or `dbg!` macros.
- Never commit credentials or sensitive data.

## Tools

- Use `rustfmt` for code formatting.
- Use `clippy` for linting and follow its suggestions.
- Ensure code compiles with no warnings (use `-D warnings` flag in CI, not `#![deny(warnings)]` in source — the CI flag is the single source of truth that can't be locally overridden, Tenet XIV).
- Use `cargo` for building, testing, and dependency management.
- Use `cargo test` for running tests.
- Use `cargo doc` for generating documentation.
- For projects which build a Python package, never build with `cargo build --features python`: this will always fail. Instead, always use `maturin`.
- Never use the Explore tool for `Cargo.lock`: it is large and irrelevant. Read `Cargo.lock` only if it's extremely relevant.

## Before Committing

- [ ] All tests pass (`cargo test`)
- [ ] No compiler warnings (`cargo build`)
- [ ] Clippy passes (`cargo clippy -- -D warnings`)
- [ ] Code is formatted (`cargo fmt --check`)
- [ ] If the project creates a Python package and Rust code is touched, rebuild the Python package (`source .venv/bin/activate && maturin develop --release --features python`)
- [ ] If the project creates a WASM package and Rust code is touched, rebuild the WASM package (`wasm-pack build --target web --out-dir web/pkg`)
- [ ] All public items have doc comments
- [ ] No commented-out code or debug statements
- [ ] No hardcoded credentials

---

**Through-line:** The Shape constitution at `../AGENTS.md` governs correctness and structure. This file governs Rust-specific conventions. Rust's type system is the strongest lever for Tenets III, VII, XIII, and XVI — use it. When a convention here pulls against a tenet, write code that is clear and correct first. The right thing should be easy and the wrong thing hard to even express.
