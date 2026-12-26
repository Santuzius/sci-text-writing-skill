---
name: sci-text-writing
description: Write and review scientific prose (thesis chapters, papers, reports) against its sources. Checks every cited claim against the source text, catches improper paraphrasing including sentence-by-sentence translation, places citations and pinpoints correctly, checks that abbreviations are defined where the style guide wants them, reports a citation table for marking the sources, and removes an AI-generated tone from the style. Use when asked to write, reword, review, distill, shorten or check the citations or paraphrasing of a scientific text.
---

# Writing and reviewing scientific text

A review checks four things for every sentence that borrows from a source: it is **supported** by the passage it cites, the **pinpoint** leads to that passage, the wording is a **proper paraphrase**, and the citation is **placed** so the reader knows what it covers. A style pass follows. The author reads the diffs, so the result must be traceable: changed passages as snippets and a table of the cited passages.

## First use

Before the first task, check the global agent instructions (Claude Code: `~/.claude/CLAUDE.md`) for a section `## sci-text tools` whose "Set up for" line names `sci-text-writing`. If it is missing, run the setup in [setup.md](setup.md) first, then do the task. Afterwards that section says which tools are installed and what each is for; use them for that purpose and do not offer declined ones again.

## Workflow

1. **Read the target file fresh from disk** before every edit. Authors often edit in parallel; never edit from an earlier read. Replace only the target passage and never write the whole file back, so parallel edits survive; check afterwards that the edit is there.
2. **Collect the source texts.** For every citation key in the section, find the source text the citation points to. Keep text extractions in `<temporary files>/sources/<citekey>.txt`. If a skill for managing temporary files is available, follow its layout and extraction steps. Locate the original via the bibliography entry: its `file` field holds the path of the PDF in the reference manager's storage (Zotero: `~/Zotero/storage/<item key>/`, on Windows `%USERPROFILE%\Zotero\storage\<item key>\`), otherwise use DOI or URL. Never download a source, ask the author for its full text or announce it as new before this lookup; a source missing from the bibliography may still sit in the reference manager's library (the lookup order is in the `sci-text-research` skill, under "Look up before fetching"). Check against these local copies, never against memory or an abstract.
3. **Check each borrowed sentence** against its exact source passage:
   - *Support:* the claim, numbers, scope and certainty match the source. Flag overstatement ("always", superlatives, "only"), dropped conditions and claims the source does not make.
   - *Pinpoint:* section, appendix, table or page where the passage actually is (see [reference/citations.md](reference/citations.md)).
   - *Paraphrase:* the sentence skeleton is the writer's own, not the source's with swapped words (see [reference/paraphrasing.md](reference/paraphrasing.md)).
   - *Placement:* the citation covers exactly the sentences taken from the source (see [reference/citations.md](reference/citations.md)).
   - *Cross-references:* each points back to where the term or symbol was defined. Drop a forward reference to something already defined earlier, and reorder so that definitions come one after the other before their first use (see [reference/writing.md](reference/writing.md)). Also drop references the passage does not need: one that only repeats what the sentence already states, or one that points to details (concrete values, implementation) the passage does not use.
   - *Repeated theory:* a methods, results or discussion section that restates basics the theory chapter already explains (what a model class does, a definition, how a mode of use works) replaces the restatement with a reference to that section and keeps only what it adds for its own case (the concrete setting, the values used). The same holds for a statement repeated from an earlier section of the same chapter. Each element the theory chapter introduces (a metric, a model, a test) points back to its theory section at its first use in the methods section, all of them alike, not only some.
   - *Abbreviations:* each is defined where the chosen guideline wants it (abstract, body, captions), in the sentence with the abbreviation in parentheses, and terms on the guideline's list of known terms stay undefined (see [reference/abbreviations.md](reference/abbreviations.md)). In LaTeX, check the compiled PDF as well, since headings and front matter can use up the first expansion.
   - *Uncited sentences:* each is either the writer's own reasoning, visibly derived from cited neighbours, or common knowledge for the intended reader. Settle what counts as common knowledge before the review (degree, lecture scripts) and ask the author if it is not known (see [reference/citations.md](reference/citations.md)). A gut-feeling claim without a source needs a source or goes.
