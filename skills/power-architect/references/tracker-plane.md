# Plane and BookStack Tracker Adapter

Implements the [Tracker contract](tracker.md). Plane holds Epics, Stories, Sub-tasks, Bugs and their workflow state. BookStack holds the Spec Page (the PRD), its Plan section and Work Refs. The repository holds versioned Knowledge Docs and the execution ledger. See [Wiki pages](#wiki-pages) for publishing ADRs and runbooks on request.

## Install

1. Discover the configured `plane` and `bookstack` MCP tools. Use their live schemas and the workspace and site already configured in the client. Check connectivity with Plane `project` (`action: list`) and BookStack `get_books`. Verify that the work-item, state, cycle and comment actions below and the page read/create/update tools are exposed. If either connection or required capability is missing, report it and leave the repo config alone. The upstream [BookStack MCP server](https://github.com/ttpears/bookstack-mcp) runs with `npx -y bookstack-mcp`, `BOOKSTACK_BASE_URL` and `BOOKSTACK_ENABLE_WRITE=true` for publication. The API token also needs access to the selected book. Keep credentials in the MCP client.
2. List available projects and books, following pagination. Ask the user to select a project and a book, including a chapter only if they request one. If a list is empty, tell them which destination is needed. Create a destination only if requested. Confirm the BookStack base URL from the configured site or a returned book URL (for example `http://localhost:8081`). If the user selected a chapter, read it with `get_chapter` and verify the book before writing the configuration.
3. Read the selected project's `state` list. Propose To Do as the `backlog` and `unstarted` states, In Progress as `started`, and Done as `completed`. Confirm the mapping and preferred write target for each bucket. Use the backlog state first for To Do when one exists. Keep cancelled or unmapped states outside all buckets. Confirm any custom mapping explicitly.
4. Write or replace only the `## Tracker` section in the repo's AGENTS.md (CLAUDE.md if it already owns the section or is the only instructions file). On a switch from another adapter, check for existing tracked spec ledgers and unsent events under the main checkout's ledger root. If present, ask the user how to retain them and resolve pending events before switching. Their Work Refs belong to the old adapter.

```md
## Tracker
adapter: plane
project-id: <Plane project UUID>
project-key: <Plane project identifier>
bookstack-url: <BookStack base URL without trailing slash>
book-id: <BookStack book ID>
chapter-id: <optional BookStack chapter ID>
status-todo: <comma-separated Plane state UUIDs, first is the backlog write target>
status-in-progress: <comma-separated Plane state UUIDs, first is the write target>
status-done: <comma-separated Plane state UUIDs, first is the write target>
```

**Selection check.** Require all keys except `chapter-id`, a valid HTTP(S) base URL, numeric BookStack IDs, and nonempty, disjoint state lists. On failure name the invalid or missing keys. Before any publish, confirm that the configured project, state IDs, book and optional chapter are accessible and that the chapter belongs to the book. Re-run setup to repair a stale mapping.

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
| Spec Page | Use the stable Work Ref `<bookstack-url>/link/<page id>`. Resolve a same-site page URL via `get_pages` scoped to the selected book if a user supplies a slug URL. Verify `book_id` and, when configured, `chapter_id` on every page read. A user-supplied page must have the `## Work Refs` table. For a ledger-named partial publish, use the ledger's rows when the table is missing. |
| Spec Page body | `create_page` with `name`, `book_id`, optional `chapter_id`, and `markdown`. Read with `get_page` using Markdown and continue by offset if truncated. Update by page `id` with `update_page`, preserving unchanged sections exactly. If a human switched the page to the HTML editor, read its raw HTML and update in HTML with the same sections and table. |

## publish

Apply [publish(outline)](tracker.md#publishoutline), including its re-run approval, pairing, held items, and no-op rules. Publish only after the phase gate. All destinations and approved item assignments must be known before the first write.

1. **First spec.** Use `get_pages` in the configured book (and chapter if selected) to check for an exact title match. BookStack allows repeated page names, so report a match as a duplicate title before creating anything. Follow the contract's one retry with a different title or re-run using the explicitly chosen Spec Page. Create the Spec Page, then its Epics, then its Stories. Save each returned Work Ref for the ledger as soon as it is known. Use the page Work Ref for backlinks.
2. **Re-run.** Read the page and merge in any ledger rows missing from the table. Read the recorded work items and resolve parent UUIDs to Work Refs. Match Epics by name and Stories by sentence before matching outline ids. Apply the contract's comparison and redraft rules. Present the proposed changes and obtain the single re-run go-ahead before writing. Update eligible items in place with `workitem` → `update`, setting only changed `name`, `description_html` or `parent`. Compare comments before writing `Spec change not applied (item started)` or `Removed from spec`.
3. **Plan.** Read the same page and ledger, the Stories and any recorded Sub-tasks. Match Sub-tasks by title, then outline id. Compare the fields specified for the tier in the contract. Resolve additions and removals in the graph before writing. If any Sub-task is already recorded, show the change summary and apply the re-run approval rule. Create new Sub-tasks with the Story as parent, in dependency order so each blocker Work Ref is known when needed. Then update existing To Do Sub-tasks where approved fields or added edges changed. For started changes, dropped edges or removed tasks, compare existing comments and append only new evidence using the contract's rules. Use `Plan change not applied (item started)` for started changes and `Removed from plan` for removed tasks.
4. **Page update last.** Preserve the other phase's section. Write shared context, then `## Plan` if present, then the `## Work Refs` table with columns `outline id | kind | Work Ref | title`. Include the `spec` row, the items created for this spec and retained rows for removed items (outline id `—`). Keep rows of kinds the phase does not own. Skip the write when unchanged and no explicit redraft requires it.
5. **Partial failure.** Stop and report which writes succeeded, which failed and which were skipped. Return all known Work Refs for the ledger, including the page ID expressed as its Work Ref. Resume using the recorded page and rows. If a request timed out after transmission and its result is unknown, check in the selected BookStack location or Plane project for the specific attempted create before retrying it. Ask the user to resolve ambiguous matches. Never blindly repeat a create.

## pull

Replay pending events before reading the requested scope using the contract's queue order and failure rules. Read the configured project to check reachability first. Read BookStack whenever the result needs a spec. A missing page or item is an unknown Work Ref. If a call needed to assemble the result is unreachable, stop without returning a partial list for execution.

- **outline.** Read the Spec Page and merge its table with missing ledger rows. Read those Epics, Stories and Sub-tasks and resolve current state, parent and edge targets. Return the whole outline and its Scope Tier, shared context and Plan section.
- **story.** Start from that outline. For every unfinished Story, report its Sub-tasks that are outside the Done bucket. A Story without planned Sub-tasks has `no Sub-tasks planned`.
- **subtask.** A given Sub-task or Bug is the candidate; a Story gives its children (paginate the project's work items and match their parent UUID). For `sprint`, stop if no Cycle is active. In the chosen Cycle, take assigned Sub-tasks and Bugs, plus Sub-tasks of assigned Stories, deduplicated by UUID. Skip Done items. Get each Sub-task's spec and outline order from its page and table or ledger. Exclude a Sub-task with no published spec provenance and report it as blocked. Read each prerequisite's current state even when outside scope. Apply the contract's readiness and topological ordering rules, with Bugs last. A missing prerequisite blocks its dependent.

## record

Apply [record(ref?, event, evidence)](tracker.md#recordref-event-evidence). Use the configured project for all Plane writes. Respect the main-checkout queue, including older entries for the same ref. On unreachability, queue the entire event and return `queued`; replay checks current state and comments again. A permanent replay error is marked `[!]` and blocks only that item's later events. For stored `shipped` events, reuse the delivered refs already in the ledger.

- **started:** move to the first In Progress state unless already In Progress or Done.
- **done:** write the evidence comment first, then move to the first Done state if needed. For a Sub-task or Bug use first line `Done`, then the commit SHAs or PR link and the `tests:` line. Compare comments by first line and that evidence. For a Story already Done, skip the event. Otherwise use `Verified` and one line of evidence per Acceptance Criterion, deduplicating by the criterion texts.
- **note:** append the note unless the same content is already present.
- **defect with a ref:** append `Defect fixed in this item` and the supplied evidence once. Without a ref, page through the project's open Bugs and compare symptom and proven root cause before creating. Comment `Defect seen again` with the evidence once on a match. Otherwise create a Bug with symptom, reproduction, root cause and working-on ref (or state that there is none), in the configured backlog state and with no parent or Cycle.
- **shipped:** compute delivered Sub-tasks from the ledger completion lines and the supplied base SHA using the contract. Record their refs in `Shipped: <link> — base <sha> — Sub-tasks <ref>, <ref>` before any remote write. Read each delivered Sub-task's current parent Story and append `Shipped` plus the link once per distinct Story. Change no status.

## Wiki pages

When the user explicitly asks to look up or publish an ADR or runbook in BookStack, use the configured book or the destination they name. Use `get_pages` or `search_pages` for lookup and `get_page` for the content. On publication, use `create_page` with Markdown or `update_page` for a confirmed existing page, using the same editor format on update. Resolve duplicate titles before writing and include the source repository path or link when publishing from a file. Keep code-linked ADRs in version control. Report the page URL. The normal spec and plan phases publish only their Spec Page.
