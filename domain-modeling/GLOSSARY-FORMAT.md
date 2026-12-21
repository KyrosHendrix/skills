# GLOSSARY.md Format

```md
# {Context Name}

{1-2 sentences describing the context.}

## Language

**Order**:
{1-2 sentence definition of what it IS, not what it does.}
_Avoid_: Purchase, transaction

**Invoice**:
Payment request for an **Order**, sent to its **Customer**.
_Avoid_: Bill
```

## Rules

- Pick one canonical term; list rejected synonyms under `_Avoid_`.
- Bold cross-referenced glossary terms inside definitions.
- Include only project-specific domain terms, not general programming concepts.
- Group under subheadings only when clusters emerge.

## Single vs multi-context

- **Single context:** root `GLOSSARY.md`.
- **Multiple contexts:** root `GLOSSARY-MAP.md` lists each context's glossary path (`./src/<context>/GLOSSARY.md`), responsibility, and relationships. Infer the layout from existing files and create lazily; ask if ambiguous.
