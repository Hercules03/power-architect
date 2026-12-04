# 132: Finish checks every delivered spec at the exact verified HEAD

**Phase:** /power-architect:verify → /power-architect:finish

## Given
- A clean branch at commit H1 delivers Sub-tasks from two spec ledgers for PA-40 and PA-90. The confirmed base branch is `main`, and the merge base is B0. The ledgers contain the task commit ranges on the branch. There is an open draft PR from this branch to `main`. Both specs have a complete outline. All checks and acceptance criteria pass.
- PA-40 can be closed by verify. PA-90's final Done update initially returns queued and remains unsent until the stub becomes reachable again. Its ledger has no passing verification for H1.

## When
Verify both specs, then run finish and choose PR. Restore the Tracker, rerun verify for PA-90, and retry finish at H1. In an independent variation, advance the branch to H2 before retrying. In another, a required check fails on reverification of PA-40 at H1. In a third, PA-40’s Tracker closure succeeds but one of its Done Sub-tasks has no ledger completion line.

## Then
- Verify writes `Verification: passed (HEAD H1)` for PA-40 only. It reports the pending update for PA-90 and withholds the finish recommendation for that spec.
- Finish lists PA-90 and its pending Done update and stops before any push, merge, draft promotion or delivery comment. It gives `/power-architect:verify PA-90` as the next command.
- Once both specs have a passing marker at H1 and neither has pending Done updates, finish pushes the branch, marks the existing draft PR ready without creating a second PR, and records delivery for both specs.
- H2 invalidates both H1 markers for delivery. A failed reverification at H1 clears the earlier passing marker for the spec whose checks failed. A missing task line withholds PA-40’s marker and points to `/power-architect:build reconcile PA-40`.
