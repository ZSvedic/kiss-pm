---
type: bug
status: done
priority: mid
created: 2026-12-11
closed: 2026-12-11
---
# KPM009 Issue page text is too small

Body text on the issue page is 14px. Make it 16px, the browser default and the usual advice for text people read.

Now, 14px:

![now](pics/KPM009-a.png)

Proposed, 16px:

![proposed](pics/KPM009-b.png)

| Text | Now | Proposed |
|---|---|---|
| body, lists, comments, buttons | 14px / 1.45 | 16px / 1.5 |
| `h1` title | 20px | 24px |
| `h2` section label (THREAD) | 13px | 14px |
| `h3` option name | 15px | 18px |
| code | 12.5px | 14px |

What others use:
- Browsers default to 16px. WCAG sets no minimum, it only asks that text survives 200% zoom.
- Material Design body: 16px (large) or 14px (medium). Apple: 17pt on iOS, 13pt on macOS.
- GitHub issues use 14px, so today's size is not wrong, only on the small side for reading.

All sizes are in `kiss-pm/kiss.css`. The 14px is set on `body`, which the board shares. Change only the issue page (`.issue`), the board cards stay as they are unless Zel asks.

## Thread
- 2026-12-11 Claude: resolved. Issue page text is 16px, title 24px, code 14px. The header row with the controls stays 14px so it fits one line. The board is unchanged.
- 2026-12-11 Claude: measured the sizes in the Browser pane, pictures show now and a 16px mock-up.
- 2026-12-11 Zel: text of the issue page is too small.
