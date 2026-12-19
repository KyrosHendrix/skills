# Upstream

Most skills here are a port of [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) by [Lauren Tan](https://github.com/poteto) (MIT, see `THIRD_PARTY_NOTICES.md`). This file records what the port changed, so an upstream update can be merged without losing local edits.

## Base

| Field | Value |
| --- | --- |
| Upstream repo | `https://github.com/cursor/plugins`, path `pstack/` |
| Last synced commit | `eae858f` (2026-12-04) |
| Git branch holding upstream as published | `upstream` |
| Git branch holding this folder | `main` (changes only through a PR from a task branch) |

The `upstream` branch stores `pstack/skills/*` and `pstack/LICENSE` at the repo root, so its paths match `main`. Never edit `upstream` by hand. It only receives new pstack snapshots.

## Rules every local edit follows

Rewrite any upstream change that breaks one of these. Don't copy it in as is.

1. **Delegation is never the default.** Skills run inline. A skill spawns subagents only when the user asks in the current session, per the Delegation section of `HARNESSES.md`. Subagent steps sit under a "**Dispatch** (only when the user asks)" note.
2. **No harness-specific config.** No Cursor model slugs, `pstack-models.mdc`, `generalPurpose`, `cloud_base_branch` or `~/.cursor` paths. Skills name a model role (judgment, fast, another family) and a tool term, and `HARNESSES.md` maps both per harness.
3. **Links between skills are relative paths**, such as `[how](../how/SKILL.md)` or `[fix-root-causes](../principles/fix-root-causes.md)`, not bold names.

## Structural changes

| Upstream | Here | Why |
| --- | --- | --- |
| 24 `principle-*/SKILL.md` skills | A `principles/` reference folder, one `<name>.md` per principle, with no index and no skill entry | Skills link the file they need at the step that needs it, so nothing loads on its own. Upstream edits to `principle-<name>/SKILL.md` go into `principles/<name>.md` by hand. |
| `principle-build-the-lever`, `principle-encode-lessons-in-structure`, `principle-exhaust-the-design-space`, `principle-experience-first`, `principle-foundational-thinking`, `principle-guard-the-context-window`, `principle-laziness-protocol`, `principle-migrate-callers-then-delete-legacy-apis`, `principle-never-block-on-the-human`, `principle-outcome-oriented-execution`, `principle-redesign-from-first-principles`, `principle-sequence-verifiable-units`, `principle-subtract-before-you-add` | Dropped | Each repeats another skill or the default behavior, or no step links to it. An upstream edit to one shows up as a modify/delete conflict. `git rm` it again. |
| `automate-me` | Dropped | Not wanted. |
| `bro` | Dropped | Replaced by Matt Pocock's `wait-what`. An upstream edit to it shows up as a modify/delete conflict. `git rm` it again. |
| `ketchup`, `ketchup-video` | Dropped | Not wanted. An upstream edit to either shows up as a modify/delete conflict. `git rm` it again. |
| `make-bot-ui` | Dropped | Not wanted. |
| `poteto-help` | Dropped | Help for pstack's Cursor setup. |
| `poteto-mode` | Dropped | [Lauren](https://github.com/poteto)'s personal working style, built on delegating to subagents. `let-him-cook` replaces it: inline recipes linked from a short entry point. |
| `setup-pstack` | Dropped | Writes Cursor's per-role model rule. `HARNESSES.md` replaces it. |
| `reframe` | Dropped | Not wanted. An upstream edit to it shows up as a modify/delete conflict. `git rm` it again. |
| `architect`, `arena`, `benchmark-checklist`, `blast-radius`, `correct`, `create-formal-verification-skill`, `create-verification-skill`, `figure-it-out`, `maintain-formal-verification-skill`, `maintain-verification-skill`, `recall`, `reflect`, `show-me-your-work`, `statechart`, `swarm`, `teach`, `technical-writing` | Dropped | Not wanted. An upstream edit to one shows up as a modify/delete conflict. `git rm` it again. |
| `pstack/agents/comment-sicko.md` | `no-comments/references/comment-sicko.md` | Read by `no-comments` instead of loaded as a Cursor agent. |
| `pstack/agents/poteto-agent.md` | Not ported | Cursor agent for `poteto-mode`. |
| (none) | `<skill>/agents/openai.yaml` | Codex skill metadata, added locally. |
| (none) | `HARNESSES.md`, `UPSTREAM.md` | Harness map and this file. |
| `LICENSE` ([Lauren Tan](https://github.com/poteto)) | `LICENSE` ([Kyros Abas](https://github.com/KyrosHendrix)), with [Lauren](https://github.com/poteto)'s notice in `THIRD_PARTY_NOTICES.md` | The root license covers this repo's own work. If a merge changes `LICENSE`, keep `main`'s version and copy any change to Lauren's notice into `THIRD_PARTY_NOTICES.md`. |
| (none) | `let-him-cook/` | Local skill, not tracked from pstack. The working style for every task, adapted from `poteto-mode`: keep defaults and skill triggers in `SKILL.md` and load individual playbooks from `recipes/` only when needed. Drops its subagent defaults, Cursor model slugs, and the playbooks built on delegation or PR automation (Babysit, Shipping, Autopilot, Eval, Worktree cleanup, Visual parity, forensics). Hillclimb folds into Performance. Does not run `no-comments` after every code change; it loads only when comment edits are requested. |
| (none) | `sdd/` | Local skill, not tracked from pstack. Writes or revises one spec with testable requirements, then stops. |
| (none) | `python-best-practices/`, `rust-best-practices/` | Local skills, not tracked from pstack. They follow the rules of `typescript-best-practices`, with their own examples. |
| (none) | `grill-me/` | Local skill, not tracked from pstack. Matt Pocock's `grill-me` with his `grilling` body merged in, `(a)`/`(b)` multiple-choice format, and fact-finding run inline. |
| (none) | `domain-modeling/` | Local skill, not tracked from pstack. Condensed from Matt Pocock's `domain-modeling`. It writes `GLOSSARY.md` and ADRs, and the skills in Local tweaks read the glossary. |
| (none) | `wait-what/` | Local skill, not tracked from pstack. Matt Pocock's `wait-what`, as published. Replaces `bro`. |
| `disable-model-invocation` and other extra frontmatter | Removed. `SKILL.md` frontmatter holds only `name` and `description`, and `openai.yaml` sets `allow_implicit_invocation: true` | Some harnesses fail to run a flagged skill. Remove the extra keys again when merging upstream edits. |

Folders that don't come from pstack: `pr` (combined from [Matt Pocock](https://github.com/mattpocock)'s `pr` and [Theo](https://github.com/t3dotgg)'s `file-pr`), `let-him-cook`, `sdd`, `grill-me`, `domain-modeling`, `wait-what`, `python-best-practices`, and `rust-best-practices`. The pstack sections here don't cover them. [Matt Pocock's skills](#matt-pococks-skills) tracks `pr`, `grill-me`, `domain-modeling`, and `wait-what`.

## Local tweaks

One line per skill changed beyond the rules above, newest first.

- `explain-the-number`: restored from the dropped principles, linked from `let-him-cook`'s Engineering list and performance recipe and `no-prose` Step 3. Replaces the `benchmark-checklist` link with an inline line.
- `how`: combines the read-only brief and explanation, reads `GLOSSARY.md` first when present and uses its terms.
- `typescript-best-practices`: replaces the rule table with named bullets linked to the existing examples. Treats `type-system-discipline` as optional background.
- `interrogate`: condenses the attack brief and evidence rules, uses `GLOSSARY.md` terms and inlines worktree dispatch and verification without `arena`.
- `no-comments`: condenses the intro and six steps, drops the link to `redesign-from-first-principles` and replaces `/architect` with an inline shape sketch. Preserves Rust `// SAFETY:` explanations of soundness and `# Safety` doc sections, even in long justifications or constraint comments.
- `no-prose`: tightens the four steps, runs Steps 1, 2, and 4 inline and puts the blinded ablation (Step 3) behind **Dispatch**. Inlines the `encode-lessons-in-structure` principle, drops the `poteto-mode` eval playbook link, and grades with a separate judge subagent instead of a model from another vendor.
- `sharpen`: tightens the four expert questions and uses `GLOSSARY.md` terms when present.
- `tdd`: tightens the test steps and guardrails and names the regression test with `GLOSSARY.md` terms when the file exists. Adds Matt Pocock's mock drift guardrail from `5bcbaba`.
- `why`: condenses the historical research brief and uses `GLOSSARY.md` terms when present.

## Checking for an upstream update

Run these from Git Bash. `$W` is a scratch folder outside the skills folder.

```bash
W=/tmp/pstack-sync && rm -rf $W && mkdir -p $W
git clone -q --depth 1 --filter=blob:none --sparse https://github.com/cursor/plugins $W/plugins
git -C $W/plugins sparse-checkout set pstack
git -C $W/plugins log -1 --format='%h %cd'
```

If the commit is newer than "Last synced commit", put the snapshot on `upstream` from a separate worktree. This keeps the live skills folder untouched until the merge. The worktree shares `.git/info/exclude`, which ignores every top-level folder, so `git add` needs `-f` there.

```bash
cd ~/.claude/skills   # or ~/.agents/skills
git worktree add $W/up upstream
git -C $W/up rm -rq . && cp -r $W/plugins/pstack/skills/. $W/plugins/pstack/LICENSE $W/up/
git -C $W/up add -fA . && git -C $W/up commit -m "chore(upstream): import pstack <sha>"
git worktree remove $W/up
git diff upstream~1 upstream --stat   # what upstream changed since the last sync
git switch -c chore/sync-pstack main
git merge upstream
```

When resolving conflicts:

- Git tracks the kept 11 principles as renames of `principle-<name>/SKILL.md` to `principles/<name>.md`, so it usually carries upstream edits across on its own. Check the result anyway.
- A modify/delete conflict on a dropped skill means upstream edited it. Read the change, then `git rm` it again unless you want it back.
- A new upstream skill arrives as a new folder. Apply the rules above before keeping it, and add it to the tables here.

Finish by updating "Last synced commit" in this file, committing, pushing both branches with `git push origin chore/sync-pstack upstream`, and opening a PR into `main`.

## Matt Pocock's skills

Four skills come from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT, see `THIRD_PARTY_NOTICES.md`). No branch holds his snapshots. Compare his files at the base commit and at his latest commit, then port the difference by hand.

| Field | Value |
| --- | --- |
| Upstream repo | `https://github.com/mattpocock/skills` |
| Base commit | `349eb10` (2026-12-18) |

| Ours | His source | What we changed |
| --- | --- | --- |
| `pr` | `skills/engineering/pr/` | Adds a Title section with the title rules from [Theo](https://github.com/t3dotgg)'s [file-pr](https://github.com/t3dotgg/tstack/tree/main/skills/file-pr), and the description says "title or body". |
| `grill-me` | `skills/productivity/grill-me/` and `skills/productivity/grilling/` | `grill-me` is his one-line stub, so our `SKILL.md` condenses `grilling` into one round with an example. Formats each question with `(a)`/`(b)` multiple-choice options and an explicit recommendation. Facts get looked up inline, with the sub-agent behind a **Dispatch** note. Adds the `GLOSSARY.md` line. |
| `domain-modeling` | `skills/engineering/domain-modeling/` | Replaces directory trees with placement rules and shortens the term and ADR guidance. |
| `wait-what` | `skills/productivity/wait-what/` | None beyond the frontmatter rule. Files are LF. |

To check for an update:

```bash
W=/tmp/matt-sync && rm -rf $W && git clone -q https://github.com/mattpocock/skills $W
git -C $W log --oneline 349eb10..HEAD -- skills/engineering/pr skills/productivity/grill-me skills/productivity/grilling skills/engineering/domain-modeling skills/productivity/wait-what
git -C $W diff 349eb10..HEAD -- <his source path>
```

Port each change into our skill and keep what the table says we changed. Apply the three rules above to new text. Then set "Base commit" to his latest commit. A new skill of his that we take gets a row here.

## One clone

`~/.agents/skills` is the clone. `~/.claude/skills` and `~/.gemini/config/skills` are symlinks to it, so Claude Code, Codex, and Gemini read the same files. Work and push from `~/.agents/skills`; there is nothing to sync afterward.
