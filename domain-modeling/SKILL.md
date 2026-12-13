---
name: domain-modeling
description: "Refine domain terms, edit GLOSSARY.md or record architectural decisions in ADRs. Reading vocabulary alone needs no model change."
---

# Domain modeling

Use the root `GLOSSARY.md` and `docs/adr/` unless `GLOSSARY-MAP.md` routes you to a specific [bounded context](https://martinfowler.com/bliki/BoundedContext.html). In that case use its glossary and ADR directory. Keep system-wide decisions at the root. Create files and directories only when needed.

## Settle terms as you go

- Flag glossary conflicts immediately. Quote both meanings and ask which applies.
- Replace vague terms with precise alternatives. Does "account" mean the Customer or the User?
- Test relationships with concrete edge cases. Can one Order have two Customers? Can someone cancel just one item?
- Check claims against code. If the code cancels whole Orders but the user describes partial cancellation, ask which behavior defines the model.

Record each settled term immediately in `GLOSSARY.md` using [the glossary format](./GLOSSARY-FORMAT.md). Keep implementation details, working notes, specifications and decisions out.

## Record decisions selectively

Offer an [ADR](./ADR-FORMAT.md) only if all three hold:

1. Reversing the decision would cost real work.
2. Someone without today's context would wonder why.
3. Specific tradeoffs drove the choice between genuine alternatives.
