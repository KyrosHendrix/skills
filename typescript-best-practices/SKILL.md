---
name: typescript-best-practices
description: "TypeScript best practices. Apply when reading or editing any .ts or .tsx file."
---

# TypeScript best practices

For background only when needed, see [type-system-discipline](../principles/type-system-discipline.md).

- **Discriminated unions.** Model mutually exclusive states with a `kind` literal discriminant instead of optional-field bags. Enforce exhaustiveness in default arms with `const _exhaustive: never = x;`.
- **Constructive modeling and simplest total type.** Keep `T[]` while operations stay total; strengthen to `[T, ...T[]]` for non-empty, `[T, T][]` for pairs, and `start` plus `duration` for ranges only where loose types force `!`, casts, or impossible throws.
- **Boundary parsing.** Treat external data as `unknown` and parse once at entry into named domain types per [boundary-discipline](../principles/boundary-discipline.md). Prefer the repo's schema library and inferred types (such as `z.infer`) over hand-written guards. Keep `Record<string, unknown>` at entry; trust parsed types inside.
- **Branded primitives.** Brand interchangeable IDs with `& { readonly __brand: "AgentId" }`. Issue brands only through validating guards (`input is AgentId`), never `as`.
- **Narrowing and casts.** Prefer discriminant `switch` > `in` > `typeof`/`instanceof` > accurate `isX`/`hasX` guards > `as`. A lying type guard is worse than `as`. Use `satisfies` to check values without widening literals; cast only after validation.
- **Derived types and object args.** Derive with `Pick`, `Omit`, `Parameters`, `ReturnType`, `Awaited`, or `typeof` before declaring new interfaces. Prefer object arguments except on hot paths (per-frame renders, tokenizers, parsers).
- **Real tests and telemetry.** Use real framework test primitives with leak and disposal checks, verify UI in a running build, and mock only what cannot run locally. Log structured diagnostics with IDs; never ship `console.log`.

See [examples](./references/patterns.md).
