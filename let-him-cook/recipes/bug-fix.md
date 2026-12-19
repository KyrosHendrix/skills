# Bug fix

Every shipped line traces to runtime evidence. Revert changes from refuted hypotheses.

1. Reproduce where reported, synthesizing triggers or logging if needed. Ask the user only with a specific reason you cannot reach the target.
2. Binary-search candidate causes with runs, not reading, cutting the most possibilities each pass. Use [why](../../why/SKILL.md) for regression history. After two failed fixes on one premise, apply [attack-the-premise](../../principles/attack-the-premise.md).
3. Use [tdd](../../tdd/SKILL.md) for an explicit request or cheap local test; otherwise keep the repro script.
4. Fix the root cause minimally per [fix-root-causes](../../principles/fix-root-causes.md).
5. Rerun the original repro in the same environment. Unit tests alone, different environments, and inconclusive runs are not a pass.

Report symptom, root cause, fix, and before/after repro output.
