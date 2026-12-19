---
name: python-best-practices
description: "Python best practices. Apply when reading or editing any .py or .pyi file."
---

# Python best practices

For background only when needed, see [type-system-discipline](../principles/type-system-discipline.md). Follow the repo's minimum Python version and type checker; [examples](./references/patterns.md) target Python 3.13. Use supported `typing_extensions` backports when available at runtime.

- **Discriminated unions and closed sets.** Model mutually exclusive states as separate classes matched by class (3.10+), adding a `Literal` tag when wire formats or mappings need one. End closed matches with `case _: assert_never(x)` (3.11+). Use `Literal` or `StrEnum` (3.11+) for closed sets and `str` for open text.
- **Branded types and constructive modeling.** Use `NewType` from a validating parser for easily confused IDs, or a validating class when runtime enforcement is required. Model pairs as `tuple[T, T]` and non-empty tuples as `tuple[T, *tuple[T, ...]]` (3.11+), checking lengths at entry. Keep `Sequence[T]` when empty works, check before indexing (`items[0]` may pass static checks on empty sequences), and return `T | None` for normal absence.
- **Boundary parsing.** Treat untyped input as `object` or read-only `Mapping[str, object]`, and parse JSON, config, CLI, env, and database rows into domain types per [boundary-discipline](../principles/boundary-discipline.md). Prefer the repo's schema library (pydantic, msgspec) over nested `isinstance` checks. Reject `bool` explicitly for strict `int` fields. Normalize `str | os.PathLike[str]` to `pathlib.Path` at entry; internal functions take `Path`.
- **Narrowing, guards, and casts.** `TypedDict`, annotations, and `cast` do not validate at runtime, and `python -O` strips `assert`. Scope and explain stub workarounds. Narrow with class patterns, `isinstance`, and `is None`; handle `None` once and pass the narrowed value on. Use `TypeIs[T]` (3.13+) only when `T` is assignable to the input and the predicate accepts exactly `T`; use `TypeGuard[T]` (3.10+) for positive-only proof.
- **Signatures and shared shapes.** Annotate public signatures with supported modern syntax (`list[str]`, `X | None` 3.10+, `type Alias = ...` and `def f[T]` 3.12+). Make swappable parameters keyword-only with `*`. Reuse owning models, or share shapes via `Protocol`, signatures via `ParamSpec` (3.10+), and kwargs via `Unpack[TypedDict]` (3.12+).
- **Tests and logging.** Run the repo's checker and tests with real temporary files; fake only unavailable dependencies. Test normal domain values, well-shaped invalid parser input, and checker rejection of omitted match cases. Use the repo logger or `logging.getLogger(__name__)` with `extra`, never log secrets, and configure handlers and CLI output at entry.
