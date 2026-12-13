---
name: grill-me
description: "Use /grill-me to interview the user until you agree on a plan, decision or idea."
---

# Grill me

Map decisions and their prerequisites. Use `GLOSSARY.md` terms where available.

1. Collect every open question whose prerequisites are settled. Defer anything that depends on another answer this round.
2. Look up facts yourself before asking. Leave decisions to the user.
3. Ask all ready questions together. Number each, give lettered options and recommend one with a reason:

   **Q1. Expiry.** When should the link expire?

   - (a) After one use
   - (b) After 24 hours

   **Recommended: (a).** A forwarded link cannot be reused.

4. Wait. Treat "yes" as accepting the recommendation. Record settled terms via [domain-modeling](../domain-modeling/SKILL.md). Recompute dependencies and repeat.

Check every branch for missing facts or assumptions. Do not act until the user confirms shared understanding.

**Dispatch** (only when the user asks): assign fact lookup to a fresh subagent.
