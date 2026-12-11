---
type: feature
status: done
priority: mid
created: 2026-12-11
closed: 2026-12-11
---
# KPM011 Paste a picture from the clipboard into an issue

**Zel: copy a screenshot, open any issue, press Cmd+V. Then tick the first box below or comment what happened.** It is built and passes with a simulated paste; a real Cmd+V in the Browser pane is the one thing Claude cannot press.

On an issue page, Cmd+V with a picture on the clipboard saves it as `issues/pics/KPM011-a.png` and adds it to the thread as a comment. A human can then show a bug with one screenshot instead of describing it.

- [x] First check that a paste of a picture reaches the page in the Claude app Browser pane. Not tested yet. If it does not, stop and say so here; dropping a file onto the page is the fallback.
- [x] `POST /api/issue/<ID>/pic` takes the raw bytes. PNG, JPEG, GIF or WebP only, checked by the first bytes, 10 MB at most. The server picks the next free letter.
- [x] The thread line is `- date Zel: ![](pics/KPM011-a.png)` plus any text typed in the comment box.

Cost: about 30 lines of Python and 20 of JavaScript. It is the first request that writes a file other than an issue, so the name is always made by the server, never taken from the page.

Related: KPM007 solves the same pain for Claude.

## Thread
- 2026-12-11 Claude: resolved. Zel pasted a screenshot with Cmd+V in the Browser pane: saved as KPM011-a.png and shown in the thread.
- 2026-12-11 Zel: ![](pics/KPM011-a.png)
- 2026-12-11 Claude: built. Paste and drop both save the picture and add the thread line. Tested with simulated events only, so it waits for one real Cmd+V from Zel.
- 2026-12-11 Claude: fits, with one open risk: paste in the Browser pane is untested.
- 2026-12-11 Zel: asked for it, only if it is not complex and works in the Claude app preview.
