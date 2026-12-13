---
name: tdd
description: "Use for explicit TDD, failing test or regression test requests, or bugs with an obvious cheap local test."
---

# TDD bug fix

1. Identify expected and actual behavior, affected path and smallest observable reproduction.
2. Choose the closest practical existing test setup. Avoid expensive infrastructure, broad fixture changes, production-only state and brittle mocks.
3. Before editing production code, write one [behavioral regression test](../principles/test-behavior-not-implementation.md). Name it with `GLOSSARY.md` terms. Make flaky triggers deterministic where possible and document the signal.
4. Run it. If it passes or fails for another reason, correct the test or reproduction first.
5. Make the smallest production change that restores the expected behavior and preserves nearby contracts. Rerun the same test and check affected neighbors. Consider related coverage only after proving this case.

## When a test is impractical

Use the closest executable check instead: a targeted script, reproduction command, browser run, snapshot, log assertion or integration probe. Skip tests that mostly exercise mocks, timing, global state or internal details. Do not build new infrastructure for a small fix.

Verify mock returns, errors and writes against real responses, documentation, types or contract tests. Never change expectations to fit broken behavior. Weaken assertions only for a justified contract change.

Report the check by name, its original failure, the passing rerun and nearby results. If you couldn't demonstrate failure first, explain why and what you ran instead.
