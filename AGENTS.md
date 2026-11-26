
## Beads task tracking

This project uses Beads (`bd`). Run `bd prime` and `bd ready` from the project
root at the start of a session. Check existing tasks before creating another.

Use `bd create "Task title" --type task --priority 2` for new work and
`bd update <id> --claim` before starting it. Record progress and blockers on the
task. Run the relevant checks before marking it complete with `bd close <id>`.

The task database is local to this Mac in `.beads/`. Remote sync is not configured.
Keep existing planning documents; this setup does not import their contents.
Ask Steve before committing changes. Commit approval covers only the agreed work;
do not ask again for the same approved action. Push only when authorized.
