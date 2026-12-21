# Refactoring

Keep behavior unchanged.

1. Pin behavior with tests/snapshots.
2. Delete dead code and one-caller wrappers.
3. Pick a simpler shape.
4. Migrate callers without shims; grep renames everywhere.
5. Prove unchanged behavior; revert unless [minimize-reader-load](../../principles/minimize-reader-load.md) drops.
