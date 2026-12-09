\
# Backup and Rollback Safety

## Before edits
1. Inspect Git status.
2. If the worktree is clean, use a dedicated branch or checkpoint commit when practical.
3. If the worktree contains user changes, do not reset, stash, or overwrite them. Make a timestamped copy of the target resource outside the deployed resource tree.
4. Record changed file paths and optional hashes. Never record secret values.
5. Keep backups until the user chooses to remove them.

## Rollback
- Identify the exact resource and backup timestamp.
- Show the files and scope that would be restored.
- Ask for explicit confirmation.
- Prefer restoring only files changed by the Nexocheat run.
- Preserve files created or modified by the user after the backup unless the user explicitly approves overwriting them.
- Never use broad destructive Git commands automatically.
- If the backup is incomplete or ambiguous, stop rather than guessing.
