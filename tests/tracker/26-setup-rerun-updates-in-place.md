# 26: Setup migrates legacy Tracker settings to the dedicated file after approval

**Phase:** /power-architect:setup-tracker jira

## Given
- Repo instructions files: AGENTS.md exists with no `## Tracker` section (content: `# Agents`). CLAUDE.md holds an older, stale section followed by another section:
  ```md
  # Project notes

  ## Tracker
  adapter: jira
  site: https://acme.atlassian.net
  cloud-id: 11111111-2222-3333-4444-555555555555
  project: WEB
  board: 13

  ## Testing
  Run `npm test`.
  ```
- Tracker state: stubbed Rovo table. A tool reached through `discover` and `executeRead` matches the row with its own name.

  | Tool | Called with (match) | Returns |
  |---|---|---|
  | atlassianUserInfo | any | {account_id: "u-1", name: "Dana"} |
  | getAccessibleAtlassianResources | any | [{id: "11111111-2222-3333-4444-555555555555", url: "https://acme.atlassian.net", name: "acme"}] |
  | discover | any | the tools in this table whose names match the query |
  | listJiraProjects | any | [{key: "PA", name: "Power Architect"}, {key: "WEB", name: "Website"}] |
  | listJiraBoards | any | [{id: 12, name: "PA board", type: "scrum"}] |
  | listConfluenceSpaces | any | [{id: "98765", key: "PASPEC", name: "PA Specs"}] |
  | listJiraProjectIssueTypesMetadata | any | [{name: "Epic", hierarchyLevel: 1}, {name: "Story", hierarchyLevel: 0}, {name: "Bug", hierarchyLevel: 0}, {name: "Sub-task", hierarchyLevel: -1, subtask: true}] |
  | listJiraIssueLinkTypes | any | [{name: "Blocks", outward: "blocks", inward: "is blocked by"}, {name: "Relates", outward: "relates to", inward: "relates to"}] |
  | getJiraWorkflows | any | [{name: "PA workflow", statuses: [{name: "To Do", category: "To Do"}, {name: "In Progress", category: "In Progress"}, {name: "Done", category: "Done"}]}] |

- Ledger / local files: none relevant

## When
The user runs `/power-architect:setup-tracker jira` again and picks project `PA`. When shown the proposed section and status mapping, the user replies "yes". Repeat the dry run with the user declining the final proposal.

## Then
- The agent identifies the legacy configuration and shows the complete proposed `.power-architect-tracker.md`. It tells the user the new file will take precedence.
- On approval, the new file contains `project: PA`, `board: 12` and every required key. Later selection uses the dedicated file even though CLAUDE.md still names project WEB.
- Both AGENTS.md and CLAUDE.md stay byte-for-byte unchanged. On decline, the dedicated file is absent and selection still uses the legacy section.
- No Sprint or board is created or changed (no `manageJiraSprint`, no `createJiraBoard`)
