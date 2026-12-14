# let him cook

**A curated set of agent skills for Claude Code, Codex, and Cursor, where one agent does the work in one context.** Most of the skills are adapted from [Lauren Tan](https://github.com/poteto)'s [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills), and [the rest come from other places](#where-it-came-from).

You describe the task. `let-him-cook` sets how the agent works: it restates the goal, picks the recipe, runs the right skills in order, and tries to break the result before calling it done.

```mermaid
flowchart LR
    T[Your task] --> R{let-him-cook}
    R -->|question| I[Investigation]
    R -->|defect| B[Bug fix]
    R -->|new behavior| F[Feature]
    R -->|reshape| X[Refactoring]
    R -->|slow| P[Perf issue]
    R -->|verdict| V[Review]
    B --> B1[reproduce] --> B2[trace + why] --> B3[failing test] --> B4[root-cause fix] --> B5[rerun repro]
```

## The house rules

I don't have unlimited tokens. A skill that hands work to subagents pays for the same context again each time one of them loads it, so the cost multiplies fast on a single plan. These rules hold for every skill here, whatever its source.

1. **One agent does the cooking.** Every skill runs inline. Subagents show up only when you ask for them, so a task never quietly multiplies its token bill.
2. **Proof beats opinion.** A fix starts from a repro, a feature ends on the real surface, and a review finding counts only when a run, a grep, or a quoted line proves it.
3. **No vendor lock.** No model slugs, no setup step. [HARNESSES.md](HARNESSES.md) maps every tool, model role, and path to Claude Code, Codex, and Cursor.

## Install

Clone into your harness's user skill folder. Use an empty folder, or back up the one you have.

| Harness | Command |
| --- | --- |
| Claude Code | `git clone https://github.com/KyrosHendrix/skills ~/.claude/skills` |
| Codex | `git clone https://github.com/KyrosHendrix/skills ~/.agents/skills` |
| Cursor | `git clone https://github.com/KyrosHendrix/skills ~/.cursor/skills` |

Want just one skill? Copy its folder, plus `HARNESSES.md` and `principles/`, which most skills link to.

## Quick start

```
/let-him-cook the checkout button double-charges on slow networks
```

The agent restates the goal, names one recipe (here, Bug fix) and why, and opens a todo list of its steps. It reproduces the bug before touching code, fixes the root cause, and reruns the repro. A step it skips stays in the list as `skip: <reason>`. It never commits, pushes, or opens a PR unless you ask.

You don't need to remember the other skills. Call one by its slash command, like `/grill-me` or `/sdd`, or let the agent load it when a task matches its description.

## The menu

### Start here

| Skill | What it does |
| --- | --- |
| [let-him-cook](let-him-cook/SKILL.md) | The working style for every task: the order to work in, triggers, principles, when to act without asking, and how to reply. Picks the recipe that fits, then runs the skills below in order. |

### Understand it

| Skill | What it does |
| --- | --- |
| [how](how/SKILL.md) | Explains how code works, and where new code should live. |
| [why](why/SKILL.md) | Finds the reasons behind code, decisions, and regressions in commits and PR discussions, and looks further when those run thin. |
| [wait-what](wait-what/SKILL.md) | Re-explains a message that didn't land, with context and simpler English. |
| [in-your-own-words](in-your-own-words/SKILL.md) | Restates your goal to check the agent actually gets it. |

### Design it

| Skill | What it does |
| --- | --- |
| [sharpen](sharpen/SKILL.md) | Makes a task deeper, not bigger, and rewrites the prompt. |
| [sdd](sdd/SKILL.md) | Writes or revises one spec with testable requirements before any code, then stops. |
| [grill-me](grill-me/SKILL.md) | Interviews you in rounds with multiple-choice options and recommendations until every decision is settled. |
| [domain-modeling](domain-modeling/SKILL.md) | Keeps the project's terms in `GLOSSARY.md` and hard-to-reverse decisions in `docs/adr/`. |

### Prove it

| Skill | What it does |
| --- | --- |
| [tdd](tdd/SKILL.md) | Writes the failing test first when the target is cheap and obvious, and skips it when it isn't. |
| [interrogate](interrogate/SKILL.md) | Attacks a change, keeping only the findings a run proves. |

### Ship it clean

| Skill | What it does |
| --- | --- |
| [pr](pr/SKILL.md) | Writes the PR title and body. |
| [no-comments](no-comments/SKILL.md) | Cuts comments that don't earn their place. |
| [no-prose](no-prose/SKILL.md) | Cuts agent instructions that the code already says, and turns the enforceable ones into checks. |
| [unslop](unslop/SKILL.md) | Cuts AI tells from any writing. |
| [typescript-best-practices](typescript-best-practices/SKILL.md) | Type rules for `.ts` and `.tsx`: discriminated unions, branded types, no `as` casts, validation at the boundary. |
| [python-best-practices](python-best-practices/SKILL.md) | The same rules for `.py` and `.pyi`, written for Python 3.13. |
| [rust-best-practices](rust-best-practices/SKILL.md) | The same rules for `.rs`, written for the Rust 2024 edition. |

The [principles](principles/) folder holds short rules, such as [fix-root-causes](principles/fix-root-causes.md) and [prove-it-works](principles/prove-it-works.md). Skills link the one they need at the step that needs it, so none loads on its own.

## When not to use it

If you want subagents fanned out by default, or Cursor-specific model routing, use [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) as published. This repo drops both on purpose.

## Tips

**How do I get subagents?** Say "dispatch", "use subagents", "fan out", or "in parallel". The request covers that task only. Skills that can split work describe how in a **Dispatch** note.

**Does my project's glossary matter?** Yes. When the project has a `GLOSSARY.md`, most skills read it and name things with its terms. `domain-modeling` writes it.

**Can Codex load a skill without the slash command?** Yes. Each skill ships `agents/openai.yaml` with `allow_implicit_invocation: true`.

**Using more than one harness?** Clone once and symlink the other folders to it, so every harness reads the same files:

```bash
ln -s ~/.agents/skills ~/.claude/skills
```

```powershell
New-Item -ItemType SymbolicLink -Path "$HOME\.claude\skills" -Target "$HOME\.agents\skills"
```

On Windows, creating a symlink needs Developer Mode or an elevated shell.

**How do I update?** `git -C ~/.claude/skills pull`, with the path of your clone.

## Where it came from

A skill with more than one source appears in each of its rows.

| Source | Skills | What changed |
| --- | --- | --- |
| [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) by [Lauren Tan](https://github.com/poteto) | [how](how/SKILL.md), [in-your-own-words](in-your-own-words/SKILL.md), [interrogate](interrogate/SKILL.md), [no-comments](no-comments/SKILL.md), [no-prose](no-prose/SKILL.md), [sharpen](sharpen/SKILL.md), [tdd](tdd/SKILL.md), [typescript-best-practices](typescript-best-practices/SKILL.md), [unslop](unslop/SKILL.md), [why](why/SKILL.md). [let-him-cook](let-him-cook/SKILL.md) is adapted from `poteto-mode`. | Skills run inline, with no harness-specific config and with relative links between skills. `let-him-cook` follows the shape of `poteto-mode` (task order, triggers, principles, autonomy, reply style, and recipes) and runs inline. The [principles](principles/) come from pstack too. |
| [Matt Pocock](https://github.com/mattpocock)'s [skills](https://github.com/mattpocock/skills/tree/main/skills) | [pr](https://github.com/mattpocock/skills/tree/main/skills/engineering/pr) as [pr](pr/SKILL.md), [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) and [grilling](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) as [grill-me](grill-me/SKILL.md), [domain-modeling](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling) as [domain-modeling](domain-modeling/SKILL.md), and [wait-what](https://github.com/mattpocock/skills/tree/main/skills/productivity/wait-what) as [wait-what](wait-what/SKILL.md). | `pr` gains title rules. `grill-me` includes the body of `grilling`, uses `(a)`/`(b)` multiple-choice options with a recommendation, finds facts inline, and uses the project glossary. `domain-modeling` drops the directory trees and shortens the guidance, and `wait-what` is as published (minus extra frontmatter). |
| [Theo Browne](https://github.com/t3dotgg)'s [file-pr](https://github.com/t3dotgg/tstack/tree/main/skills/file-pr) | [pr](pr/SKILL.md) | Its title rules are part of `pr`. |
| [Dex Horthy](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md)'s `show-me` (Humanlayer) | [pr](pr/SKILL.md) | Credited as a source of `pr`. |
| [GitHub Spec Kit](https://github.com/github/spec-kit) and [Kiro](https://kiro.dev/docs/specs/) | [sdd](sdd/SKILL.md) | Uses their spec formats (EARS requirements, Given/When/Then scenarios). No text is copied. |
| This repo | [let-him-cook](let-him-cook/SKILL.md), [python-best-practices](python-best-practices/SKILL.md), [rust-best-practices](rust-best-practices/SKILL.md), [sdd](sdd/SKILL.md) | `python-best-practices` and `rust-best-practices` follow the rules of `typescript-best-practices`, with their own examples. |

[UPSTREAM.md](UPSTREAM.md) records the changes to pstack and Matt Pocock's skills, which pstack skills were dropped, and how updates get merged. The `upstream` branch holds pstack's skills as published.

## License

MIT. The root [LICENSE](LICENSE) covers this repo's own work. [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) holds the notices for [Lauren Tan](https://github.com/poteto), [Matt Pocock](https://github.com/mattpocock), and [Theo Browne](https://github.com/t3dotgg).
