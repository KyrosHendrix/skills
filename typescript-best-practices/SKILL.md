---
name: typescript-best-practices
description: "TypeScript best practices. Apply when reading or editing any .ts or .tsx file."
---

# TypeScript best practices

See [type-system-discipline](../principles/type-system-discipline.md) and [examples](./references/patterns.md).

- **Discriminated unions.** Literal `kind` discriminant instead of flag+optional bags; enforce exhaustiveness with `const _exhaustive: never = x;`.
- **Constructive totals.** Keep `T[]` when total; use `[T, ...T[]]` (non-empty), `[T, T][]` (pairs), and `start` + `durationMs` when loose types force `!`, casts, or impossible throws.
- **Boundary parsing.** Treat external data as `unknown` and parse once per [boundary-discipline](../principles/boundary-discipline.md) using the repo's schema library (`z.infer`) over hand-written guards.
- **Branded IDs.** `& { readonly __brand: "AgentId" }`, issued only via validating guards (`input is AgentId`), never `as`.
- **Narrowing & casts.** Prefer `switch` > `in` > `typeof`/`instanceof` > accurate guards > `as`. Use `satisfies` to keep literals; cast only after validation.
- **Derived types & object args.** Prefer `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof` over duplicate interfaces. Use object args except on hot paths.
- **Tests & telemetry.** Real framework test primitives with disposal checks; mock only unavailable deps. Structured logs with IDs; no `console.log`.
