---
name: rust-best-practices
description: Rust best practices. Use when reading or editing any .rs file.
---

# Rust best practices

Apply [type-system-discipline](../principles/type-system-discipline.md) first. Use the simplest type that rules out a real mistake. Follow the crate's edition and minimum Rust version. Examples use Rust 2024.

| Rule | Summary |
|------|---------|
| Enums over flag bags | Give mutually exclusive states their own `enum` variants and payloads. Keep independent options as struct fields when every combination is valid. |
| Newtypes with private fields | Use distinct types for easily confused IDs. If a value needs validation, keep its field private and route construction through `TryFrom` or a parser, including deserialization. |
| Constructive modeling | Use unsigned nonzero types such as `NonZeroU32` for positive counts, `[T; 2]` for pairs and `start` plus `Duration` for ranges. Use `checked_add` when the end can overflow. |
| Simplest total type | Keep `&[T]` if empty input works. Use `.first()` and return `Option<&T>` when absence is normal. Require a head and a tail when the caller must supply at least one element. |
| Panics and overflow | Use `?` for failures and `.get()` for uncertain indices. Use `checked_*` when overflow is an error. Saturate only when the domain calls for a cap. Reserve `expect` for proven invariants and `unwrap` for tests. |
| Numeric conversions | Prefer `From` for lossless conversions and `TryFrom` for fallible ones where available. Before a lossy `as`, decide which values to reject, round or clamp. Check finiteness and bounds for float-to-integer conversions. |
| Exhaustiveness | Match variants by name when each needs a decision. Use a fallback for foreign `#[non_exhaustive]` enums or when future variants should deliberately share the same behavior. |
| Boundary parsing | Parse JSON, config, CLI args and environment values into domain types. Keep `serde_json::Value` at the boundary. With Serde, use `#[serde(try_from = "...")]` for invariants. Reject unknown config keys when typos matter and allow compatible wire extensions. See [boundary-discipline](../principles/boundary-discipline.md). |
| Schema-derived types | When a `.proto`, OpenAPI spec, SQL schema, or shared DTO crate already owns a shape, accept it or convert from it (`From`/`TryFrom`) instead of hand-maintaining a parallel struct that drifts. |
| Typed errors | Return a concrete error type. Use an enum when callers need to distinguish failures. Preserve causes with `#[source]` or `Error::source`. Keep `anyhow` and `eyre` for application code and tests. |
| Borrow in signatures | Prefer `&str`, `&[T]` or `&T` for read-only access. Pass small `Copy` values by value and take ownership when storing or consuming data. Try a shorter borrow before cloning. |
| Same-type arguments | When callers could swap arguments, use a struct with named fields or distinct newtypes. Keep positional arguments when their roles are clear. |
| Closed sets | Use an `enum` for a fixed set of modes or statuses. Parse text with `FromStr` or Serde. Keep a `bool` for an independent yes/no property. |
| `Path` for files | Borrow `&Path` for reads and use `PathBuf` for owned paths. Accept `impl AsRef<Path>` when callers benefit from passing different path types. |
| Isolated `unsafe` | Avoid `unsafe` unless FFI or a measured hot path requires it. Isolate each block in a small safe wrapper with a `// SAFETY:` comment stating the exact invariant upheld. |
| Edition and clippy | Prefer `let ... else`, inline format args (`format!("{x}")`), and iterators over index loops. Keep `cargo clippy` clean; scope unavoidable suppressions to the item with `#[expect(clippy::..., reason = "...")]`. |
| Real tests | Use `#[cfg(test)]` for unit tests and `tests/` for integration tests. Run real parsers and file I/O in temporary directories. Fake only what you can't run locally. |
| Structured telemetry | Use the crate's existing logger or `tracing` with non-secret fields and ids. Configure subscribers and print CLI output at the entry point. Keep `dbg!` out of shipped code. |

See [examples](./references/patterns.md). Run the crate's tests and Clippy. For a new variant, check that an omitted case fails to compile. For arithmetic, test the limit and the first value beyond it.
