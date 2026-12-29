---
name: domain-modeling
description: "Build and sharpen a project's domain model: refine terms, edit GLOSSARY.md, or record architectural decisions in ADRs."
---

# Domain modeling

Use root `GLOSSARY.md` and `docs/adr/` unless `GLOSSARY-MAP.md` routes to a bounded context; keep context-specific glossaries and ADRs in their context (system-wide ADRs stay in root `docs/adr/`). Create files lazily.

## Terms

- Flag glossary conflicts immediately; quote both meanings and ask which applies.
- Replace overloaded terms with canonical names and stress-test relationships with edge cases.
- Qualify generic nouns (action, event, status, type) with their owning concept when they would mean two things in one context (**Message Action**, not **Action**); leave them bare across contexts.
- Check claims against code; surface mismatches before defining.

Update `GLOSSARY.md` inline using [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md). Exclude implementation notes, specs, and decisions.

## ADRs

Offer an ADR only when all three hold: (1) hard to reverse, (2) surprising without context, (3) real trade-off between genuine alternatives. Use [ADR-FORMAT.md](./ADR-FORMAT.md).
