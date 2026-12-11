---
type: bug
status: done
priority: mid
created: 2026-12-11
closed: 2026-12-11
---
# KPM012 Board columns are not the same height, short ones are hard to drop on

Each column is only as tall as its cards. A column with one card is almost all card, so the card is the only place to drop on. Make every column as tall as the tallest one, and at least as tall as the window.

- Cause: `#cols` has `align-items: start` in `kiss-pm/kiss.css`. Use `stretch`, and give the row a minimum height that fills the window under the header.
- The folded Done column should stretch too, so a drop on it stays easy.
- Check: with one card in Doing and six in Todo, drop a card on the empty space below the Doing card.

## Thread
- 2026-12-11 Claude: resolved. Columns stretch to the tallest one and fill the window. A drop on the empty part of a column works.
- 2026-12-11 Zel: moving an issue into a column with one issue, the only place to drop it is on that issue.
