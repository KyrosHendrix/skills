---
name: interrogate
description: "Use for \"interrogate\", \"adversarial review\", \"challenge this\", \"stress test this code\", \"find blind spots\", or \"tear this apart\". You attack a change or design as an adversary, and only findings proven by a run survive."
---

# Interrogate

This skill runs inline, so you do every step yourself. Spawn subagents only when the user asks for it, per the Delegation section of [HARNESSES.md](../HARNESSES.md), which also maps tool and path terms.

Act as an adversary and try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not apply fixes.

## Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree. State the intent with the [in-your-own-words](../in-your-own-words/SKILL.md) skill, from the user's message, the commits, and the PR description. Ask the user when the intent is unclear. If the project has a `GLOSSARY.md`, use its terms in the intent and the findings.

## Attack

Work from the scope and the intent, and follow this brief:

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros out of the scope's files, in a scratch location or your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

Take at least two distinct angles of attack, one after another, such as bad inputs and edge cases first, then state, concurrency, and failure paths. Write down each angle's findings before starting the next.

**Dispatch** (only when the user asks): spawn two adversary subagents in parallel by default (one on the judgment model and one on another model family; when the harness has no other family, run both on the judgment model and say the panel was single-family), or more when the change has several distinct attack surfaces. Give each adversary its own git worktree (or `/tmp/interrogate-<slug>/adversary-<n>/`), per [separate-before-serializing-shared-state](../principles/separate-before-serializing-shared-state.md), copy the scope's uncommitted changes into each worktree, and allow it to write and run code. Give each adversary the scope, the intent, and the brief above.

## Verify

Verify each finding by rerunning its command, per [prove-it-works](../principles/prove-it-works.md). Keep a finding when the output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause. Different angles find different failures, so the verdict keeps every verified finding, not one angle's list.

## Output

- **Intent**: the restatement.
- **Findings**: for each verified finding, the command, its output, how it breaks the intent, and the angle or adversary that found it. Say "no verified findings" when none survive.
- **Dropped**: for each angle or adversary, the count of dropped findings and why.
