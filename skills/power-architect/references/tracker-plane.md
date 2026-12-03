# Plane Tracker Adapter

Implements the [Tracker contract](tracker.md) with Plane for specs, plans, work items, workflow states and Cycles. The repository holds versioned Knowledge Docs and the execution ledger.

## Install

1. Discover the configured `plane` MCP tools and call `project` with `action: list`. Verify the required work-item, state, cycle and comment actions are exposed. List the projects and use the user's named project or ask them to select one.
2. Read the selected project's `state` list. Propose To Do as the `backlog` and `unstarted` states, In Progress as `started`, and Done as `completed`. Confirm the mapping and the preferred first state in each bucket. Use the backlog state first for To Do when available. Keep cancelled or unmapped states outside all buckets.
3. Select Spec Page storage for new specs. Probe `page` with `action: list` and the selected `project_id`. Use `page` mode when that read succeeds and the live schema exposes `retrieve`, `create` and `update`. If the tool is absent or the project API reports the Pages capability unavailable (such as a 404 after the project itself is verified), use `work-item` mode and explain that each spec will have a dedicated work item. For a permission, authentication or transient error, report the error and stop setup. Preserve the configured mode on repeat setup for the same project unless the user chooses a different one for new specs.
4. Write or replace only the `## Tracker` section in AGENTS.md (CLAUDE.md if it already owns the section or is the only instructions file). When changing adapter, project, or upgrading the old Plane configuration with `bookstack-url` and `book-id`, check for affected spec ledgers and queued events. If any exist, resolve pending events and confirm how to retain the old references before switching. For a legacy spec, keep its wiki page and use the previous adapter version to finish pending work or republish the approved spec to Plane explicitly. Never reinterpret old wiki URLs as Plane refs.

```md
## Tracker
adapter: plane
project-id: <Plane project UUID>
project-key: <Plane project identifier>
spec-storage: <page or work-item>
status-todo: <comma-separated Plane state UUIDs, first is the backlog write target>
status-in-progress: <comma-separated Plane state UUIDs, first is the write target>
status-done: <comma-separated Plane state UUIDs, first is the write target>
```

**Selection check.** Require these keys, a supported `spec-storage` value and nonempty, disjoint state lists. On failure name the missing or invalid keys and rerun setup. Before publishing, verify access to the configured project and states and, for a new spec in `page` mode, its Project Pages endpoint.

## MCP mappings

Use MCP only. Paginate lists until complete. Report permissions, rejected input and missing objects separately from transport and service outages. Treat tool-level errors as failures even if the MCP response itself arrived.

| Tracker data | Mapping |
|---|---|
| Work Ref | Plane's `PROJECT-N` identifier, using the configured project key and returned `sequence_id`. Resolve with `workitem` → `retrieve_by_identifier`; verify the returned project before use. Plane write arguments use internal UUIDs. |
| Epic, Story, Sub-task, Bug | Ordinary Plane work items. Use `workitem` → `create` with `project_id`, `name`, `description_html` and the default To Do state. Use native `parent` (UUID) for Story → Epic and Sub-task → Story. Classify published items by their kind in the Work Refs table and the final standalone `Kind: Epic`, `Kind: Story`, `Kind: Sub-task` or `Kind: Bug` paragraph in the description. For an existing user-owned Epic, validate the user's selection in the configured project and use its UUID without editing it. |
| Work item descriptions | Write HTML using paragraphs, headings, lists and links. Keep the Story sentence alone in its first paragraph, followed by `Acceptance Criteria`. Put `Spec Page: <Work Ref>` in a standalone paragraph on every spec-owned item. Keep Epic ADR links and the approved Sub-task content, including exact Small-tier files, interfaces and steps. Preserve unchanged HTML when updating; compare the extracted text and links using the contract's normalization. |
| Plan edges | Write standalone `Blocked by: <Work Ref>` and `Relates to: <Work Ref>` paragraphs on each dependent Sub-task, one per edge. A `Blocked by` target is the prerequisite. Read these paragraphs as the graph. This encoding works with the local Plane release, where the current MCP relation-definition action returns 404. Keep existing edges and deduplicate additions; a dropped edge stays and gets a held comment. |
| State and comments | `workitem` → `update` with `project_id`, `workitem_id` and `state` for status changes. Use `workitem_comment` → `list` then `create` with `comment_html` to append evidence once. HTML-escape content and use preformatted blocks for changes and test evidence. |
| Sprint | An active Plane Cycle. Use `cycle` → `list` with `project_id`; check returned start and end dates since the server may ignore the status filter. Select an unarchived cycle with both dates set whose dates include the current time, using the returned timezone for date-only bounds. If several are active, ask which one to use. Read its items with `cycle` → `list_workitems`. The Product Owner manages Cycle membership. Keep Cycle and Module operations read-only. |
## Spec Pages

