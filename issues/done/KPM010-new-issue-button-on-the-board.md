---
type: feature
status: done
priority: low
created: 2026-12-11
closed: 2026-12-11
---
# KPM010 New issue button on the board

A `+ New` button in the board header. It asks for type, title and an optional one-paragraph summary, then opens the new issue page.

Why: today a human can only file an issue by asking Claude or by hand-writing the file.

Keep it small:
- One new request, `POST /api/new`, that calls the `new()` the command line already uses. About 15 lines of Python and a small form in `board.html`.
- No body editor. Anything longer than the summary goes in as comments, or Claude fills it in.
- No new line in SKILL.md is needed, the button explains itself.

## Thread
- 2026-12-11 Claude: resolved. + New in the board header: type, title, optional summary. It opens the new issue page.
- 2026-12-11 Claude: fits. Plain form and one POST, nothing the Browser pane cannot do.
- 2026-12-11 Zel: asked for it, only if it does not make the skill complex.
