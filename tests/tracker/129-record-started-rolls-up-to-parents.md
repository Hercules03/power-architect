# 129: Starting a Sub-task starts its To Do Story and Epic without moving Done parents

**Phase:** /power-architect:build PA-60

## Given

- Plane tracker config selects project PA with work-item spec storage. Large-tier spec PA-40 (To Do) has Epic PA-41, whose Story PA-50 is the parent of To Do Sub-task PA-60. The Story and Epic start To Do in the main run. Their current states and parent UUIDs come back from the stubbed item reads.
- The matching ledger exists under the main checkout and has no queued events or completed tasks. The stubbed item updates succeed and persist state.

## When

Run build through `record(PA-60, started)`. Replay the same event with the resulting tracker state. In independent runs from the original state, set both parents to Done, set the Story to In Progress and leave the Epic in To Do, or set only PA-60 to In Progress and leave both parents To Do.

## Then

- In the main run, the one `record(started)` call moves PA-60, PA-50 and PA-41 to In Progress before task work. Leave PA-40 in To Do. Replay writes nothing.
- With PA-60 already In Progress and its parents still To Do, move PA-50 and PA-41 only. Replay writes nothing after that repair.
- With both parents Done, only PA-60 moves. With the Story already In Progress, only PA-60 and PA-41 move. No comment or backward state transition is made in any run.
