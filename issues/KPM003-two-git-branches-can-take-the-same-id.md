---
type: bug
status: todo
priority: low
created: 2026-12-10
---
# KPM003 Two git branches can take the same ID

Two branches (or worktrees) that each run `new` read the same `issues/NEXT-ID`, so both get the same number. Git merges this without a conflict, because both made the same change to that file.

**Today:** `list` and the board show a warning naming both files. The fix is by hand: rename the newer file and bump `NEXT-ID`.

**Idea:** a `renumber <file>` command that does the rename, the heading, the pictures and the counter in one step.

## Thread
