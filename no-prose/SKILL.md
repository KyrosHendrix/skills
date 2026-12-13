---
name: no-prose
description: "Use /no-prose to replace agent prose with checks and prune via blinded trials."
---

# No prose

Work inline per [HARNESSES.md](../HARNESSES.md) except Step 3. Use caller paths or the repository root.

## 1. Inventory

List agent instructions, editor rules, skills, architecture docs and specs. For multiple files, record individual and total bytes before and after. Classify each claim as redundant, enforceable or judgment.

## 2. Enforce first

- Delete restatements of code, types, scripts and existing checks.
- Encode enforceable claims in types, APIs, tests or lints that name the replacement. Prove each check rejects a real violation before deleting its prose. Never drop operational, security, runtime or policy safeguards on proposed enforcement alone.
- Keep only essential judgment in always-loaded files. Move specialized guidance to skills or path rules.

Stop with a short reply if nothing survives or a single short file retains only concise, unenforceable operational or policy safeguards. Otherwise offer Step 3 in one line and proceed to Step 4 unless requested.

## 3. Blinded comparison

**Dispatch** (only when the user asks):

1. Choose one or two real tasks with objective rubrics and automated probes. [Pre-register](../principles/explain-the-number.md) a pruning threshold before runs.
2. Use clean commits differing only in text. Run three fresh, isolated subagents per condition, one per replicate:
   - A: full instructions and skills.
   - B: domain instructions only.
   - C: minimal root instructions without skills or extra docs.
3. Audit raw transcripts. Distinguish files opened from text in prompts. Flag access to history, sibling branches or other runs.
4. Strip branch names, hashes and agent notes. Grade only diffs and artifacts with probes and an independent judge subagent blind to runs. Counterbalance pairwise order.

## 4. Report and prune

Report sizes, deleted claims, replacements and reasons for keeping text. After comparison, include medians, spreads and probe pass rates by condition, unopened docs and skills, leaks, blinding defects and where text helped or hurt.

Delete everything that missed the registered threshold. Turn recurring failures into tests, types or lints instead of prose.
