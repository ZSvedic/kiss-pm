# Claude Code Desktop: What We Learned

Tried on a small todo app in this folder.

## Plan mode
- The plan is a plain Markdown file on your Mac, in `~/.claude/plans/`.
- You can select any text in the plan and comment on it. Sending the comments rejects the plan, and Claude rewrites it from them.
- Your comments aren't saved in the plan. They become part of the chat history, which is saved in `~/.claude/projects/`.
- Showing rich text works: headings, bold, tables, quote blocks, emoji.
- Images only show if you link them by a plain absolute path, like `/Users/you/pic.png`. `file://` links and embedded (data URI) images show blank.
- You can't comment on an image itself. Put a caption above each image and comment on that.
- Checklists show boxes you can't tick. They are only for display.

## Diff view (Changes pane)
- Shows what changed, and you can comment on single lines.
- You can only comment on changed lines. To comment on a whole Markdown file, make it a new file (and run `git add -N` on it, which marks it so git counts it as new).

## Code review
- I couldn't find a "Review code" button. Typing `/code-review` worked.
- Its findings show up on the code lines. Claude can then fix them and mark each one fixed or skipped.

## Browser pane
- Claude starts a local server and opens the app beside the chat.
- You can select an element on the page and type feedback. Claude gets the element's details plus a screenshot.

## Terminal
- Claude can run commands in a terminal tab that you can see and type in too.

## Side chat (⌘;)
- A separate chat that starts from this one.
- It is **not** read-only. It shares the same folder and can edit files.
- Nothing comes back to the main chat unless it sends a message on purpose.

## Worktree sessions
- A worktree is a second copy of the project on its own branch.
- A parallel session there can edit the same files without touching yours.
- Nothing reaches `main` until you choose to merge.
- **Use one when** the work is big, risky, or runs while you keep working. For a quick change, just do it in the main session.

## Tips
- Ask Claude to pause after each step if you want to try things yourself.
- If Claude sounds sure about a button or menu, check it. It can't see your screen.
