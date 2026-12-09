# First-use setup

Run this once per user before the first task, when the global agent instructions (Claude Code: `~/.claude/CLAUDE.md`, on Windows `%USERPROFILE%\.claude\CLAUDE.md`) have no section `## sci-text tools`, or have one whose "Set up for" line does not name `sci-text-writing`. The skill sci-text-research writes to the same section; ask only about tools that section does not list yet.

## Steps

1. **Find what is there.** Note the operating system. Check which tools below already work: their MCP tools in this session, `uv` and `git` on the path, a Zotero data folder (`~/Zotero`, on Windows `%USERPROFILE%\Zotero`), Obsidian.
2. **Ask once.** Show the table below with a column "found", say what each tool is for, and ask in one question which to install. Recommended ones are preselected; the user can take all, some or none.
3. **Install** the chosen ones by the instructions in [sci-text-tools](https://github.com/Santuzius/sci-text-tools), for the detected operating system. Run the commands yourself where you can; name the steps the user must do (installers, the Zotero plugin dialog). Ask whether the humanizer should use a word list of the user's own (`HUMANIZER_WORDLIST`, see the humanizer README). New MCP servers appear only in a new session: say so at the end.
4. **Companion skills.** Show the second table and ask which to install, and which of them to import. Say in the question what importing means: an installed skill loads only when a task matches its description, an imported one is loaded in every session (one `@` line in the global instructions), at the cost of a little context in each session.
5. **Record.** Show the full text of the section (template below) in the question that asks for approval, since the question dialog may be all the user sees, and write it to the global instructions file after the user agrees; extend an existing `## sci-text tools` section instead of adding a second one. Then continue with the task the user asked for.

The user can edit the section at any time; deleting it repeats the setup. Never ask again about a tool listed under "Declined".

## Tools for this skill

| Tool | What for | Recommendation |
|---|---|---|
| humanizer (`humanizer_analyze_german`) | Style pass (step 5 of the workflow): sentence lengths, burstiness, colons, semicolons, editable list of words that sound generated | recommended |
| Zotero | Holds the PDFs the claims are checked against; its `.bib` export leads to them; the author highlights the passages from the citation table there | recommended |
| Zotero MCP plugin | Search the Zotero library from the agent, also for sources not yet in the project's `.bib` | optional; searching the storage folder works without it |
| Obsidian | Reading citation tables and other Markdown reports: tables render, links show as their text only | recommended |

The humanizer needs uv and git. Searching and reading new sources is the job of the sci-text-research skill and its tools.

## Companion skills

| Skill | What for | Recommendation |
|---|---|---|
| temp-files-management | Where source texts, extractions and citation tables go | recommended, import |
| common-sense-communication | Short answers; judging the author's own text without rewriting what is right | recommended, import |
| do-not-reinvent-the-wheel | Verify facts about versions and tools; negative claims need evidence | recommended, import |
| sci-text-research | Finding and reading sources, adding new ones through the reference manager | recommended as a skill |
| source-citations | References in code comments, docstrings and notebooks | when the text comes with code |

Install: `git clone https://github.com/Santuzius/<name>-skill.git ~/.claude/skills/<name>`. Import: a heading and the import line in the global instructions, for example `## Scratch files` followed by `@~/.claude/skills/temp-files-management/SKILL.md`.

## Section to write

```markdown
## sci-text tools
Set up for: sci-text-writing (2026-12-09). Edit freely; delete this section to run the setup again.
- humanizer: style pass on whole files with `humanizer_analyze_german`; own word list in `C:\Users\…\Documents\ai_words.md`.
- Zotero: PDFs in `C:\Users\…\Zotero\storage`; project bibliographies carry the paths in their `file` fields.
- Obsidian: open citation tables from `temp/` there; use inline Markdown links.
Declined: Zotero MCP plugin.
```

Write one line per installed tool with what it is for and the actual paths found.
