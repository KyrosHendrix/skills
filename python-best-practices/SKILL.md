---
name: python-best-practices
description: Python best practices. Use when reading or editing any .py or .pyi file.
---

# Python best practices

Apply [type-system-discipline](../principles/type-system-discipline.md) first. Use the simplest type that rules out a real mistake. Annotations guide the checker. Validate external values at runtime.

Examples target Python 3.13. Follow the repo's minimum Python version and type checker. Use `typing_extensions` for supported backports when available at runtime.

| Rule | Summary |
|------|---------|
| Discriminated unions | Give mutually exclusive states separate classes with only their own fields. Match on the class (3.10+). Add a `Literal` tag when a wire format or mapping needs one. |
| Branded types | Use `NewType` for easily confused IDs. Create each in a validating parser. If every caller must go through validation at runtime, use a class that validates on construction. |
| Constructive modeling | Express pairs as `tuple[T, T]` and non-empty tuples as `tuple[T, *tuple[T, ...]]` (3.11+). Check lengths when parsing untyped input. |
| Simplest total type | Keep `Sequence[T]` when empty input works. A checker can accept `items[0]` even when the sequence is empty. Return `T \| None` if absence is normal, or require non-empty input if the caller must supply it. |
| `object` over `Any` | Treat untyped input as `object` until parsed. For integer fields that exclude booleans, reject `bool` explicitly because it subclasses `int`. |
| Schemas before guards | Before hand-writing `isinstance` checks on nested dicts, use the repo's schema library (pydantic, msgspec) and let one model own both validation and the type. `TypedDict` validates nothing at runtime. |
| No unchecked casts | Check typed expressions with annotations. Parse untyped input. Neither `cast` nor an annotation validates a value at runtime, and `python -O` removes assertions. Scope any stub workaround to the diagnostic and explain why. |
| Narrowing | Prefer class patterns, `isinstance` and `is None` when they express the check. Handle `None` once, then pass the narrowed value on. |
| Type guards | Use `TypeIs[T]` (3.13+) only if `T` is assignable to the input type and the predicate accepts every `T` and nothing else. Use `TypeGuard[T]` (3.10+) when only a positive result proves the type. |
| Exhaustiveness | End a `match` over a union, `Literal`, or enum with `case _: assert_never(x)` (3.11+) so the checker errors when a new variant is added. |
| Boundary validation | Parse JSON, config, CLI args, env and database rows into domain types. Accept `Mapping[str, object]` for read-only string-keyed input. Trust the parsed result inside. See [boundary-discipline](../principles/boundary-discipline.md). |
| Schema-derived types | Reuse the owning model or convert it at the boundary. Use `Protocol` for a shared subset of attributes, `ParamSpec` (3.10+) to forward a signature and `Unpack[TypedDict]` (3.12+) for shared keyword arguments. |
| Keyword-only args | Put `*` before parameters callers can easily swap or misread. Keep familiar positional conventions. |
| Closed sets | Use `Literal` for a fixed set of values or `StrEnum` (3.11+) when parsing text. Keep `str` for open-ended values. |
| `Path` for files | Convert `str` or `os.PathLike[str]` to `pathlib.Path` at the boundary. Internal functions take `Path`, not `str \| Path`. |
| Modern annotations | Annotate public signatures. Prefer `list[str]`, `X \| None` (3.10+), `type Alias = ...` and `def f[T]` (3.12+) where supported. |
| Real tests | Use the repo's test runner and real temporary files. Fake only what you can't run locally. Test rejected inputs at the parser and normal domain values in the core. |
| Structured logging | Use the repo's logger or `logging.getLogger(__name__)` with `extra` for named fields. Keep secrets out of logs. Configure handlers and print CLI output at the entry point. |

See [examples](./references/patterns.md). Run the repo's checker and tests. For a new variant, verify that an omitted case fails checking. For a parser, try an invalid value that has the right shape.
