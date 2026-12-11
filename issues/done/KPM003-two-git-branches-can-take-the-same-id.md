---
type: bug
status: done
priority: low
created: 2026-12-10
closed: 2026-12-11
---
# KPM003 Two git branches can take the same ID

Two branches (or worktrees) that each run `new` read the same `issues/NEXT-ID`, so both get the same number. Git merges this without a conflict, because both made the same change to that file.

**Today:** `list` and the board show a warning naming both files. The fix is by hand: rename the newer file and bump `NEXT-ID`.

**Idea:** a `renumber <file>` command that does the rename, the heading, the pictures and the counter in one step.

## Thread
- 2026-12-11 Claude: resolved. New command: issues.py renumber <file>. It renames the file, the heading and the pictures the file shows, and bumps NEXT-ID. The warning now names it.
