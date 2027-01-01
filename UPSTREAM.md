# Upstream

Ported from [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) by [Lauren Tan](https://github.com/poteto) (MIT, see `THIRD_PARTY_NOTICES.md`). Branch `upstream` stores `pstack/skills/*` and `pstack/LICENSE` at repo root (never edit by hand); `main` accepts changes only via PR from a task branch.

- **pstack base:** `https://github.com/cursor/plugins` (`pstack/`), last synced `eae858f` (2026-12-04).
- **Matt Pocock base:** `https://github.com/mattpocock/skills`, last synced `558baad` (2026-12-28).

## Rules every local edit follows

1. **Delegation is never the default.** Skills run inline; subagents spawn only when the user asks in the current session (`HARNESSES.md`), under a `**Dispatch** (only when the user asks)` note.
2. **No harness-specific config.** No Cursor model slugs, `pstack-models.mdc`, `generalPurpose`, `cloud_base_branch`, or `~/.cursor` paths. Name model roles and tool terms mapped in `HARNESSES.md`.
3. **Relative links between skills** (e.g., `[interrogate](../interrogate/SKILL.md)`), not bold names.

## Structural changes

| Upstream | Here | Why |
| --- | --- | --- |
| 24 `principle-*/SKILL.md` | `principles/<name>.md` (11 kept, no index) | Linked on demand; upstream edits go into `principles/<name>.md` by hand. |
| 13 `principle-*` (`build-the-lever`, `encode-lessons-in-structure`, `exhaust-the-design-space`, `experience-first`, `foundational-thinking`, `guard-the-context-window`, `laziness-protocol`, `migrate-callers-then-delete-legacy-apis`, `never-block-on-the-human`, `outcome-oriented-execution`, `redesign-from-first-principles`, `sequence-verifiable-units`, `subtract-before-you-add`) | Dropped | Repeats another skill/default or unlinked (`git rm` again on modify/delete conflict). |
| `automate-me`, `bro`, `how`, `in-your-own-words`, `no-prose`, `sharpen`, `why`, `ketchup`, `ketchup-video`, `make-bot-ui`, `poteto-help`, `poteto-mode`, `setup-pstack`, `reframe`, `architect`, `arena`, `benchmark-checklist`, `blast-radius`, `correct`, `create-formal-verification-skill`, `create-verification-skill`, `figure-it-out`, `maintain-formal-verification-skill`, `maintain-verification-skill`, `recall`, `reflect`, `show-me-your-work`, `statechart`, `swarm`, `teach`, `technical-writing` | Dropped | Replaced (`poteto-mode` -> `let-him-cook`, `setup-pstack` -> `HARNESSES.md`), consolidated (`how`/`why`/`no-prose`/`sharpen` -> `let-him-cook`/`interrogate`/`sdd`), or not wanted (`git rm` on conflict). |
| `pstack/agents/comment-sicko.md` / `poteto-agent.md` | `no-comments/references/comment-sicko.md` / dropped | Read inline; Cursor agent dropped. |
| Extra frontmatter (`disable-model-invocation`, etc.) | Only `name` and `description`; `<skill>/agents/openai.yaml` sets `allow_implicit_invocation: true` | Avoids harness invocation bugs; strip extra keys on merge. |
| `LICENSE` | Root `LICENSE` (Kyros Abas) + `THIRD_PARTY_NOTICES.md` | Keep `main`'s `LICENSE`; copy Lauren's notice updates to `THIRD_PARTY_NOTICES.md`. |
| Local (not from pstack) | `let-him-cook/`, `dormammu/`, `sdd/`, `pr/`, `grill-me/`, `domain-modeling/`, `python-best-practices/`, `rust-best-practices/`, `HARNESSES.md`, `UPSTREAM.md` | Inline recipes (`let-him-cook`), bounded review loop (`dormammu`), EARS specs (`sdd`), Matt/Theo `pr`, Matt `grill-me` (inline `(a)`/`(b)` + `GLOSSARY.md`) & condensed `domain-modeling`, TS-mirrored Python/Rust skills. |

## Local tweaks

Newest first:

- `verification loop`: adds `dormammu` and `let-him-cook/recipes/ship.md`; tightens `prove-it-works`, `pr`, and coding recipes with final-tree checks, staged/outgoing/PR snapshot matching, anti-flaky/pre-existing proof, and hard stop gates.
- `explain-the-number`: restored and linked from `let-him-cook/recipes/performance.md`.
- `all kept skills`: trimmed every skill folder (and all `.md` files to ≤100 lines); `let-him-cook` absorbs one-liners from `how`, `why`, `no-prose`, `sharpen`.
- `typescript-best-practices`: named bullets + condensed examples.
- `interrogate`: condensed brief/evidence, `GLOSSARY.md` terms, inline worktree dispatch without `arena`.
- `no-comments`: condensed 6 steps, preserves Rust `// SAFETY:`, deletes constraint comments only after an approved encoding passes.
- `tdd`: tighter steps, `GLOSSARY.md` naming, Matt Pocock's mock-drift guardrail (`5bcbaba`).

## Syncing pstack (Git Bash)

```bash
W=/tmp/pstack-sync && rm -rf $W && mkdir -p $W
git clone -q --depth 1 --filter=blob:none --sparse https://github.com/cursor/plugins $W/plugins
git -C $W/plugins sparse-checkout set pstack && git -C $W/plugins log -1 --format='%h %cd'
```

If newer than `eae858f`, import on `upstream` via a separate worktree (if `.git/info/exclude` ignores any local top-level folders, `git add` needs `-f`):

```bash
cd ~/.agents/skills && git worktree add $W/up upstream
git -C $W/up rm -rq . && cp -r $W/plugins/pstack/skills/. $W/plugins/pstack/LICENSE $W/up/
git -C $W/up add -fA . && git -C $W/up commit -m "chore(upstream): import pstack <sha>"
git worktree remove $W/up && git diff upstream~1 upstream --stat
git switch -c chore/sync-pstack main && git merge upstream
```

Conflicts: kept 11 principles merge via rename tracking (verify anyway); `git rm` dropped skills unless restoring; apply the 3 rules to new skills. Update last synced commit, push `chore/sync-pstack` and `upstream`, and PR into `main`.

## Syncing Matt Pocock's skills

Tracks `pr` (`skills/engineering/pr/` + Theo's `file-pr` titles), `grill-me` (`skills/productivity/grill-me/` + `grilling/`), and `domain-modeling` (`skills/engineering/domain-modeling/`):

```bash
W=/tmp/matt-sync && rm -rf $W && git clone -q https://github.com/mattpocock/skills $W
git -C $W log --oneline 558baad..HEAD -- skills/engineering/pr skills/productivity/grill-me skills/productivity/grilling skills/engineering/domain-modeling
```

Port diffs by hand keeping local tweaks and the 3 rules, then bump the base commit above.

## One clone

`~/.agents/skills` is the clone; `~/.claude/skills` and `~/.gemini/config/skills` symlink to it. Work and push from `~/.agents/skills`.
