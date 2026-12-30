# skills

A curated list of useful Claude Code skills. To stay up to date, this repo links to the original sources instead of copying them.

## Skills

| Skill | Purpose | When to use | Type | Source |
|---|---|---|---|---|
| bestpaper-writing | Draft or rewrite the title, abstract, introduction, method, experiments, and figures of ML/CV papers, based on patterns from 60 CVPR/ICCV/NeurIPS award papers | Writing a paper from research notes, or strengthening an existing abstract | External | [Best-Paper-Writing-Skill](https://github.com/gulucaptain/Best-Paper-Writing-Skill/tree/main/skills/bestpaper-writing) |
| grill-me | Interview you in rounds about a plan or idea, with a recommended answer for each question, until every decision is settled | Shaping a research idea or experiment design; keeps no files. Also needs `grilling` | External | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) |
| grill-with-docs | Same interview, but also records terms in a glossary and decisions as ADRs | Planning inside an existing project, when you want a record of why each choice was made. Also needs `grilling` and `domain-modeling` | External | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs) |
| [writing-guide](writing-guide/SKILL.md) | Review a paper against the writing guide from Zhuang Liu's lab at Princeton, from structure, language, and citations to submission | Checking or polishing a draft | Wrapper | [writing-guide](https://github.com/zlab-princeton-internal/writing-guide) |
| [figure-guide](figure-guide/SKILL.md) | Create or review figures, plots, diagrams, tables, and captions, following the same lab's figure guide | Making or checking paper figures and tables | Wrapper | [figure-guide](https://github.com/zlab-princeton-internal/figure-guide) |

- **External**: already a skill. Install it from the source repo.
- **Wrapper**: the source is a document, not a skill. This repo has a small `SKILL.md` that reads the latest version each time it is used (requires internet access).

## Tools

Standalone programs that work with Claude Code. These are not skills, so follow each tool's own install steps.

| Tool | Purpose | When to use | Install | Source |
|---|---|---|---|---|
| rtk | Compress shell command output (tests, diffs, logs, builds) through a hook before the agent reads it, to use fewer tokens | Coding sessions that run many commands with long output | `winget install rtk-ai.rtk` (Windows) or `brew install rtk` (macOS/Linux), then `rtk init -g --agent claude` | [rtk](https://github.com/rtk-ai/rtk) |

## Install

Clone the source repo (for External) or this repo (for Wrapper), then copy the skill folder:

```bash
git clone <repo>
mkdir -p ~/.claude/skills
cp -r <repo-folder>/<skill-folder> ~/.claude/skills/
```

Review `SKILL.md` and anything in `scripts/` before installing.

## Update

- **External**: run `git pull` in the cloned repo, then copy the skill folder again.
- **Wrapper**: guide content is always current. Copy the folder again only if its `SKILL.md` changes.

If the source repo provides a plugin marketplace, you can install and update with `/plugin` instead.
