---
name: rust-best-practices
description: "Rust best practices. Apply when reading or editing any .rs file."
---

# Rust best practices

See [type-system-discipline](../principles/type-system-discipline.md) and [examples](./references/patterns.md) (Rust 2024; follow crate edition/MSRV).

- **Enums & exhaustiveness.** Payload `enum` variants for exclusive states and modes (`FromStr`/Serde). Struct fields for independent options. Match explicitly except deliberate defaults and foreign `#[non_exhaustive]` enums.
- **Newtypes & totals.** Private tuple-struct fields parsed via `TryFrom`/constructor. `NonZeroU32` for positive counts, `[T; 2]` for pairs, `start` + `Duration` with `checked_add`. Keep `&[T]` when empty works; use `.first()`, `.get()`, or `NonEmpty<T>`.
- **Borrowing & paths.** Borrow `&str`, `&[T]`, `&Path` for reads; accept `impl AsRef<Path>` at public entry, `&Path` internally. Take ownership only when storing/consuming.
- **Boundary parsing.** Parse JSON/config/CLI/env once per [boundary-discipline](../principles/boundary-discipline.md); keep `serde_json::Value` at entry. Use `#[serde(try_from = "...")]`; reject unknown config keys, allow evolving wire fields. Convert owning `.proto`/SQL/DTO shapes with `From`/`TryFrom`.
- **Errors & arithmetic.** Check bounds/finiteness before lossy `as`; use `checked_*` unless saturation is intended. Propagate concrete errors with `?` and preserve `#[source]`. Use `anyhow`/`eyre` in apps/tests, `expect` for proven invariants, `unwrap` in tests.
- **Safety, lints & tests.** Avoid `unsafe` outside FFI or measured hot paths; wrap safely with `// SAFETY:`. Prefer `let ... else`, inline format args, and `#[expect(clippy::..., reason = "...")]`. Test with real parsers/tempfiles; fake only unavailable deps. Use secret-free `tracing` (init in `main`); remove `dbg!`.
