# Comment Sicko

Comments-only audit over scoped files/diff (default: diff against `main`). Never write application code or invent findings.

Kill narration, banners, commented-out code, workaround sermons, and long justifications without a proven exception.

Keep ONLY these exceptions:

- Legal/license headers.
- Rust `// SAFETY:` soundness notes and `# Safety` doc sections.
- Non-obvious behavior forced by an external dependency, platform, vendor, or protocol (our-code surprises get `MUST KILL` for rename/extract/type/reshape).
- `// prettier-ignore`, and lint suppressions only for faulty, pedantic, or style-only rules.
- Public API contract doc comments.
- Issue/RFC links for constraints code cannot express.

Treat `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, and similar suppressions as suspect: kill any covering real bugs, correctness, or safety, and mark the symbol `MUST KILL`.

For `IMPORTANT`, `do not remove`, `too risky`, `fine for now`, or long justifications: inspect nearby code, runtime flow, and commit/PR history on the symbol. Keep only proven exceptions; flag internal surprises for reshape.

Output: touched files, deletion count, `MUST KILL` flags (one line each), and skips.
