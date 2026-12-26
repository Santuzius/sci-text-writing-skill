# sci-text-writing

An agent skill for writing and reviewing scientific prose (thesis chapters, papers, reports) against its sources. New or reworked passages follow its writing and style rules. In a review, the agent checks every cited sentence against the cited passage, flags and rewrites improper paraphrasing (including sentence-by-sentence translation), places citations and pinpoints so their scope is clear, and removes an AI-generated tone from the style. It reports the changed passages and a table of the cited passages, which the author can use to highlight them in the source PDFs.

Written for Claude Code; the `SKILL.md` format is also read by other agents.

## Contents

- `SKILL.md`: the review workflow.
- `reference/paraphrasing.md`: proper vs. improper paraphrasing, with a checklist and ways to rebuild a sentence.
- `reference/citations.md`: citation placement in numeric styles and pinpoints.
- `reference/abbreviations.md`: where abbreviations are defined (IEEE, APA, EASE) and the pitfalls of LaTeX acronym packages.
- `reference/table-format.md`: the citation table.
- `reference/writing.md`: rules for new or reworked passages, including results chapters and notation.
- `reference/style.md`: style rules, with a section on German prose. They are the fallback when no humanizer is used.
- `setup.md`: the first-use setup of tools and companion skills.

On its first use the skill asks which tools you want, helps install them and records the choice with the purpose of each tool in your global agent instructions (`~/.claude/CLAUDE.md`), so it does not ask again; see [setup.md](setup.md). The tools and their installation for Linux, macOS and Windows are in [sci-text-tools](https://github.com/Santuzius/sci-text-tools): a local humanizer with a German word list you can replace by your own, Zotero, and Obsidian for reading the citation tables.

For the style pass the skill works best with a humanizer, an MCP server or skill that measures sentence lengths and burstiness or flags typical AI vocabulary. If you decline one, the agent applies the manual rules instead. Besides the one in sci-text-tools, options include:

- [blader/humanizer](https://github.com/blader/humanizer): removes signs of AI-generated writing.
- [MohamedAbdallah-14/unslop](https://github.com/MohamedAbdallah-14/unslop): removes named AI writing tells, with a lint mode that audits without rewriting.
- [forjd/better-writing](https://github.com/forjd/better-writing): rewrites AI-sounding prose without inventing facts.

The skill expects source texts in `<temporary files>/sources/`. The companion skill [temp-files-management](https://github.com/Santuzius/temp-files-management-skill) defines that layout and how to extract PDFs and web pages into it; without it, the agent still follows the plain instruction.

## Installation

Clone the repository into the skills folder of your agent, under the skill's name:

```sh
git clone https://github.com/Santuzius/sci-text-writing-skill.git ~/.claude/skills/sci-text-writing
```

For a single project, use `<project>/.claude/skills/sci-text-writing` instead. Start a new session and check that `sci-text-writing` appears in `/skills`.

A symbolic link from `~/.claude/skills/sci-text-writing` to a clone elsewhere also works in recent Claude Code CLI versions, but discovery of linked skills has varied between versions and is reported not to work in the desktop app. If the skill does not appear, clone or copy it instead.

## Usage

Ask for a new passage or a review of a section, for example "Write a paragraph introducing quantile loss", "Review the citations and paraphrasing in chapter 2.3" or "Distill section 4 and check it against the sources". The agent loads the skill from its description. In Claude Code you can also call it directly with `/sci-text-writing`.

## License

MIT, see [LICENSE](LICENSE).
