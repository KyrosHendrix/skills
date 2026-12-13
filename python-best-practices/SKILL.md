---
name: python-best-practices
description: "Apply when reading or editing .py or .pyi files."
---

# Python

Start with [type discipline](../principles/type-system-discipline.md). Follow project Python and checker versions. [Examples](./references/patterns.md) target 3.13. Use supported `typing_extensions` backports when available at runtime.

## Model valid states

- Use separate classes for variants. Match classes or tag mappings with `Literal`. Close sets with `Literal` or `StrEnum`. Keep open text `str`.
- Parse IDs into `NewType`. Use validating constructors for runtime guarantees.
- Model pairs as `tuple[T, T]` and required heads as `tuple[T, *tuple[T, ...]]`. Check lengths at entry. Allow `Sequence[T]` when empty works. Check before indexing. Return `T | None` for normal absence.
- Annotate public signatures with supported modern syntax. Make swappable arguments keyword-only. Share shapes via `Protocol`, forwarded signatures via `ParamSpec` and keywords via `Unpack[TypedDict]`.

## [Parse inputs once](../principles/boundary-discipline.md)

Treat external data as `object` or read-only `Mapping[str, object]`. Prefer existing schemas for nested data. Reuse or convert their models. Parse JSON, config, CLI, environment and database values into domain types. Reject `bool` for strict integers. Normalize paths to `Path`.

Neither `TypedDict`, annotations nor `cast` validates. Optimization removes assertions. Explain narrow stub exceptions. Narrow with patterns, `isinstance` or `is None`. Use `TypeIs[T]` only when `T` is assignable to the input type and the predicate accepts exactly `T`. Use `TypeGuard` for positive-only proof. Finish closed matches with `case _: assert_never(x)`.

## Verify

Use the project logger or `logging.getLogger(__name__)` with `extra`. Never log secrets. Configure handlers and print CLI output at entry. Run project checks and tests with real temporary files. Fake only unavailable dependencies. Exercise normal domain values, well-shaped invalid input and checker rejection of missing cases.
