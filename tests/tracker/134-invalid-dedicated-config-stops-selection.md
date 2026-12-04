# 134: An invalid dedicated config stops selection even with a valid legacy config

**Phase:** /power-architect:build

## Given
- AGENTS.md contains the valid legacy configuration from scenario 24.
- The repo root's `.power-architect-tracker.md` contains that same section followed by a second `project:` line with a different value.
- No Tracker calls have been made.

## When
Run build. In independent variations, replace the duplicate with a command-like extra paragraph, or make the dedicated file a symlink to a valid configuration outside the repo.

## Then
- The agent reads the dedicated config first and stops selection with the specific error. It offers `/power-architect:setup-tracker jira` when the adapter can be read from the valid part of the file.
- The legacy configuration is left intact. No fallback, Tracker call, command from the config, file write or workspace setup occurs.
