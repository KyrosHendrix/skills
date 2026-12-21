---
name: python-best-practices
description: "Python best practices. Apply when reading or editing any .py or .pyi file."
---

# Python best practices

See [type-system-discipline](../principles/type-system-discipline.md) and [examples](./references/patterns.md) (Python 3.13; follow repo version/checker).

- **Unions & closed sets.** Separate classes per exclusive state; end matches with `case _: assert_never(x)`. Use `Literal`/`StrEnum` for closed sets, `str` for open text.
- **Newtypes & totals.** `NewType` inside a validating parser for swappable IDs. `tuple[T, *tuple[T, ...]]` for non-empty, `tuple[T, T]` for pairs, `Sequence[T]` when empty works; return `T | None` for absence.
- **Boundary parsing.** Parse untyped input (`object` / `Mapping[str, object]`) once via the repo's schema library per [boundary-discipline](../principles/boundary-discipline.md). Reject `bool` for strict `int`. Normalize paths to `pathlib.Path` at entry.
- **Narrowing & casts.** `TypedDict`/`cast` don't validate at runtime; `python -O` strips `assert`. Narrow with class patterns, `isinstance`, `is None`. Use `TypeIs[T]` only when exact; `TypeGuard[T]` for positive-only proof.
- **Signatures & shapes.** Modern syntax (`list[str]`, `X | None`, `type Alias = ...`, `def f[T]`). Keyword-only (`*`) for swappable args. Reuse owning models, `Protocol`, `ParamSpec`, `Unpack[TypedDict]`.
- **Tests & logging.** Real temp files; fake only unavailable deps. Test valid, invalid parser, and exhaustiveness cases. Use `logging.getLogger(__name__)` with `extra`; never log secrets.
