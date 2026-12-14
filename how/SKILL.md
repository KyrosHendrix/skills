---
name: how
description: "Explain how code works, runtime flow, ownership, or where code should live. Use for walkthroughs and layering questions; use why for motivation."
---

# How

Work inline and read-only per [HARNESSES.md](../HARNESSES.md). Edit nothing. If scope is ambiguous, state your interpretation and explore.

Read `GLOSSARY.md` first if present and use its terms. Trace the code and write an architectural explanation in one pass for a senior engineer new to this area, covering how the pieces fit, who owns each decision, and where to start working confidently. For motivation or history, use [why](../why/SKILL.md).

**Dispatch** (only when the user asks): send the user's question and that brief to one read-only subagent on the judgment model. Present its explanation with only light edits for clarity or context.
