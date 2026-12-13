---
name: typescript-best-practices
description: "Apply when reading or editing .ts or .tsx files."
---

# TypeScript

Start with [type discipline](../principles/type-system-discipline.md).

- Use `kind` unions, not optional fields. Check default arms with `const exhaustive: never = x;`.
- Keep `T[]` unless operations need assertions or impossible throws. Model required heads with `[T, ...T[]]`, pairs with `[T, T][]` and ranges with start plus duration.
- [Parse](../principles/boundary-discipline.md) external `unknown` into named types once. Prefer existing schemas and inferred types. Keep `Record<string, unknown>` at entry. Trust parsed values internally.
- Distinguish IDs with brands such as `& { readonly __brand: "AgentId" }`. Issue brands only through guards that verify the claim, never casts. Narrow by discriminant, `in`, `typeof` or `instanceof` before accurate `isX` or `hasX` guards. Use `satisfies` to check values without losing literal types. Cast only after validation.
- Derive types via `Pick`, `Omit`, `Parameters`, `ReturnType`, `Awaited` or `typeof`. Use object arguments except on hot paths.
- Run real framework tests with leak and disposal checks. Mock only unavailable dependencies. Verify UI in a running build.
- Log structured diagnostics with IDs. Never ship `console.log`.

See [examples](./references/patterns.md).
