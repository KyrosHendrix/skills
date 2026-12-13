---
name: interrogate
description: "Adversarial review of changes or designs. Use to interrogate, stress test, challenge assumptions or find blind spots."
---

# Interrogate

Report only. Do not apply fixes. Use the named scope or the diff from the base branch's merge base through the working tree. [Restate intent](../in-your-own-words/SKILL.md) from the request, commits and PR using `GLOSSARY.md` vocabulary. Clarify uncertainty with the user.

## Attack

Work inline per [HARNESSES.md](../HARNESSES.md). Try at least two angles separately, such as invalid inputs then concurrent failures. Record each result before continuing.

Break the real code with tests, commands or scripts. For plans, prototype or probe the current tree. Write repros in scratch space, never in scoped files. Record a title, exact command, actual output and expected output. Exclude speculation and style.

**Dispatch** (only when the user asks): send scope, intent and attack instructions to two parallel adversaries, more for distinct risks. Use judgment and another family, or disclose judgment-only fallback. Give each an [isolated writable worktree or scratch directory](../principles/separate-before-serializing-shared-state.md) including uncommitted changes. Allow execution.

## Verify and report

[Rerun every command](../principles/prove-it-works.md). Keep only reproduced failures that violate intent. Merge shared causes across angles.

Report intent, every verified finding with its evidence, impact and source, or "no verified findings". Give drop counts and reasons per angle or adversary.
