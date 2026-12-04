# 131: Build reconciles an all-Done spec and recovers only proven ledger entries

**Phase:** /power-architect:build

## Given
- A Plane spec PA-40 has Story PA-50 with PA-60 and PA-61, both Done in the active Cycle. The spec ledger under the main checkout has its header and Work Refs, but neither task line.
- Each task has a Done comment with its own locally available commit and successful test command and result. PA-60's commit is `a1b2c3d`; PA-61's is `b2c3d4e`. The stub exposes the current work items and their comments. Neither commit is attributed to another task.

## When
Run build for the active Cycle. Accept the offer to reconstruct the missing entries. Run again with `/power-architect:build reconcile PA-40`. In an independent variation, PA-61's only Done evidence is a PR URL without an identified commit. In another, the main-checkout ledger is entirely missing. In a third, both comments claim the same commit.

## Then
- The initial work list is empty, but PA-40 is reported in scope. Build pulls its outline and reports both missing task lines before Setup.
- After approval, read the Done comments and resolve the commits locally. Write one `Task <ref>: complete (commits <sha>..<sha>, recovered, tests: <command> → <result>)` per proven task in the main checkout. No worktree setup, task build or new Tracker record occurs. The repeat run adds no duplicate lines.
- With only a PR URL for PA-61, recover PA-60 and report PA-61 as unresolved. Offer no build continuation while the ledger is behind.
- When the ledger is entirely missing, create it under the main checkout with the matching spec header and outline Work Refs as part of the approved recovery. With a shared commit, report both tasks as unresolved and write neither.
