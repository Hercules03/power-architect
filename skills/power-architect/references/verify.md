# /power-architect:verify

Adapted from Superpowers `verification-before-completion`. This applies in every phase, not only when the command is run.

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If you haven't run the verification command in this message, you can't claim it passes.

## The gate

Before claiming any status or expressing satisfaction:

1. **Identify** the command that proves the claim.
2. **Run** the full command, fresh and complete.
3. **Read** the full output: check the exit code and count the failures.
4. **Verify** whether the output confirms the claim. If not, state the actual status with the evidence. If so, state the claim *with* the evidence.
5. **Only then** make the claim.

| Claim | Requires | Not sufficient |
|---|---|---|
| Tests pass | test output showing 0 failures | an earlier run, "should pass" |
| Linter clean | linter output showing 0 errors | a partial check |
| Build succeeds | build command exiting 0 | the linter passing |
| Bug fixed | the original symptom now passes | code changed, assumed fixed |
| Regression test works | a red-green cycle verified (revert the fix → it MUST fail → restore → it passes) | a single passing run |
| Agent completed | the VCS diff shows the changes | the agent saying "success" |
| Requirements met | a line-by-line checklist against the spec | tests passing |

**Red flags:** "should", "probably", "seems to"; "Great!" or "Done!" before verifying; about to commit, push, or open a PR without verifying; trusting an agent's success report; a partial check.

## When the command is run

Re-read the spec (and plan or tickets), build a checklist of every requirement, verify each item with evidence, and report the gaps or confirm completion. Run the full test suite, plus typecheck, lint, and build where the project has them. In Local Files mode, then recommend `/power-architect:finish`. In Tracker mode, use the delivery gate below.

## Stories (with a Tracker)

With a Tracker, verify closes Stories, Epics and the Spec Page when their evidence and prerequisites are complete (see the [Tracker contract](tracker.md#pullscope-level)). For a hierarchical build, use the live outline and confirmed Done results in place of step 1. Apply steps 3 and 4 to the completed subtree and its eligible ancestors. Run step 2 and the delivery gate only when all the spec's Epics are confirmed Done, before closing the Spec Page. Verification of one Story or Epic writes no spec delivery marker. Use the Spec Page Work Ref the user gives. Without an argument, read it from the ledger's first line (`# Ledger — spec: <Spec Page Work Ref>`; if several ledgers name a spec, ask the user which).

1. **Pull first**, before any command is run: `pull(<Spec Page Work Ref>, story)` returns the spec's Stories that are not Done, in outline order, each with its Acceptance Criteria, its status, and whether all its Sub-tasks are Done (and which are not). Then `pull(<Spec Page Work Ref>, outline)`: the spec for the checklist above is read from it, not from a file. The checklist leaves out the Acceptance Criteria of any Story reported as having unfinished Sub-tasks (or no Sub-tasks planned): they are not run and not reported as passing.
   If a `pull` stops, stop the phase: run nothing, write nothing, and tell the user nothing was verified or written, and to re-run `/power-architect:verify` once the Tracker is reachable.
2. **Run the usual checks** (full suite, typecheck, lint, build, and the checklist above). Capture the current commit SHA and worktree status with `git rev-parse HEAD` and `git status --porcelain`. Before running checks, remove any previous `Verification: passed` entry for that SHA from this spec's main-checkout ledger so a failed or interrupted recheck cannot leave an earlier pass in force. If that removal fails, report it and stop. If any project-wide check fails, report it and stop before Tracker Done updates. If a spec requirement has a gap, report it and withhold the finish recommendation. Continue checking each Story below.
3. **Each Story from `pull`, one at a time.** Bugs are never part of it.
   - **Unfinished Sub-tasks.** The Story is not verifiable: report `N Sub-tasks unfinished (<Work Refs>)` (or `no Sub-tasks planned`), mark none of its criteria, and write nothing for it. Tell the user which Sub-tasks to build (run `/power-architect:build <Work Ref>` for each, or `/power-architect:build` for the active Sprint) and to run verify again.
     A Story whose Sub-tasks are In Progress because they were built inline or as a whole graph and their spec's final review has not passed (the spec ledger holds their `Task` line with no valid spec or task review marker after it) is "not verifiable yet; run `/power-architect:build` to finish its review", not a Sub-task to build again.
   - **Otherwise** the gate above applies to each Acceptance Criterion: identify the command or observable that proves it, run it fresh, read the output, and only then mark it passed.
   - **Every criterion passed:** call `record(<Story Work Ref>, done, <evidence>)`. `evidence` is one line per criterion: `<criterion text> — <command> → <result>`.
   - **Any criterion failed or can't be proven:** make no Tracker call for the Story. Report the gap: the criterion, its command and its output. Never call the Story done or complete.
   - **Already verified.** A repeat is judged on the criterion texts only, never on the commands or results, which a new session picks again: a `Verified` comment that already holds every criterion's text (the part before ` — `, as read in the Story) is not written again; only the move remains.
4. **Roll up Done.** After the Story loop, use the current membership and statuses from `pull(…, outline)`, plus Story Done calls confirmed by `record` in this run. For each open Epic with at least one member Story and all members confirmed Done, verify its approved outcomes and any integration checks across its Stories. Use the completed Stories as evidence for outcomes they prove and run fresh checks for any remaining Epic outcome. Call `record(<Epic Work Ref>, done, <evidence>)` only when those checks pass. Give one line per member Story in outline order: `<Story Work Ref> <title> — Done`. Include the command and result for any separate Epic check. Leave the Epic open if any member or Epic outcome is unfinished, unverifiable or gapped.
   When the spec has Epics and every Epic is confirmed Done, run the full spec checks if they have not already run on this commit in this phase. With no unfinished, unverifiable or gapped Story, Epic or spec requirement, call `record(<Spec Page Work Ref>, done, <evidence>)` if the Spec Page is still open. Give one line per Epic in outline order: `<Epic Work Ref> <title> — Done`. Count an Epic's Done call only if it returned `ok`.
5. **Record a delivery gate.** Once all checks pass, every current Sub-task, Story, Epic and the Spec Page are confirmed Done, and the spec has no pending or blocked `started` or `done` entry, confirm the worktree was clean and is still clean at the captured SHA. Confirm that each current Done Sub-task has a `Task <Work Ref>: complete` line in the spec ledger. If any is missing, list the Work Refs and recommend `/power-architect:build reconcile <Spec Page Work Ref>` before verifying again. Otherwise replace the spec ledger's verification entry with `Verification: passed (HEAD <full SHA>)`. Read it back before recommending `/power-architect:finish`. If the ledger is missing or cannot be written, report the path and withhold that recommendation. If the worktree changed or has uncommitted files, report that and ask for a fresh verify from the intended clean commit.
6. **If the gate is still open**, tell the user what to fix first and which Done updates are queued. To retry pending Tracker updates and confirm the roll-up, recommend rerunning `/power-architect:verify <Spec Page Work Ref>`.

`Local:` No Stories, no `pull` and no `record`. Do only what the section above the line says.
