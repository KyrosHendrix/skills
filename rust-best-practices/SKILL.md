---
name: rust-best-practices
description: "Apply when reading or editing .rs files."
---

# Rust

Start with [type discipline](../principles/type-system-discipline.md). Respect crate edition and minimum version. [Examples](./references/patterns.md) use Rust 2024.

## Model and borrow

- Use enums with payloads for variants, independent fields for valid combinations. Match explicitly except deliberate defaults and foreign non-exhaustive enums.
- Name swappable fields or use newtypes. Validate private fields through parsers or `TryFrom`, including deserialization.
- Prefer `NonZeroU32` for positive counts, `[T; 2]` for pairs, start plus `Duration` with checked addition for ranges.
- Borrow `&str`, slices, `&T` and `&Path`. Pass small `Copy` values directly. Own consumed or stored data (`PathBuf`). Shorten borrows before cloning.
- Keep `&[T]` when empty works. Use `.first()` for optional access. Require a head and tail for nonempty input. Use `.get()` for uncertain indices.

## [Parse at entry](../principles/boundary-discipline.md)

Convert schema types instead of duplicating them. Keep JSON values outside. Parse via Serde or `FromStr`. Use `#[serde(try_from = "Raw")]` for invariants. Reject config typos but allow compatible wire extensions.

Prefer `From` or `TryFrom`. Define rounding, rejection or clamping before lossy casts. Check float bounds and finiteness. Use checked arithmetic unless saturation is intended.

Propagate concrete errors with `?`. Distinguish variants and preserve sources. Reserve `anyhow` and `eyre` for apps or tests, `expect` for proven invariants and `unwrap` for tests.

## Verify

Isolate essential FFI or measured `unsafe` optimizations behind safe wrappers. State each invariant in `// SAFETY:`. Prefer `let ... else`, inline format arguments and iterators. Scope and justify Clippy exceptions. Configure secret-free tracing and CLI output at entry. Remove `dbg!`.

Run tests and Clippy. Use `#[cfg(test)]` for unit tests and `tests/` for integration. Run real parsers and temporary file I/O. Fake only unavailable dependencies. Verify missing arms fail compilation. Test limits and the next value.
