# Project decisions

## One source for simulation rules

Keep the shared rules in [AGENTS.md](AGENTS.md). Claude Code can load the same file through the import in CLAUDE.md. This keeps changes to physics conventions, interface requirements and publishing rules in one place.

Use [STATUS.md](STATUS.md) for the current handoff. Keep lasting design decisions and their rationale here. Git history retains earlier handoffs.