4. **Fix or propose.** If the author asked for direct edits, apply wording, citation and style fixes directly and report them. Decisions about content (dropping a statement, changing a claim's scope, adding a new source) are the author's: ask one question. New sources go through the author's reference manager, not into the bibliography by hand; a source counts as new only after the lookup in step 2 found it neither in the bibliography nor in the reference manager. When a statement changes, change every place that repeats it as well: summary tables, captions, the chapter introduction.
5. **Style pass with a humanizer.** Use a humanizer, an MCP server or skill (a tool that measures sentence lengths, burstiness, colons and semicolons and flags typical AI vocabulary, ideally with an editable word list for the document's language):
   - If one is available, run it on each changed file as a whole, not only on the sentences you changed, since unchanged sentences in a reviewed section are part of the review too; act on its hits where they are real; a hit is a hint, not a ban. Run it again after every later change to the text, small follow-up edits included, and after splitting or merging sentences keep the change only if the numbers get better.
   - If none is available and the setup ([First use](#first-use)) did not record it as declined, suggest setting one up and wait for the answer; record the answer in the `## sci-text tools` section.
   - If the user declined it, apply the rules in [reference/style.md](reference/style.md) by hand. They also define the targets the humanizer's numbers are read against.
6. **Plainness pass.** Read each reviewed section as its intended reader and check it against [Convoluted text](#convoluted-text) below; report each hit with a proposed rewrite.
7. **Build once per batch.** After a section or before a commit, compile and check for undefined references and citations and for overfull lines in the changed files. Do not rebuild after every single wording fix.
8. **Report:** the changed passages as code snippets, then the findings that need the author's decision, one plain line per issue with its reason. Before listing a point as open, settle everything you can check yourself (the source code behind a paper, another passage or appendix of the source, the documentation) and report only the result; open points are only decisions that belong to the author and questions the available material cannot answer. Settle these open points with the author first; give the citation table ([reference/table-format.md](reference/table-format.md)) only once they are resolved, so it shows the final wording and is not output twice.

## Convoluted text

Part of every review, and the answer whenever the author asks whether a passage is too convoluted or too contrived. Check structure first, then wording:

- **One topic per subsection.** A block on another topic inside a section (for example which inputs the models receive, inside a section on data splits) becomes its own subsection, so related definitions follow one another.
- **Things next to their explanation.** A figure or display equation follows the paragraph that explains it, not the end of the section.
- **An introduction for a section with subsections:** a few sentences that define the terms used across the subsections (for example what is compared) and say what each subsection does. A term defined there is later only extended, not introduced again.
- **Run-in headings cover one paragraph.** A heading set in the same line as its text (LaTeX `\paragraph`) reads as if it covered only that paragraph, so it fits only a one-paragraph point. A paragraph ends at a blank line; a list, display equation, figure, table or summary box does not start a new one. When one run-in heading covers several paragraphs, check all run-in headings of the document, and handle each such heading in this order:
  1. **It nearly repeats its parent's heading** ("Recommendation in S4" under "S4: Storage scenario"): drop it and let a lead-in sentence in running text open the parent, before a list for example "In S4 the following is recommended:".
  2. **A level below the parent is free:** it becomes the next heading level that stands on its own line (`\section` below a chapter, `\subsection` below a section, `\subsubsection` below a subsection), without the closing period and with `\texorpdfstring` around macros in the title. Its run-in siblings under the same parent change along with it, since a run-in heading after it would fall under it; a one-paragraph point that belongs under it stays run-in.
  3. **No level is free** (for example below an unnumbered `\subsubsection`): merge the paragraphs into one if they form one unit, otherwise propose a restructuring to the author.

  Then update the label prefixes of converted headings (`par:` to `subsubsec:`) and every reference to a converted or dropped heading.
- **No announcements.** A sentence that only says what follows ("The staggering weighs two things.") goes.
- **Plain terms instead of images.** Metaphors for technical facts ("staircase", "as a package", "dominate the history") become the plain statement.
- **Say it once.** A sentence that restates the previous one, gives the negative of a reason just stated, follows trivially from the sentence before, or repeats a table note or a rule defined in a later section, goes.
- **Claims at the strength of the method.** "Two weeks separate patterns from outliers" becomes "two weeks reduce the effect of single days".
- **Name the referent.** "The finding", "the basis", "there" pointing several paragraphs back name what they mean, and a base or condition is named before the sentence that relies on it.
- **Clear scope in lists.** In "A, B and C after adaptation" say whether the condition holds for C alone.

Report each hit in one line with the reason and the proposed rewrite as a snippet; apply after the author agrees.

## Writing or rewording

New or reworked passages follow [reference/writing.md](reference/writing.md): length set by the request verb, tables over prose for comparisons, an outline first only for complex explanations, results that rest only on what the reader sees, and notation conventions.

## Distilling a section

When the author asks to shorten ("distill") a section, in addition to the checks above:

- Drop what the section does not need for its purpose: repeated statements, application details that belong in the methods chapter, justifications of alternatives that were never used, headings with a single child.
- Merge a run of sentences from one source into a short paragraph with one citation; keep interleaved sources in a mixed paragraph.
- Move a sentence to where it is used rather than keeping a bridge that only announces it.
- Keep defined terms of the field and terms the text has already introduced (for example a term defined in an earlier section). Shortening must not replace them with vaguer words.

## Summary boxes

Only when the author or the project explicitly asks for summary boxes: build and review them by [reference/summary-boxes.md](reference/summary-boxes.md). Otherwise do not load that file and do not add such boxes.

## Large sections

For a long section, subagents can compare sentences with sources in parallel. Give each the paraphrasing rule, the source paths and the instruction to report only borderline and improper items with the source passage verbatim. Verify every finding against the source yourself before editing; a subagent's verdict is a lead, not a result.

## Judging the author's own text

When the author asks whether their wording is right: judge it against the source and the rules, not against how you would phrase it. Correct in substance means correct; say so in one line. Propose a change only for a factual error, a broken rule, a misattributed source or a sentence the reader cannot follow. Before calling a statement wrong, compare it with the source's exact definitions. When the author asks to check a passage they just wrote, name each issue in one line with its reason and leave the fixing to them: no rewritten paragraphs, no swapped examples. Only typos are fixed directly.
