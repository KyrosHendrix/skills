# ADR Format

Live in `docs/adr/NNNN-slug.md` (increment highest existing number). Create `docs/adr/` lazily.

## Template

```md
# {Short title}

{1-3 sentences: context, decision, and why.}
```

Optional sections (only when valuable): **Considered Options**, **Consequences**.

## Updates

Code owns *what*; ADRs own *why*. When a decision reverses, write a new ADR listing the old one under Considered Options, then delete the old ADR (git preserves it). Delete any ADR failing the three-part gate in [SKILL.md](./SKILL.md).

## What qualifies

- Architectural shape, context integration patterns, or lock-in tech choices.
- Boundary/ownership rules ("Customer owns X; others reference by ID").
- Deliberate deviations from obvious defaults or non-code constraints (compliance, SLA).
- Non-obvious rejected alternatives likely to be re-proposed.
