---
name: interrogate
description: "Adversarial review of changes or designs where only findings proven by a run survive."
---

# Interrogate

Work inline per [HARNESSES.md](../HARNESSES.md). Report only; make no fixes.

## Frame

Scope: user-named target, else merge-base diff through working tree. Restate intent from request, commits, and PR using `GLOSSARY.md` terms; ask if unclear.

## Attack

Test two+ distinct angles sequentially (e.g., bad inputs/edge cases, then state/concurrency/failure paths). Finish one before starting the next.

Prove every finding by running real code (or prototyping against the tree for designs). Keep repros in scratch space. Record title, command, actual output, and expected output. Drop unrun claims, style, naming, and speculative risks.

**Dispatch** (only when asked): two parallel adversaries in [isolated worktrees](../principles/separate-before-serializing-shared-state.md) with scoped uncommitted changes copied in, ideally different model families.

## Verify and report

Rerun every command per [prove-it-works](../principles/prove-it-works.md). Keep reproduced intent-breaking failures; merge shared root causes. Output: **Intent**, **Findings** (or "no verified findings"), **Dropped** (count and reason).
