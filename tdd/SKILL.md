---
name: tdd
description: "Regression-test bug fixes when requested or when an obvious cheap local test exists."
---

# TDD bug fix

1. State expected vs actual behavior and smallest repro.
2. Reuse the narrowest existing test setup; don't build new infrastructure.
3. Write one focused behavioral regression test per [test-behavior-not-implementation](../principles/test-behavior-not-implementation.md) (use `GLOSSARY.md` terms; lock flaky signals).
4. Run before fixing and confirm it fails for the intended reason; fix the test first if not.
5. Make the smallest production fix keeping nearby contracts intact.
6. Rerun the test and nearby checks.

When a test is impractical, use the closest executable repro command/script. Prefer no test over mock-heavy or brittle ones.

**Guardrails:** Check mocks against real responses/docs/types. Never weaken expectations to fit broken code.

**Report:** failing-before output, passing-after rerun, nearby checks (or fallback used).
