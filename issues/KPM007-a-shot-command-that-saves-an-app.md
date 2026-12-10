---
type: feature
status: todo
priority: low
created: 2026-12-10
---
# KPM007 A shot command that saves an app screenshot into issues/pics

Saving a picture was the hardest step for two of the three test subagents. Today Claude takes a `zoom` shot in the Browser pane and copies the saved file into `issues/pics/` (written in `SKILL.md`).

**Idea:** `issues.py shot <ID> <a|b|c> <url>` drives headless Chrome and writes `issues/pics/<ID>-a.png` itself. It uses a throwaway browser profile, so it cannot touch the app's saved data.

**Limit:** it only shows what a plain URL shows. A dialog that needs clicks first still needs the Browser pane.

## Thread
<!-- Newest first, one line each: - 2026-12-10 Claude: what happened. -->
