---
type: feature
status: done
priority: mid
created: 2026-12-15
closed: 2026-12-15
---
# KPM014 Copy buttons: issue ID on cards, ID and title on the issue page

A small copy icon so an issue can go into the chat in one click. On the board each card gets one; on the issue page there is one after the ID and title. A short "Copied" hint shows after each click.

- [x] Board: small copy icon at the top right of every card. Copies the ID, for example `KPM014`. Clicking it does not open the card.
- [x] Issue page: copy button after the ID and title. Copies the ID and the full title, for example `KPM014 Copy buttons: ...`.
- [x] Both put one blank line in front of the copied text, so it lands on its own line when pasted.
- [x] Both show a short "Copied" hint next to the button that fades after a second or so.

Board card and issue page right after a click:

![Board](pics/KPM014-a.png)

![Issue page](pics/KPM014-b.png)

## Thread
- 2026-12-15 Claude: resolved. Copy icon on every card copies the ID; copy button after the title on the issue page copies ID and title; a line break goes in front; a Copied hint fades.
- 2026-12-15 Claude: Built. A copy puts a line break, then the text, on the clipboard (checked with pbpaste).
- 2026-12-15 Claude: Filed at Zel's request. Copy plus paste is the only way today to get text from the Browser pane into the chat.
