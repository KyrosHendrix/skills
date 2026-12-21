# TypeScript patterns

See [type-system-discipline](../../principles/type-system-discipline.md) and [boundary-discipline](../../principles/boundary-discipline.md).

## Branded types

```ts
type AgentId = string & { readonly __brand: "AgentId" };

function isAgentId(input: string): input is AgentId {
  return isUUID(input);
}

function parseAgentId(input: string): AgentId {
  if (!isAgentId(input)) throw new Error(`Invalid agent id: ${input}`);
  return input;
}
```

Use `readonly __brand: "X"` consistently. Validate once at the boundary.

## Discriminated unions & exhaustiveness

```ts
type DiffState =
  | { kind: "loading" }
  | { kind: "ready"; diff: GitDiff }
  | { kind: "error"; error: string };

function render(s: DiffState): string {
  switch (s.kind) {
    case "loading": return "...";
    case "ready": return s.diff.text;
    case "error": return s.error;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}
```

In `void` switches, end `default` with `void _exhaustive;`. Pick one discriminant name (`kind`, `type`, or `tag`).

## Constructive totals

```ts
type NonEmpty<T> = [T, ...T[]];
type Pairs<T> = [T, T][];
type TimeRange = { start: Date; durationMs: number };

const isNonEmpty = <T>(arr: T[]): arr is NonEmpty<T> => arr.length > 0;
const sum = (xs: number[]) => xs.reduce((a, b) => a + b, 0); // total on T[]
const first = (xs: NonEmpty<number>) => xs[0]; // no ! or throw
```

Brand `durationMs` only if raw numbers can be confused with it.

## Boundary schemas & no `as`

Treat RPC payloads, `JSON.parse`, IPC, env, files, and DB rows as `unknown`. Use the repo's schema library (don't add one for a single guard):

```ts
import { z } from "zod";

const UserSchema = z.object({ id: z.string().uuid(), role: z.enum(["admin", "member"]) });
type User = z.infer<typeof UserSchema>;
const parseUser = (input: unknown): User => UserSchema.parse(input); // safeParse for expected failure
```

Type-first variant (compiler catches missing fields):

```ts
type User = { id: string; name: string };
const userSchema: z.ZodType<User> = z.object({ id: z.string(), name: z.string() });
```

Use `ignoreUnknownFields` for evolving wire formats where the parser supports it (for example protobuf, not Zod), versioned blobs + `try/catch` for persisted JSON, and never re-validate deep inside call chains.

## Narrowing & `satisfies`

Hierarchy: discriminant `switch` > `in` > `typeof`/`instanceof` > accurate guard > `as`.

```ts
const config = { theme: "dark", cols: 3 } satisfies Config; // keeps "dark" literal
```

Before keeping an `as`, check for a missing discriminant, overly wide source type, untyped boundary, or missing `satisfies`/brand.

## Derived types & object args

```ts
import type { ChecksMessage } from "<generated module>";
type CheckSummary = Pick<ChecksMessage, "totalCount" | "checks">;

openFile({ uri, selection: { startLineNumber: 10, startColumn: 1, endLineNumber: 10, endColumn: 1 } });
```

Reach for `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof` before duplicating generated shapes. Skip object args on hot paths (per-frame renders, tokenizers, parsers).
