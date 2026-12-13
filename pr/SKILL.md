---
name: pr
description: "Write a pull request title or body."
---

# Title

Follow repository conventions. Check recent merged PRs and commit history. Name the benefit in a short title that also works as a commit message. Quantify only measured results.

- Vague: `perf(server): negotiate compression`
- Specific: `perf(server): cut websocket frame size by 70% with gzip`

## Body

Use `GLOSSARY.md` terms. Skip the preamble.

```markdown
## Summary

<diagram, diff or tree>

## Evidence

- **Before:** <screenshot, output or failing test>
  **After:** <corresponding result>

## Merge Danger

**Door:** <one-way or two-way>

<optional explanation>

**Blast Radius:** <one word>

<optional consequences>
```

## Choose the smallest useful summary

- Logic: pseudocode.
- Runtime: call tree.
- UI: component tree with relevant state and module boundaries.
- Ownership or broad refactor: shallow file tree with responsibilities.
- Interactions or data flow: Mermaid diagram.
- Familiar structure: show the change as a diff in the appropriate format.

```diff
 on(save)
+  if unchanged
+    return cached result
   write content
+  invalidate cache
```

Show the entire block when mostly new, when ownership or order would otherwise disappear, or when readers need a copyable result. Put visuals beside the text they support. Include only the calls, files, props and states needed to understand the change. One view often suffices.

## Evidence and risk

Compare the same case before and after. Prefer screenshots for visual work when available. Otherwise show execution output or the precise failing then passing test in pseudocode.

A two-way door means cheap rollback. Destructive or costly reversals are one-way. Assess everyone affected, including downstream consumers and mobile users. Mention plausible breakage such as layout shifts.
