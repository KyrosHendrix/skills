---
name: rust-best-practices
description: "Rust best practices. Apply when reading or editing any .rs file."
---

# Rust best practices

For background only when needed, see [type-system-discipline](../principles/type-system-discipline.md). Follow the crate's edition and MSRV; [examples](./references/patterns.md) target Rust 2024.

- **Enums, closed sets, and exhaustiveness.** Use `enum` variants with payloads for mutually exclusive states and fixed modes or statuses (parsed via `FromStr` or Serde). Keep independent valid combinations as struct fields and independent yes/no flags as `bool`. Match variants explicitly except deliberate defaults and foreign `#[non_exhaustive]` enums.
- **Newtypes and constructive modeling.** Use distinct newtypes or named struct fields when callers could swap arguments; keep validated fields private and route construction and deserialization through `TryFrom` or a parser. Use `NonZeroU32` for positive counts, `[T; 2]` for pairs, and `start` plus `Duration` with `checked_add` for ranges. Keep `&[T]` when empty works, use `.first()` for optional access, require head and tail for non-empty input, and use `.get()` for uncertain indices.
- **Borrowing and paths.** Borrow `&str`, `&[T]`, `&T`, and `&Path` for reads, accept `impl AsRef<Path>` when callers pass varied path types, pass small `Copy` values by value, and take ownership (`PathBuf`) when storing or consuming. Shorten borrows before cloning.
- **Boundary parsing and schemas.** Parse JSON, config, CLI, and env values into domain types per [boundary-discipline](../principles/boundary-discipline.md), keeping `serde_json::Value` at entry. Convert from owning `.proto`, OpenAPI, SQL, or DTO shapes (`From`/`TryFrom`) instead of duplicating parallel structs. Use `#[serde(try_from = "...")]` for invariants; reject unknown config keys while allowing compatible wire extensions.
- **Errors and arithmetic.** Prefer `From`/`TryFrom`; decide reject, round, or clamp before lossy `as`, checking float finiteness and bounds. Use `checked_*` unless saturation is intentional. Propagate concrete errors with `?`, distinguish caller-relevant variants, and preserve causes with `#[source]` or `Error::source`. Keep `anyhow`/`eyre` for apps and tests, `expect` for proven invariants, and `unwrap` for tests.
- **Safety, style, tests, and telemetry.** Avoid `unsafe` outside FFI or measured hot paths; isolate it behind small safe wrappers with `// SAFETY:` comments. Prefer `let ... else`, inline format args (`format!("{x}")`), and iterators. Keep `cargo clippy` clean; scope unavoidable suppressions with `#[expect(clippy::..., reason = "...")]`. Use `#[cfg(test)]` for unit tests and `tests/` for integration with real parsers and temp files; fake only unavailable dependencies. Verify omitted match arms fail compilation and test arithmetic limits plus one beyond. Use existing logging or secret-free `tracing`, configure subscribers and CLI output at entry, and remove `dbg!`.
