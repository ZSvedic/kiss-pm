# Learnings: structured discussion with Claude (2026-12-10)

## The problem
Claude replies with long A/B/C lists. Replying "A: do this, C: why?" is project management in plain text: letters don't stay consistent, nothing has history, nothing gets resolved or archived, and UI choices are described in words instead of shown.

## What exists
- **Issue trackers for agents** (Backlog.md, Beads, pine, kanban plugins): built for long-lived tickets, not quick discussion. Popular ones are heavy; light ones have about 2 stars.
- **Online trackers** (GitHub Issues, Linear): best Claude integration, but online, slower, and away from the files.
- **Comment threads on text** (claude-review, markdown-claude-review, PostHog plan threads): closest to the idea. Small projects.
- **Visual decisions** (Deciboard): the only tool aimed at A/B/C walls. Tiny project.
- **Newsgroup quoting** (`>` quotes, reply under them, readers fold old quotes): the oldest answer to replying to many points. Claude's Reply button and some Claude Code mods do this in chat, but nothing is saved.
- **Mind maps** (Markmap, JSON Canvas): good for viewing a tree, with no discussion per node.
- **Other agent apps**: Antigravity has Google Docs-style comments on plans and screenshots. Codex has comments on diffs and browser pages. Cursor and Kiro have editable plans and task lists. None has resolved or archived threads.

## Tested in this chat
| Thing | Result |
|---|---|
| Reply button (quote part of Claude's reply) | Works. Quotes reach Claude as attachments. Not saved. |
| `discussion.md` with fixed IDs (T1, T2…) | Works, but long, no "what's new", no resolve. |
| Comment on a file sent in chat | Works. Claude sees the comment and selected text, but can't reply inside it. |
| Claude Doc with comment threads | Works best: threads, replies, resolve. Stored on claude.ai, not in the repo. |
| Widget buttons (sendPrompt) | A click sends "T2: A" as a chat message. |
| Images in AskUserQuestion | Question text is plain text; option preview renders Markdown but no images. |
| Images in step card | Raw Markdown shown. Doesn't work. |
| Image search | Shows web photos with text between them. Not your own images, can't click to choose. |
| Plan with images, comments on it | Only approve/reject came through; no comments arrived. |

## Where things live
- Chat-app tools (widgets, Docs, artifacts, comments): on claude.ai only.
- Claude Code tab tools (diff view with line comments, plan comments, Browser pane with element select, terminal, worktrees): local, in the repo.
- The two don't meet.

## Current best approach (for Hrneticka-flat OPEN-DECISIONS.md)
1. Keep decisions in the repo's Markdown file. Fixed numbers; a settled item is removed and its decision moves to the owning file and journal.
2. One heading per decision, not a table row. Each option's text sits right above its image. Short dated thread, newest first.
3. Images go in `decisions/`. On resolve, keep the chosen image with the owning file and delete the rest. Private site photos go in a git-ignored folder (the repo is public).
4. Use Claude Code's diff view to see what changed and comment on lines.
5. For a visual pick: Claude makes a small HTML page of option cards and opens it in the Browser pane; select a card and send feedback. Not yet tested.
6. Move electrician and site-visit lists to their own files.

## Still to test (in the Claude Code tab)
- Element select in the Browser pane on a local HTML file.
- Whether plan and diff comments reach Claude there.
- Whether images render in plan view or AskUserQuestion previews there.
