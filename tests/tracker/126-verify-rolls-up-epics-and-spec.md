# 126: Verify closes each fully verified Epic, then the Spec Page when every Epic is Done

**Phase:** /power-architect:verify PA-40

## Given

- Plane tracker config selects project PA with work-item spec storage. The outline has Spec Page PA-40 (To Do), Epic PA-41 "Order tracking" (In Progress) and Epic PA-42 "Notifications" (In Progress).
- PA-41 has Story PA-50 "Show delivery status" (Done) and PA-51 "Show estimated arrival" (In Progress). PA-42 has Story PA-52 "Send delivery alerts" (In Progress). All their Sub-tasks are Done. The spec ledger is in the main checkout with no queued event.
- The Plane stub returns current items and their parent links. Comment reads return existing comments (initially none). Comment creates return the written evidence with an ID. State updates return the new status and persist it in the stub.
- The full suite and all Story criteria pass unless the variation says otherwise.

## When

Run verify. In independent variations, fail one criterion of PA-52, leave one of its Sub-tasks unfinished, or make its Story Done call return queued without moving PA-52.

Also run with Project Page storage, using `plane-page:page-40` as the stubbed Spec Page Work Ref and the ledger header for that ref. Repeat that successful run with the recorded state.

## Then

- After the Story loop, call `record(PA-41, done, …)` with `PA-50 Show delivery status — Done` and `PA-51 Show estimated arrival — Done` on separate lines. In the main run also call `record(PA-42, done, …)` with `PA-52 Send delivery alerts — Done`.
- In the main run, after both Epics are confirmed Done, call `record(PA-40, done, …)` with `PA-41 Order tracking — Done` and `PA-42 Notifications — Done` on separate lines. Confirm the Done status and preserve the Spec Page body exactly.
- In each variation, PA-41 moves to Done. Make no Done call for PA-42 or PA-40, and leave their statuses as read.
- For Project Page storage, record `Spec Page: Done` and the two Epic evidence lines once in the spec ledger. Do not edit the Project Page. The next outline pull returns the Spec Page as Done, and the second verify makes no Done calls.
