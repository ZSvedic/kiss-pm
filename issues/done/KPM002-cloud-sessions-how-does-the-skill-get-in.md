---
type: decision
status: done
priority: low
created: 2026-12-10
picked: A
closed: 2026-12-10
---
# KPM002 Cloud sessions: how does the skill get into a repo?

Cloud sessions [do not read `~/.claude/skills`](https://code.claude.com/docs/en/skills) from your Mac. So the skill works locally today, and not in the cloud. No hurry: decide when you first need it there.

## Options
### A: Copy the skill into each repo
A copy in the repo's `.claude/skills/kiss-pm/`. Works everywhere. Each repo's copy must be updated by hand. **Recommended**, with a one-line copy command.

### B: Publish it as a plugin
One place to update. Needs a [plugin marketplace](https://code.claude.com/docs/en/plugins) repo and a setup step in every cloud environment.

### C: Stay local only
Nothing to build. In the cloud, Claude still reads the `issues/` files, but has no skill text and no tools.

## Thread
- 2026-12-10 Claude: resolved. The copy command is in SKILL.md (Setting up a repo) and in the README.
- 2026-12-10 Zel: picked A (Copy the skill into each repo).
- 2026-12-10 Claude: not known yet whether the board preview opens in a cloud session at all. See KPM004.
