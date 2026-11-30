---
name: grill-me
description: "Interview the user relentlessly to sharpen a plan, decision, or idea until you reach a shared understanding. Use for /grill-me."
---

# Grill me

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body>

- (a) <option A>
- (b) <option B>
- (c) <option C>

➡️ **Recommended: (a)** — <brief reason>

---

❓ **Q2** - **<question title>**: <question body>

- (a) <option A>
- (b) <option B>

➡️ **Recommended: (a)** — <brief reason>
```

Give multiple-choice options `(a)`, `(b)`, ... for every question, pick one as recommended, and let `"yes"` accept your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), look it up yourself before you ask that round; don't ask the user for anything you could look up. **Dispatch** (only when the user asks): send a sub-agent with a fresh context window to find the fact, and don't block on it. A running exploration is an unsettled prerequisite, so only the questions downstream of it wait for its report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

If the project has a `GLOSSARY.md`, use its terms. When a round settles what a term means, update the glossary per [domain-modeling](../domain-modeling/SKILL.md).

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
