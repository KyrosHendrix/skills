# Bug fix

1. Reproduce where reported; binary-search with runs. After two failed fixes, apply [attack-the-premise](../../principles/attack-the-premise.md).
2. Use [tdd](../../tdd/SKILL.md) if requested or cheap; else keep repro script.
3. Fix root cause minimally ([fix-root-causes](../../principles/fix-root-causes.md)); revert refuted edits.
4. Rerun the original repro in the same environment, then finish with [Verify and ship](ship.md).

Report cause, fix, before/after output, and check results.
