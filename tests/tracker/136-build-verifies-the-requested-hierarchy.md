# 136: Build a Spec, Epic or Story and verify the completed hierarchy

**Phase:** /power-architect:build <Work Ref>

## Given
- A tracked Large spec PA-40 has Epic PA-41 with Stories PA-50 and PA-51, and Epic PA-42 with Story PA-52. Their only Sub-tasks are PA-60, PA-61 and PA-62 respectively. They all start in the To Do bucket. The spec requires PA-60 and PA-61 in Wave 1 and PA-62 in Wave 2. PA-62 also depends on PA-61.
- The Tracker reads and writes succeed. No Sprint is active. The spec ledger exists, the worktree is clean between dispatches, and implementation, reviews and proving checks pass. Story, Epic, and Spec acceptance checks are independently available.

## When
Run build for PA-40. Run separately for PA-41 and PA-50, with the same starting state. In another Spec run, PA-50’s Story criterion remains unproven after the applicable fix pass. In another, begin with all tasks already Done and recorded in the ledger but the Stories open.

## Then
- A Spec build selects all three tasks through the outline without a Sprint. While Wave 1 is active, PA-62 stays To Do. Each Wave 1 Story is verified and closed after its task is confirmed Done. PA-41’s checks and closure follow both Stories. Wave 2 runs only after Wave 1 clears.
- After PA-62 is confirmed Done, verify PA-52, then verify PA-42, then run the full spec checks and close PA-40. Write the existing exact-HEAD verification marker only after the delivery gate passes. Make no merge or push.
- An Epic build for PA-41 builds PA-60 and PA-61, verifies their Stories and closes PA-41. It never builds or runs acceptance checks for PA-42 or PA-52. PA-40 stays open and no delivery marker is written.
- A Story build for PA-50 builds only PA-60 and verifies PA-50. PA-41 and PA-40 stay open because other Stories are unfinished.
- If PA-50 fails its criterion, keep it and PA-41 open. Keep the later wave open and report the gap. With already-Done tasks and matching ledger lines, verify the Stories and roll up without building a task again.
