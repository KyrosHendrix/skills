---
name: interrogate
description: "Adversarial review of changes or designs where only findings proven by a run survive. Use for interrogate, adversarial review, challenge this, stress test, find blind spots, or tear this apart."
---

# Interrogate

Work inline per [HARNESSES.md](../HARNESSES.md). Attack a change or design as an adversary. Report findings only; do not apply fixes.

## Frame

Scope is what the user names, or the diff from the merge base with the base branch through the working tree. [Restate the intent](../in-your-own-words/SKILL.md) from the request, commits, and PR using `GLOSSARY.md` terms if present. Ask if intent is unclear.

## Attack

Try at least two distinct angles sequentially (for example, bad inputs and edge cases first, then state, concurrency, and failure paths). Write down each angle's findings before starting the next.

Prove every finding with a run against real code: a failing test, repro script, or command output showing wrong behavior. For designs or plans, prototype or probe the current tree. Keep repros out of scoped files, in scratch space or your own worktree. Record a title, exact command, actual output, and expected output. Leave out anything you did not run, including style, naming, structure, and risks that require a future change to matter. No findings is a valid result.

**Dispatch** (only when the user asks): spawn two parallel adversaries by default (more for distinct attack surfaces), one on the judgment model and one on another family (or both on judgment, disclosing the single-family panel). Give each its own [git worktree or `/tmp/interrogate-<slug>/adversary-<n>/`](../principles/separate-before-serializing-shared-state.md) with uncommitted changes copied in, write and run access, scope, intent, and the attack instructions above.

## Verify and output

Rerun every command per [prove-it-works](../principles/prove-it-works.md). Keep only reproduced failures that break the intent; drop the rest. Merge shared root causes across angles.

- **Intent.** The restatement.
- **Findings.** Each verified finding with command, output, how it breaks intent, and angle or adversary, or "no verified findings".
- **Dropped.** Count and reason per angle or adversary.
