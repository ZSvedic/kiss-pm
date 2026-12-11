# kiss-pm

A small [Claude Code skill](https://code.claude.com/docs/en/skills) for project management that lives inside your repo. It has one goal: **save human attention**.

![The kanban board](docs/board.png)

## Why
Claude often answers with a wall of text and a list of A/B/C choices. Answering that is project management by hand: nothing has an ID, nothing is saved, and choices are described in words where a picture would do.

Human attention is scarce and AI work is cheap. So the skill tells Claude to spend its effort on making things easy to take in and easy to answer.

## What you get
- **Issues are Markdown files** in `issues/`, kept in git with the code. Three types: bug, feature, decision.
- **Short IDs** like `HRN031`: quick to type, and unique enough to search for.
- **A kanban board** in the Claude Code preview pane. The first column, "Needs you", is your queue.
- **A page per issue.** A decision shows its options side by side, each with a picture and a Pick button.
- **Your clicks are saved** into the Markdown file and signed in its thread. Claude reads them with `git diff`.
- **You can add things too**: file an issue with + New, tick a `- [ ]` box, paste a screenshot into an issue.

![A decision with two options](docs/issue.png)

No online service and nothing to install. The tool is one Python 3 file.

## Install
```bash
git clone https://github.com/ZSvedic/kiss-pm.git
```
```bash
ln -s "$PWD/kiss-pm/kiss-pm" ~/.claude/skills/kiss-pm
```

Then open any repo in Claude Code and type `/kiss-pm`. On first use Claude sets the repo up: an ID prefix, a preview entry for the board, and two lines in `AGENTS.md`.

**Cloud sessions** cannot see skills on your machine. Copy the skill into the repo (run the same line again to update it):
```bash
mkdir -p .claude/skills && rsync -a --delete ~/.claude/skills/kiss-pm/ .claude/skills/kiss-pm/
```

## Commands
Claude runs these for you. You can run them too, from inside your repo:

| Command | What it does |
|---|---|
| `issues.py new decision "Title"` | Takes the next ID and writes a new issue file |
| `issues.py done HRN031 -m "outcome"` | Moves the issue and its pictures to `issues/done/` |
| `issues.py list` | Short table of open issues |
| `issues.py shot HRN031 http://localhost:5173/` | Saves a screenshot of that URL into `issues/pics/` (needs Chrome) |
| `issues.py renumber <file>` | Gives an issue a new ID, after two git branches took the same one |
| `issues.py serve` | The board at `/`, one issue at `/HRN031` |

The server answers only on your own machine and writes only inside `issues/`.

## In this repo
- [kiss-pm/](kiss-pm/): the skill. [SKILL.md](kiss-pm/SKILL.md) is what Claude reads; [issues.py](kiss-pm/issues.py) is the tool.
- [issues/](issues/): this repo's own issues, managed with the skill.
- [docs/](docs/): notes from the Claude Code tests that led to the skill.

## License
[MIT](LICENSE). The skill bundles [marked](https://github.com/markedjs/marked) (MIT) to draw Markdown.
