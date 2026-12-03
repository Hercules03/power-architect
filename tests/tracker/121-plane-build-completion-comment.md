# 121: A Plane completion publishes evidence before Done

**Phase:** /power-architect:build PA-60

## Given

- Plane tracker config selects project PA with work-item spec storage. Its state UUIDs map to To Do, In Progress and Done.
- PA-60 is an In Progress Sub-task under PA-50. It belongs to the Small-tier spec PA-40 and is the only task in scope. The spec ledger has no completion or queue entry.
- The task passes its required review. Commit `a1b2c3d feat: show delivery status` adds a status badge to each order. The verified test is `npm test -- delivery-status` → `3 passed`. A verified screenshot labeled `Delivered order` is accessible at `https://artifacts.example.test/orders/delivered.png`.
- Plane's project and work-item reads succeed. The comment list for PA-60 is empty. In the main run, the comment create returns an ID and the submitted HTML. Setting the item's state returns Done.

## When

The review passes and the build records completion. Repeat the dry run independently with each variation:

1. Comment creation returns HTTP 403. After permission is fixed and the user resets the blocked queue entry for retry, comment creation succeeds.
2. Comment creation succeeds, then the status update times out. The next build can read the existing comment.
3. A queued completion is replayed after the item was moved to Done manually. The item still has no evidence comment.

## Then

- The ledger saves the accomplishment and screenshot URL before the completion call. The agent uses PA-60's internal UUID for the comment and state calls.
- Main run: exactly one comment appears on PA-60. It starts with `Done`, describes the delivered badge in an `Accomplished:` paragraph, records the commit and test result, and contains a clickable `Delivered order` screenshot link. The state update follows confirmation of that comment.
- Variation 1: no Done update follows the 403. The whole event remains in a single blocked queue entry with its reason. After the retry, one evidence comment and one Done transition are recorded.
- Variation 2: the queue retains the full evidence. Replay finds the existing comment and checks the state before updating it if needed. No duplicate comment is created.
- Variation 3: replay posts the missing evidence comment and confirms the existing Done state without writing it again.
