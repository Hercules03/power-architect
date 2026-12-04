# 130: The next-step footer hands off the right spec and its ticket can restore the Epic in a fresh session

**Phase:** /power-architect:to-spec → /power-architect:plan → /power-architect:build

## Given

- The approved Small spec describes one Story. The stub will return PA-40 for its new work-item Spec Page, PA-41 for its new Epic, and PA-50 for the Story. A different spec PA-90 already has a local ledger. Publishing the new spec writes its own ledger.
- The user chooses inline execution and the approved Small plan has one unblocked task. Publishing it creates PA-60, with parent PA-50 and `Spec Page: PA-40` in its description. The stub supports reading the Spec Page, outline and current parent links by Work Ref.
- PA-60 builds cleanly and its final review passes. The Story, Epic and full spec checks also pass in a clean worktree.

## When

Approve the spec with a new Epic named “Order tracking”, then run each recommended command in a fresh session without the previous conversation. Repeat build independently with the one-ticket alternative.

## Then

- The to-spec footer shows Spec Page PA-40 and Epic PA-41 and recommends `/power-architect:plan PA-40`.
- Plan reads PA-40 by its explicit argument without asking which ledger to use. Its footer shows PA-40 and PA-41 and recommends `/power-architect:build PA-50` for the Story, with `/power-architect:build PA-60` as the one-ticket alternative.
- Plan saves `Execution method: S2` in PA-40’s spec ledger. Build reads that choice and runs inline without choosing a method again.
- Build resolves PA-60 to PA-40 from its backlink and to PA-41 via its parent Story and the outline. It does not select work from PA-90 or the active Sprint. Its footer shows PA-40 and PA-41. The Story-scoped run verifies PA-50, rolls up PA-41 and PA-40 and recommends finish after the full spec gate passes. The standalone PA-60 alternative recommends `/power-architect:verify PA-40`.
