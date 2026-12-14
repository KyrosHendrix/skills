---
name: domain-modeling
description: "Build and sharpen a project's domain model: refine terms, edit GLOSSARY.md, or record architectural decisions in ADRs. Reading vocabulary alone does not need this skill."
---

# Domain modeling

Actively sharpen the domain model as you design. Use root `GLOSSARY.md` and `docs/adr/` unless `GLOSSARY-MAP.md` routes you to a specific [bounded context](https://martinfowler.com/bliki/BoundedContext.html); in multi-context repos, keep context-specific glossaries and ADRs in each context and system-wide ADRs in root `docs/adr/`. Create files and folders only when needed.

## Settle terms as you go

- Flag glossary conflicts immediately. Quote both meanings and ask which applies.
- Replace vague or overloaded terms with canonical names. Does "account" mean Customer or User?
- Stress-test relationships with concrete edge cases. Can one Order have two Customers? Can someone cancel one line item?
- Cross-reference claims against code. If code cancels whole Orders while the user describes partial cancellation, ask which behavior defines the model.

Update `GLOSSARY.md` inline the moment a term settles, using [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md). Keep implementation details, working notes, specs, and decisions out.

## Record decisions selectively

Offer an ADR only when all three hold:

1. **Hard to reverse.** Changing course later would cost real work.
2. **Surprising without context.** A future reader will wonder why this path was chosen.
3. **Real trade-off.** Specific reasons drove the choice between genuine alternatives.

If any of the three is missing, skip the ADR. Write ADRs using [ADR-FORMAT.md](./ADR-FORMAT.md).
