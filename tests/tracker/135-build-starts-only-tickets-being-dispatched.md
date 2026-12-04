# 135: L2 marks only the ticket about to dispatch, even when the work list already contains later waves

**Phase:** /power-architect:build

## Given
- A valid Plane configuration selects an active Cycle with Large-tier Sub-tasks PA-60, PA-61 and PA-62. All three are in Backlog. PA-60 blocks PA-61, and PA-61 blocks PA-62. Their parent Story and Epic are in Backlog.
- Their outline ids are `01`, `02` and `03`. The work-list pull returns all three in dependency order. The outline and main-checkout ledger are valid. Tracker writes, dispatches, merges and ledger writes are stubbed, with the last two completing only when specified below.

## When
Run build. Let the PA-60 merger finish first, then confirm the PA-60 ledger line. Pause before PA-61 finishes. In a variant, PA-62 has a legacy formatted `Blocked by:` paragraph containing `02, Other Spec ticket 08`. Let PA-61 finish in that variant.

## Then
- Reading and grouping the work list performs no started writes. Only PA-60 receives a started call and dispatch in the first wave. Its Story and Epic move to In Progress.
- After PA-60 merges but before its ledger line is confirmed, PA-61 and PA-62 remain in Backlog.
- Once PA-60's ledger line is confirmed, record started for PA-61 immediately before dispatching it. PA-62 stays in Backlog while PA-61 is running, and there is no second parent transition.
- In the legacy variant, resolve `02` to PA-61. PA-62 stays in Backlog and is never dispatched. Report the unresolved cross-spec blocker.
