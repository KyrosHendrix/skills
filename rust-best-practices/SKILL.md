---
name: rust-best-practices
description: Rust best practices. Use when reading or editing any .rs file.
---

# Rust best practices

Apply the [type-system-discipline](../principles/type-system-discipline.md) principle first. Assumes Rust 2024 edition; when the crate's `Cargo.toml` sets an older `edition` or `rust-version`, use only the features it allows.

| Rule | Summary |
|------|---------|
| Enums over flag bags | Model exclusive states as `enum` variants with attached data so impossible states can't be represented. No structs combining booleans with `Option` fields. |
| Newtypes with private fields | Wrap distinct `String`, `Uuid`, or integer domain values in tuple structs (`struct AgentId(String);`) with a private inner field and one fallible constructor (`TryFrom` or `parse`) at the boundary. |
| Constructive modeling | Build the shape so the illegal value can't be constructed. `NonZero*` for positive counts, `NonEmpty<T>` (`head: T, tail: Vec<T>`) for non-empty lists, `[T; 2]` for pairs, `start` plus `Duration` for a range. |
| Simplest total type | Keep `&[T]` while every operation on it stays total. Strengthen to `NonEmpty<T>` or return `Option<T>` only where the loose type forces `slice[0]`, `.unwrap()`, or an unreachable panic. |
| No `.unwrap()` or panicking access | Propagate failures with `?`, read slices with `.get()`, and guard arithmetic with `checked_*` or `saturating_*` in production code. Reserve `.expect("invariant: ...")` for invariants just proven locally; `.unwrap()` is fine in tests. |
| No silent `as` numeric casts | `as` between numbers truncates or wraps without error. Use `From`/`Into` for lossless widening and `TryFrom`/`TryInto` for fallible narrowing. |
| No wildcard masks on internal enums | Match every variant of a local `enum` by name instead of `_ =>` so adding a variant fails to compile. Reserve `_ =>` for `#[non_exhaustive]` foreign enums. |
| Boundary parsing with `serde` | Parse JSON, config, CLI args, env, and wire payloads into named domain types at the boundary. `serde_json::Value` stops at that parse. Use `#[serde(try_from = "...")]` for invariants, `#[serde(deny_unknown_fields)]` for local config, and default ignore-unknown for wire formats. See the [boundary-discipline](../principles/boundary-discipline.md) principle. |
| Schema-derived types | When a `.proto`, OpenAPI spec, SQL schema, or shared DTO crate already owns a shape, accept it or convert from it (`From`/`TryFrom`) instead of hand-maintaining a parallel struct that drifts. |
| Typed errors | Library crates return an error enum callers can match, using `thiserror` only if the crate already does. Keep `anyhow`/`eyre` in binaries and tests. Never return `Result<T, String>`; discard an error with `let _ =` only on purpose, with a comment. |
| Borrow in signatures | Take `&str`, `&[T]`, or `&T` when a function only reads its argument, so callers don't clone to call it. Before adding `.clone()` to satisfy the borrow checker, check whether a borrow or reordering statements resolves it. |
| Structs for same-type args | Rust has no keyword arguments; group parameters that share a type or aren't obvious from position into a named input struct or distinct newtypes. Skip on hot paths. |
| Closed sets over booleans | A status, mode, or kind is an `enum` (with `FromStr` or `serde` when parsed from text), never a bare `String` or a `bool` flag in a public signature. |
| `Path` for files | Accept `impl AsRef<Path>` at public boundaries and convert once to `&Path` or `PathBuf`. Internal functions take `&Path` or `PathBuf`, never `String`. |
| Isolated `unsafe` | Avoid `unsafe` unless FFI or a measured hot path requires it. Isolate each block in a small safe wrapper with a `// SAFETY:` comment stating the exact invariant upheld. |
| Edition and clippy | Prefer `let ... else`, inline format args (`format!("{x}")`), and iterators over index loops. Keep `cargo clippy` clean; scope unavoidable suppressions to the item with `#[expect(clippy::..., reason = "...")]`. |
| Real tests | Don't mock what you can run. Put unit tests in `#[cfg(test)]` and integration tests in `tests/` with real temp directories. Don't add mock traits only to skip pure logic or local disk I/O; fake only network, clocks, paid APIs, or hardware. |
| Structured telemetry | Use the crate's existing logger, or `tracing` (`info!`, `warn!`, `error!` with structured fields and ids) when it has none. No `println!`, `eprintln!`, or `dbg!` in library code; stdout and stderr printing belong to CLI entry points only. |

Examples: `references/patterns.md`.
