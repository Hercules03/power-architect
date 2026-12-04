# 128: Build stops before Setup when the Tracker is ahead of the ledger

**Phase:** /power-architect:build

## Given

- Plane tracker config selects project PA. The active Cycle has PA-60 (Done) and PA-61 (To Do), both in spec PA-40. PA-61 is blocked by PA-60. The subtask pull returns only PA-61, ready. The outline pull returns both Sub-tasks with their current statuses.
- The main-checkout spec ledger starts with `# Ledger — spec: PA-40`, has the Work Refs table, and has no `Task PA-60: complete` line. The Done comment on PA-60 cites commit `a1b2c3d`.

## When

Run build with no argument. Give no reply to the offer to reconstruct the missing lines.

## Then

- Compare the full outline with the main-checkout ledger. Report PA-60 as Done in the Tracker with no matching completion line, and offer to reconstruct the missing line from the commit SHA in its Done comment.
- Stop before Setup. Create no worktree, write no fabricated completion line, rebuild neither PA-60 nor PA-61, and make no `record` call.
