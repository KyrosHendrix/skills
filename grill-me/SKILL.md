---
name: grill-me
description: "Interview the user relentlessly to sharpen a plan, decision, or idea until you reach shared understanding. Use for /grill-me."
---

# Grill me

Interview the user relentlessly until you reach a shared understanding. Map decisions as a dependency tree and work in rounds. Use `GLOSSARY.md` terms if present.

1. Collect every open decision whose prerequisites are settled. Defer questions that depend on another open answer this round.
2. Look up facts yourself from the codebase, files, or tools before asking. Leave decisions to the user.
3. Ask the whole ready frontier in one round. Number each question, give lettered multiple-choice options, and recommend one with a brief reason:

   **Q1. Expiry.** When should the link expire?

   - (a) After one use
   - (b) After 24 hours

   **Recommended: (a).** A forwarded link cannot be reused.

4. Wait for answers. Treat "yes" as accepting your recommendation. Record settled terms per [domain-modeling](../domain-modeling/SKILL.md). Recompute the frontier and repeat.

Stop only when every branch is settled, every fact is checked, and nothing is silently assumed. Do not act until the user confirms shared understanding.

**Dispatch** (only when the user asks): send a fresh subagent to look up a fact.
