# /power-architect:finish

Adapted from Superpowers `finishing-a-development-branch`. Announce: "I'm finishing this development branch."

1. **Verify tests.** Run the full suite. If anything fails, report the failures and stop; the options come only after a green suite.
2. **Detect the environment.** Capture `GIT_DIR`, `GIT_COMMON` (`git rev-parse --git-dir` / `--git-common-dir`, resolved to absolute paths), and `WORKTREE_PATH` (`git rev-parse --show-toplevel`) *now*, before changing directory.
   - Normal repo, or a worktree on a named branch → 3 options.
   - Detached HEAD → 2 options (no merge); the workspace is externally managed.
3. **Determine the base branch** the work forked from. If it isn't known, ask: "This branch split from <guess> — is that correct?"
   With a Tracker, capture `BASE_SHA` (`git merge-base <base> <branch>`) now, before any merge or push.
   `BASE_SHA` is a commit SHA, never the base branch name: Task commits are checked against `<BASE_SHA>..<branch>`, since after a merge the base branch holds them all. It comes from the local base branch; if origin already holds part of this branch, a Sub-task already shipped there may get a second `Shipped` comment (accepted).
4. **Present exactly these options** and wait. Integration is the user's decision.

   ```
   Implementation complete. What would you like to do?

   1. Merge back to <base-branch> locally
   2. Push and create a Pull Request
   3. Keep the branch as-is (I'll handle it later)

   Which option?
   ```

   For a detached HEAD: 1. Push as a new branch and create a PR · 2. Keep as-is.
5. **Execute the choice.**
   - **Tracker delivery gate for Merge or PR.** Before the first merge or push, use the spec ledgers under the main checkout and the captured `BASE_SHA` to identify every delivered spec using the same Task commit rule as `shipped`. For a tracked branch, stop and report if the worktree is dirty. Require `Verification: passed (HEAD <full SHA>)` for the current branch tip in each delivered spec ledger. Check those ledgers for pending or blocked `started` or `done` events. If any spec fails the gate, list every affected Spec Page Work Ref, the pending events and their block reasons, and the scoped verify command for each. Stop before merging, pushing or recording delivery. If no ledger identifies delivered specs, tell the user before integration that the branch is untracked. Keep and Discard do not use this gate.
   - **Merge:** from the main repo root, `git checkout <base>`, `git pull`, `git merge <branch>`, then run the tests **on the merged result**. If they fail, stop and leave the branch and worktree in place. If they're green, clean up the worktree (step 6), then `git branch -d <branch>`.
     With a Tracker, once the tests are green and before the cleanup, call `record(<Spec Page Work Ref>, shipped, <merge commit> base <BASE_SHA>)`: the evidence is the single string `<link> base <BASE_SHA>` (three arguments, no comma), the merge commit's link if the forge gives one, else its SHA. Make the call once for each spec that passed the delivery gate.
   - **PR:** `git push -u origin <branch>`, then find an existing open PR from this branch to the selected base. Reuse it, marking it ready if it is a draft. If none exists, open one following the repo’s PR template. Report the URL. **Keep the worktree** for PR feedback.
     With a Tracker, then call `record(<Spec Page Work Ref>, shipped, <PR URL> base <BASE_SHA>)` once for each spec that passed the delivery gate (see the [Tracker contract](tracker.md#recordref-event-evidence)).
   - **Keep:** report "Keeping branch <name>. Worktree preserved at <path>."
     With a Tracker, make no Tracker call, and tell the user nothing was shipped.
   - **Discard** happens only if the user explicitly asks. List the branch, commits, and worktree that will be deleted, and require them to type `discard`. Then clean up and `git branch -D`.
6. **Clean up** (merge or confirmed discard only). For a normal repo there's nothing to do. A worktree under `.worktrees/` or `worktrees/` is ours: `git worktree remove "$WORKTREE_PATH" && git worktree prune`. If removal is refused because of uncommitted files, **never use `--force`**: show the files and ask whether to commit, move, or delete them. Any other worktree belongs to the host, so leave it.

**With a Tracker**, `shipped` comments the delivery link on the Stories this branch delivered, and changes no status. The spec is the one in the first line of each ledger whose `Task` lines have commits in `<BASE_SHA>..<branch>` (one call per spec; none when no ledger covers them, and then say the branch is untracked). A Bug's ledger is not a spec. If `record` returns `queued`, carry on with the merge or PR, and tell the user the link comment is queued, not yet in the Tracker. Finish makes no `pull`.
`Local:` No Tracker call; do only what the steps above say.

Never force-push unless the user explicitly asks. A rejected push means the remote moved, so investigate.

Then recommend `/power-architect:retro` (optional).
