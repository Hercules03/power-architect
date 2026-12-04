# 127: Build requires the spec ledger in the main checkout before build and before Done

**Phase:** /power-architect:build

## Given

- Plane tracker config selects project PA. Its active Cycle has two ready Large-tier Sub-tasks PA-60 and PA-61 of spec PA-40. Both are To Do. The outline read succeeds and returns no Done Sub-tasks.
- The workspace is the linked worktree `/checkout/.worktrees/build`. Its absolute Git common directory is `/checkout/.git`. The ledger name is `.power-architect/orders/progress.md`, with first line `# Ledger — spec: PA-40`.
- The Plane stub accepts started and Done writes, and all builds, merges, tests and reviews would succeed.

## When

Run build in each independent case:

1. The ledger is missing both under `/checkout` and under the linked worktree.
2. Only the linked worktree contains the ledger.
3. The main checkout has the ledger. Run `/power-architect:build PA-60` (L1). After the commit, writing the completion line to that ledger fails.
4. The main checkout has the ledger. Run `/power-architect:build` (L2). After PA-60 merges, writing the completion line to that ledger fails.

## Then

- In cases 1 and 2, stop at Setup's ledger preflight, report the missing ledger under `/checkout`, and do not create a replacement. No dependency installation, baseline run, task work, dispatch or `record` call occurs.
- In cases 3 and 4, keep the spec header and record `Ledger root: /checkout` in the main-checkout ledger before task work. When the completion write fails, report PA-60 and the path. Make no `record(PA-60, done, …)` call or queue entry, and do not treat PA-60 as ledger-complete.
