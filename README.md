# let him cook

**A curated set of agent skills for Claude Code, Codex, and Cursor, where one agent does the work in one context.** Most skills are adapted from [Lauren Tan](https://github.com/poteto)'s [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills), plus [other sources](#where-it-came-from).

`let-him-cook` handles simple tasks directly, reads the matching recipe for reviews, changes, and shipping, and loads other skills only when needed.

```mermaid
flowchart LR
    T[Your task] --> R{let-him-cook}
    R -->|simple task| D[Answer or act directly]
    R -->|question| I[Investigation]
    R -->|defect| B[Bug fix]
    R -->|behavior change| F[Feature]
    R -->|reshape| X[Refactoring]
    R -->|slow| P[Performance]
    R -->|verdict| V[Review]
    R -->|commit / push / PR| S[Verify and ship]
    B --> B1[reproduce] --> B2[trace + why] --> B3[failing test] --> B4[root-cause fix] --> B5[rerun repro]
```

## The house rules

1. **One agent does the cooking.** Every skill runs inline. Subagents show up only when you ask for them, so a task never quietly multiplies its token bill.
2. **Proof beats opinion.** A fix starts from a repro, a feature ends on the real surface, a commit passes final-tree checks, and a review finding counts only when a run, a grep, or a quoted line proves it.
3. **No vendor lock.** No model slugs, no setup step. [HARNESSES.md](HARNESSES.md) maps every tool, model role, and path to Claude Code, Codex, and Cursor.

## Install & quick start

Clone into your harness's user skill folder (use an empty folder or back up yours):

| Harness | Command |
| --- | --- |
| Claude Code | `git clone https://github.com/KyrosHendrix/skills ~/.claude/skills` |
| Codex | `git clone https://github.com/KyrosHendrix/skills ~/.agents/skills` |
| Cursor | `git clone https://github.com/KyrosHendrix/skills ~/.cursor/skills` |

Want just one skill? Copy its folder, plus `HARNESSES.md`, `principles/`, and any linked sibling skills recursively. Update with `git -C ~/.claude/skills pull`. For multiple harnesses, clone once and symlink (`ln -s ~/.agents/skills ~/.claude/skills`, or `New-Item -ItemType SymbolicLink -Path "$HOME\.claude\skills" -Target "$HOME\.agents\skills"` on Windows with Developer Mode or an elevated shell).

Example: `/let-him-cook the checkout button double-charges on slow networks` — reproduces first, fixes root cause, reruns repro, and never commits/pushes/opens a PR unless asked. Call any skill directly (e.g. `/grill-me`, `/sdd`, `/dormammu`) or let the agent load it by description.

## The menu

| Group | Skill | What it does |
| --- | --- | --- |
| **Start** | [let-him-cook](let-him-cook/SKILL.md) | Sets task defaults and loads [recipes](let-him-cook/recipes/) when needed. |
| **Design** | [sdd](sdd/SKILL.md) | Writes or revises one spec with testable requirements, then stops. |
| **Design** | [grill-me](grill-me/SKILL.md) | Interviews you in rounds with multiple-choice options and recommendations. |
| **Design** | [domain-modeling](domain-modeling/SKILL.md) | Keeps project terms in `GLOSSARY.md` and hard-to-reverse decisions in `docs/adr/`. |
| **Prove** | [tdd](tdd/SKILL.md) | Writes the failing test first when cheap and obvious; skips when not. |
| **Prove** | [interrogate](interrogate/SKILL.md) | Attacks a change, keeping only findings a run proves. |
| **Prove** | [dormammu](dormammu/SKILL.md) | Runs a bounded review-and-fix convergence loop before committing, pushing, or opening a PR. |
| **Ship** | [pr](pr/SKILL.md) | Writes the PR title and body. |
| **Ship** | [no-comments](no-comments/SKILL.md) | Cuts comments that don't earn their place. |
| **Ship** | [unslop](unslop/SKILL.md) | Cuts AI tells from any writing. |
| **Ship** | [typescript-best-practices](typescript-best-practices/SKILL.md) | TS/TSX rules: discriminated unions, branded types, no `as`, boundary validation. |
| **Ship** | [python-best-practices](python-best-practices/SKILL.md) | Same type and boundary rules for Python 3.13 (`.py`/`.pyi`). |
| **Ship** | [rust-best-practices](rust-best-practices/SKILL.md) | Same type and boundary rules for Rust 2024 (`.rs`). |

The [principles](principles/) folder holds short rules (e.g., [fix-root-causes](principles/fix-root-causes.md), [prove-it-works](principles/prove-it-works.md)) linked only at steps that need them.

## Notes & tips

- **When not to use it:** if you want default subagent fan-out or Cursor-specific model routing, use [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) directly.
- **Subagents:** say "dispatch", "use subagents", "fan out", or "in parallel" for that task only (see each skill's **Dispatch** note).
- **Glossary & Codex:** most skills read `GLOSSARY.md` when present; each skill ships `agents/openai.yaml` with `allow_implicit_invocation: true`.

## Where it came from

| Source | Skills | What changed |
| --- | --- | --- |
| [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) ([Lauren Tan](https://github.com/poteto)) | [interrogate](interrogate/SKILL.md), [no-comments](no-comments/SKILL.md), [tdd](tdd/SKILL.md), [typescript-best-practices](typescript-best-practices/SKILL.md), [unslop](unslop/SKILL.md), [let-him-cook](let-him-cook/SKILL.md) (from `poteto-mode`), [principles](principles/) | Inline by default, no harness-specific config, relative links, on-demand recipes. |
| [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills) | [pr](pr/SKILL.md), [grill-me](grill-me/SKILL.md), [domain-modeling](domain-modeling/SKILL.md) | `pr` adds title rules; `grill-me` merges `grilling` inline with `(a)`/`(b)` recommendations; `domain-modeling` condensed. |
| [Theo Browne](https://github.com/t3dotgg/tstack/tree/main/skills/file-pr) & [Dex Horthy](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md) | [pr](pr/SKILL.md) | Title rules (`file-pr`) and `show-me` credit. |
| [GitHub Spec Kit](https://github.com/github/spec-kit) & [Kiro](https://kiro.dev/docs/specs/) | [sdd](sdd/SKILL.md) | EARS requirements and Given/When/Then format (no text copied). |
| This repo | [let-him-cook](let-him-cook/SKILL.md), [dormammu](dormammu/SKILL.md), [python-best-practices](python-best-practices/SKILL.md), [rust-best-practices](rust-best-practices/SKILL.md), [sdd](sdd/SKILL.md) | `dormammu` adds a bounded pre-ship review loop; Python/Rust mirror TS rules. |

[UPSTREAM.md](UPSTREAM.md) tracks upstream syncs and dropped pstack skills (`upstream` branch holds pstack as published). MIT licensed — root [LICENSE](LICENSE) covers this repo; [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) holds third-party notices.
