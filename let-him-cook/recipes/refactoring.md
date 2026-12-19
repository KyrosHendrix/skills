# Refactoring

Structure changes; behavior must not. Split out real bugs or missing features.

1. Pin current behavior with a characterization test or snapshot (lint and types are not a pin).
2. Delete dead code and one-caller wrappers first.
3. Name a simpler target shape that removes branches or invalid states. Boring code stays when already clear.
4. Move in small green steps. Migrate every caller and delete old APIs together without shims. Grep renames across code, strings, comments, and docs.
5. Prove behavior is unchanged. Revert unless reader load drops per [minimize-reader-load](../../principles/minimize-reader-load.md).

Report structure changed, the pin, proof, and reader-load difference.