Store the approved PRD, Plan section and Work Refs in one HTML body. Read the full body before editing and preserve unchanged sections.

- **Project Page.** Use `page` with `project_id` for `list`, `retrieve`, `create` and `update`. Create with `name` and `description_html` and update with `page_id` and `description_html`. Store the Work Ref as `plane-page:<page UUID>`.
- **Spec work item.** Create a root-level work item named `Spec: <title>` with a standalone `Kind: Spec Page` paragraph at the end of `description_html`. Use the default To Do state. Its Work Ref is its ordinary `PROJECT-N` identifier. Update its body with `workitem` → `update`. Keep it outside the execution queue, even if someone adds it to a Cycle or supplies its ref to build. Verify leaves its state alone. Keep the Epics as separate work items.
- **Resolve an existing spec by its ref.** A `plane-page:` ref uses Project Pages. A `PROJECT-N` ref uses the marked spec work item. For a Plane URL, extract the object identifier only after checking it belongs to the configured Plane instance and project, then verify membership by reading the object. Check for the Work Refs table on any user-supplied spec. A ledger-named partial publish can use its ledger rows when the table is missing. Always edit the original object, even if storage for new specs has changed. Report failures against that object so retries preserve its ref.

## publish

Apply [publish(outline)](tracker.md#publishoutline), including its re-run approval, pairing, held items, and no-op rules. Publish only after the phase gate. All destinations and approved item assignments must be known before the first write.

1. **First spec.** Check for an exact title match among Project Pages and marked spec work items in the configured project. In `work-item` mode, check Project Pages only when their list endpoint is available. Report a match as a duplicate title before creating anything. Follow the contract's one retry with a different title or re-run using the explicitly chosen Spec Page. Create the Spec Page, then its Epics, then its Stories. Save each returned Work Ref for the ledger as soon as it is known. Use the page Work Ref for backlinks.
2. **Re-run.** Read the page and merge in any ledger rows missing from the table. Read the recorded work items and resolve parent UUIDs to Work Refs. Match Epics by name and Stories by sentence before matching outline ids. Apply the contract's comparison and redraft rules. Present the proposed changes and obtain the single re-run go-ahead before writing. Update eligible items in place with `workitem` → `update`, setting only changed `name`, `description_html` or `parent`. Compare comments before writing `Spec change not applied (item started)` or `Removed from spec`.
3. **Plan.** Read the same page and ledger, the Stories and any recorded Sub-tasks. Match Sub-tasks by title, then outline id. Compare the fields specified for the tier in the contract. Resolve additions and removals in the graph before writing. If any Sub-task is already recorded, show the change summary and apply the re-run approval rule. Create new Sub-tasks with the Story as parent, in dependency order so each blocker Work Ref is known when needed. Then update existing To Do Sub-tasks where approved fields or added edges changed. For started changes, dropped edges or removed tasks, compare existing comments and append only new evidence using the contract's rules. Use `Plan change not applied (item started)` for started changes and `Removed from plan` for removed tasks.
4. **Page update last.** Preserve the other phase's section. Write shared context, then `## Plan` if present, then the `## Work Refs` table with columns `outline id | kind | Work Ref | title`. Include the `spec` row, the items created for this spec and retained rows for removed items (outline id `—`). Keep rows of kinds the phase does not own. On a spec work item, keep the kind marker after the table. Skip the write when unchanged and no explicit redraft requires it.
5. **Partial failure.** Stop and report which writes succeeded, which failed and which were skipped. Return all known Work Refs for the ledger, including the Spec Page Work Ref. Resume using the recorded page and rows. If a request timed out after transmission and its result is unknown, check the selected Plane project for the specific attempted create before retrying it. Ask the user to resolve ambiguous matches. Never blindly repeat a create.

## pull

Replay pending events before reading the requested scope using the contract's queue order and failure rules. Read the configured project to check reachability first. Resolve the spec in Plane whenever the result needs it. A missing page or item is an unknown Work Ref. If a call needed to assemble the result is unreachable, stop without returning a partial list for execution.

- **outline.** Read the Spec Page and merge its table with missing ledger rows. Read those Epics, Stories and Sub-tasks and resolve current state, parent and edge targets. Return the whole outline and its Scope Tier, shared context and Plan section.
- **story.** Start from that outline. For every unfinished Story, report its Sub-tasks that are outside the Done bucket. A Story without planned Sub-tasks has `no Sub-tasks planned`.
- **subtask.** A given Sub-task or Bug is the candidate; a Story gives its children (paginate the project's work items and match their parent UUID). For `sprint`, stop if no Cycle is active. In the chosen Cycle, take assigned Sub-tasks and Bugs, plus Sub-tasks of assigned Stories, deduplicated by UUID. Skip Done items. Get each Sub-task's spec and outline order from its page and table or ledger. Exclude a Sub-task with no published spec provenance and report it as blocked. Read each prerequisite's current state even when outside scope. Apply the contract's readiness and topological ordering rules, with Bugs last. A missing prerequisite blocks its dependent.

## record

Apply [record(ref?, event, evidence)](tracker.md#recordref-event-evidence). Use the configured project for all Plane writes. Respect the main-checkout queue, including older entries for the same ref. On unreachability, queue the entire event and return `queued`; replay checks current state and comments again. A permanent replay error is marked `[!]` and blocks only that item's later events. For stored `shipped` events, reuse the delivered refs already in the ledger.

- **started:** move to the first In Progress state unless already In Progress or Done.
- **done:** resolve the item's Work Ref to its UUID. Check for a matching comment using `workitem_comment` with `action: list`, `project_id` and `workitem_id`. Do this for Sub-tasks and Bugs even when already Done. Use first line `Done`, then an `Accomplished:` paragraph, the commit SHAs or PR link, the `tests:` line, and labeled screenshot links when supplied. Deduplicate on the heading and commit or PR and test evidence so a status retry preserves the original comment. For a Story already Done, skip the event. For any other Story, use `Verified` and one evidence line per Acceptance Criterion, deduplicating by the criterion texts.
  - If the comment is missing, call `workitem_comment` with `action: create`, the same UUIDs, and the HTML above as `comment_html`. Escape plain text and render screenshot URLs as links. Use the returned comment ID and body to confirm publication. If the response is inconclusive, list comments again and match the evidence before proceeding. A local ledger entry or status activity is insufficient evidence of publication.
  - After the comment is confirmed, use `workitem` → `update` to set `state` to the preferred Done state if needed. Return `ok` after confirming the Done state. If either operation is unreachable, queue the complete evidence, including summary and screenshot URLs, for replay. For a rejection or an unconfirmed result, retain the completion as `[!]` with its reason (update the same entry during replay), return `queued`, and report the item's blocked tracker update. A later retry first checks for the comment again. No status write follows a failed or unconfirmed comment.
- **note:** append the note unless the same content is already present.
- **defect with a ref:** append `Defect fixed in this item` and the supplied evidence once. Without a ref, page through the project's open Bugs and compare symptom and proven root cause before creating. Comment `Defect seen again` with the evidence once on a match. Otherwise create a Bug with symptom, reproduction, root cause and working-on ref (or state that there is none), in the configured backlog state and with no parent or Cycle.
- **shipped:** compute delivered Sub-tasks from the ledger completion lines and the supplied base SHA using the contract. Record their refs in `Shipped: <link> — base <sha> — Sub-tasks <ref>, <ref>` before any remote write. Read each delivered Sub-task's current parent Story and append `Shipped` plus the link once per distinct Story. Change no status.
