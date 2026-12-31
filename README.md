# agent-file-skills

> **Agent Skills for files — organize folders, find duplicate files, and batch-rename. Offline, stdlib-only Python.**

**1 skill · 1 CLI · 0 dependencies · 100% offline**

[![GitHub stars](https://img.shields.io/github/stars/megaartaiking-cmd/agent-file-skills?style=social)](https://github.com/megaartaiking-cmd/agent-file-skills/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](tools/filetool.py)

AI agents are great at code, but a messy folder still means dragging files one by one, or writing a one-off script to find duplicates. This repo fixes that gap: a small Agent Skill (SKILL.md) plus a tiny Python CLI that organizes folders by file type, finds true duplicates by hash, and batch-renames files — in the terminal, on the user's own PC.

Works with Claude Code, Cursor, GitHub Copilot, Codex, Gemini CLI, and any agent that reads SKILL.md files.

## Why this exists

Agent Skills are the fastest-growing category on GitHub — small, composable skill bundles, one job per skill, install in one step. Files are what agents touch most, and there is no small, offline, agent-native way to tidy a folder or find wasted space without a heavy file manager.

This one is:

- **Agent-native** — a skill in the open SKILL.md format, one job, clear rules
- **Offline** — no upload, no cloud, files never leave the PC
- **Lightweight** — stdlib-only Python, no pip install, no heavy app
- **Safe** — organize and rename are dry-run by default. Duplicates are never deleted — the skill only shows the list

## Skills

| Skill | What it does | Command |
|---|---|---|
| `file-organize` | Organize, find duplicates, batch-rename | `filetool.py` |

The skill lives in `skills/file-organize/SKILL.md` — copy that folder into your agent's skills folder, or point your agent at this repo.

## Quick start

```sh
git clone https://github.com/megaartaiking-cmd/agent-file-skills.git
cd agent-file-skills

# 1. Make a demo folder to try the tool on
mkdir -p demo
cp examples/sample.txt demo/report.txt
cp examples/sample.txt demo/report-copy.txt

# 2. Find duplicates (dry run, nothing is changed)
python tools/filetool.py duplicates demo

# 3. Organize by extension (dry run first)
python tools/filetool.py organize demo
python tools/filetool.py organize demo --apply
```

No installation needed — Python 3.9+ is the only requirement.

## Usage

```sh
# Move files into folders by extension (dry run by default)
python tools/filetool.py organize ~/Downloads
python tools/filetool.py organize ~/Downloads --apply

# Find duplicate files by SHA-256 hash
python tools/filetool.py duplicates ~/Pictures
python tools/filetool.py duplicates ~/Pictures --recursive

# Batch-rename with a pattern (dry run by default)
python tools/filetool.py rename photos "IMG_{n:03d}.{ext}"
python tools/filetool.py rename photos "IMG_{n:03d}.{ext}" --apply
```

`{n}` is the number, `{name}` is the original name, `{ext}` is the extension. See [examples/commands.md](examples/commands.md) for all commands.

## How it works

1. You (or your agent) describe the job in plain words: "organize my Downloads folder".
2. The skill in `skills/file-organize/` tells the agent the exact workflow, the command to run, and the rules — dry run first, never delete duplicates, never touch system folders.
3. `tools/filetool.py` (stdlib-only Python) does the work locally and reports what moved, what would move, and what was skipped.
4. Nothing is uploaded. The work happens on your PC.

## Works with

- Claude Code
- Cursor
- GitHub Copilot
- Codex
- Gemini CLI
- Any agent that reads Agent Skills (SKILL.md)

Copy `skills/file-organize/` into your agent's skills directory, or ask your agent to read the SKILL.md file in this repo directly.

## FAQ

**Does it need the internet?**
No. After `git clone`, everything runs offline.

**Does it delete duplicate files?**
No — deliberately. It lists each duplicate set and the wasted space. You choose what to remove.

**What does organize do exactly?**
It moves files into folders by extension: images, videos, audio, documents, data, archives, and other.

**What if a rename target already exists?**
That file is skipped, and the tool says so.

**Will it organize my home folder?**
No — the skill says never to organize a home folder, system folder, or code folder without asking first.

**Will it run on an old PC?**
Yes — that is the point. It is a small Python script with no dependencies.

**Can I add a skill?**
Yes — copy `skills/file-organize/` as a template, write a SKILL.md with a clear name, description, workflow, and rules, and open a pull request.

## Contributing

Issues and pull requests are welcome. Keep skills small, one job per skill, with a tested command in `tools/filetool.py`. Please do not add dependencies — stdlib only.

## Safe cleanup workflow

Cleaning a real folder (for example `~/Downloads`) is safest in this order, because `organize` and `rename` are dry-run by default:

1. **See what is taking space:** `python tools/filetool.py tree ~/Downloads` shows file counts and sizes per folder, so you know where the mess actually is.
2. **Preview the tidy-up:** `python tools/filetool.py organize ~/Downloads` only prints the plan. Read it — if a file would land in the wrong type folder, stop here.
3. **Check duplicates before deleting anything:** `python tools/filetool.py dupes ~/Downloads` groups true duplicates by SHA-256 hash; the tool never deletes them, so you decide which copy to keep.
4. **Rename with a preview too:** `python tools/filetool.py rename ~/Photos --prefix trip` shows the new names first; add `--apply` only when the list looks right.
5. **Apply last:** re-run organize with `--apply`, then run `tree` again to confirm the folder now matches the plan you approved.

## Naming files so you can find them later

A folder stays searchable when every name answers three questions: when, what, and which version. A simple pattern that sorts well in any file manager is `YYYY-MM-DD_topic_v1.ext`.

For example:

- `IMG_4821.jpg` becomes `2026-12-31_lion-thumbnail_v1.jpg`
- `final final report.pdf` becomes `2026-12-20_client-report_v3.pdf`
- `download (2).zip` becomes `2026-11-05_backup-photos_v1.zip`

Use hyphens instead of spaces, keep the topic to two to four words, and only bump the version when the content actually changes — `v2` should mean a real revision, not just another copy. Putting the date first means alphabetical sorting is also chronological sorting, so the newest work is always at the bottom of the list.

Before renaming a whole batch, run the rename as a preview first — rename is dry-run by default in this tool — and read the old-to-new list carefully. If two files would collide on the same new name, the tool skips the clash rather than overwriting anything, so check the preview for skipped files and adjust the version or topic for those before you apply.

## License

MIT — see [LICENSE](LICENSE).

## More Agent Skills

More offline Agent Skills by the same author — one focused skill per repo:

- [agent-audio-skills](https://github.com/megaartaiking-cmd/agent-audio-skills) — Trim podcasts, normalize volume, extract audio from video
- [agent-csv-skills](https://github.com/megaartaiking-cmd/agent-csv-skills) — Clean, filter, summarize CSVs; convert to JSON and Markdown
- [agent-json-skills](https://github.com/megaartaiking-cmd/agent-json-skills) — Validate, format, flatten, query, and diff JSON
- [agent-markdown-skills](https://github.com/megaartaiking-cmd/agent-markdown-skills) — Markdown to HTML, table of contents, link check, word count
- [agent-git-skills](https://github.com/megaartaiking-cmd/agent-git-skills) — Commit messages, changelogs, repo health, branch cleanup
- [agent-text-skills](https://github.com/megaartaiking-cmd/agent-text-skills) — Summarize text, extract keywords, readability, dedupe
- [agent-sql-skills](https://github.com/megaartaiking-cmd/agent-sql-skills) — Explore SQLite, run queries, export to CSV
- [agent-video-skills](https://github.com/megaartaiking-cmd/agent-video-skills) — Edit video offline — trim, make Shorts, add titles, colour-grade
- [LiteCut Pro](https://github.com/megaartaiking-cmd/LIGHT-CUT-VIDEO-EDITOR) — lightweight offline video editor for Windows 10

---

**Keywords:** agent skills, AI agent files, organize files, find duplicates, batch rename, Claude Code skills, Cursor skills, offline file organizer, Python file CLI, duplicate finder


🔗 **New free skills:** [Universal Brain](https://github.com/megaartaiking-cmd/universal-ai-upgrade), [Viral Faceless Shorts Machine](https://github.com/megaartaiking-cmd/viral-faceless-shorts-machine), [Awwwards Website Designer](https://github.com/megaartaiking-cmd/awwwards-website-designer), [Faceless YouTube Automation](https://github.com/megaartaiking-cmd/faceless-youtube-automation), [Code Debugger](https://github.com/megaartaiking-cmd/code-debugger-incident-fixer) — more free AI skills on [Agensi.io](https://www.agensi.io) and https://github.com/megaartaiking-cmd

⭐ Star this repo if it helps you.
