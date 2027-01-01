---
name: pr
description: "Use when writing a PR title or body."
---

## Title

PR titles usually become commit messages, so match repo conventions from recent merged PRs and Git history. Write a concise, human-readable title explaining why the change matters:

- BAD: `perf(server): negotiate permessage-deflate on the websocket`
- GOOD: `perf(server): cut websocket frame size by 70%+ with gzipping`

## Template

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/command + failing output>
- **After:** <screenshot/command + passing output>

## Merge Danger

**Door:** <one-way or two-way>
<optional description>

**Blast Radius:** <one-word description>
<optional ramifications>
```

## Sections

Skip preambles, keep prose brief, and use `GLOSSARY.md` terms.

### Summary

Pick the smallest visual(s) that make the point clear—usually one or two, never all:

- **Algorithm / logic** — pseudocode:
```text
on(save): if unchanged -> return cache; else write & return fresh
```
- **Runtime flow** — call tree (or `diff` of a call tree/state change):
```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
```
- **UI structure** — component tree with key state/module boundaries:
```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar> -> <RunSkillButton> (packages/ui)
```
- **File layout / refactor** — shallow tree (or `diff` tree):
```diff
 src/
 ├── commands/
+│   └── show-me.ts  # expands slash command
-└── transport.ts
+└── transport/{client,stream}.ts
```
- **Multi-party interaction** — Mermaid `sequenceDiagram` or `flowchart`.
- **Whole block** — show full code only when most of it is new, context would hide ownership/order, or a copyable target shape is needed.

Place each visual beside the short text it supports. Keep only the calls, files, props, states, and boundaries needed for the decision.

### Evidence

Concrete proof the change works on the final tree, showing before and after:

- **S-tier:** screenshots when visual and the environment supports them.
- **A-tier:** execution evidence—exact command, exit code, and observed test results or console output (not pseudocode). Note anything unverified or skipped.

### Merge Danger

- **Door:** two-way (cheap to roll back) vs one-way (destructive or hard-to-reverse).
- **Blast Radius:** scope of potential impact (e.g., layout shift, consumer breakages, mobile responsiveness).
