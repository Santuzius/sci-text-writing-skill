# Citation table

The author uses this table to find and highlight the cited passages in the source PDFs. Write the headings and notes in the language of the document under review.

Heading `## Passages to mark (<section label>)`, then one line: "Pages refer to the PDFs in the reference manager. Where a cell holds one number, the printed page equals the PDF page."

German wording: heading `## Stellen zum Markieren (<label>)`, line "Die Seiten beziehen sich auf die PDFs in der Literaturverwaltung. Wo eine Zelle nur eine Seitenzahl hat, ist die gedruckte Seite gleich der PDF-Seite.", columns "Satz in <file>", "Cite im Text", "PDF / gedr. Seite", "Abschnitt", "Zu markieren (Wortlaut)", entries "ebd.", "kein Cite", "eigene Folgerung", "Webseite", "Webbuch, Kap. N".

| Sentence in <file> | Citation in text | PDF / printed page | Section | Passage to mark (verbatim) |
|---|---|---|---|---|
| Self-consumption is the share of … the owner uses directly. | Luthander et al. 2015, Sec. 1 and 1.1 | 2 / 81 | 1 | "Self-consumption is in this paper defined as …" |
| Raising it pays off when … | ibid. | 2 / 81 | 1.1 | "since the FiT fell below the retail price …" |
| Only consumers with … can use this. | no citation | – | – | own conclusion |

- **Sentence:** the wording of the text itself (start … end, or the clause the row covers), never a line number with a paraphrase.
- **Citation:** a readable short form of author, year and pinpoint, as the citation would render in an author-year style (`Holm 1979, S. 65`, `Fahrmeir et al. 2024, Abschn. 10.3`), with "et al." following the document's `maxcitenames` (with `maxcitenames=1` also for two authors); "ibid." when the row above has the same citation; no LaTeX keys.
- **One row per supported part:** split a sentence into several rows when different source passages back its parts.
- **Grouped by subsection:** when the section has subsections, insert a bold heading row with the subsection title before its rows (`| **Deep Learning** | | | | |`), in the order of the text, so the author can find the rows for the part being marked.
- **Order of the text:** rows always follow the order in which their sentences appear in the text, also across subsections, files and appendices. Rows added to an existing table later go to their place in the text, not to the end, and a passage that moves in the text moves in the table too.
- **Every sentence of the section appears:** go through the section sentence by sentence; each uncited sentence of the writer gets its own "no citation" row with the reason (own conclusion, own example, common knowledge, definition, cross-reference, transition). For basics name where they are taught ("basics (lecture script X, Eq. 11.16)"). These rows are a fixed part of the table, not an optional extra, so the author sees which sentences carry no source.
- **Pages:** one number when the PDF page equals the printed page, otherwise "PDF / printed". Web pages "web page", web books "web book, ch. N".
- **Code sources** (repositories, software): in place of pages give the version and short commit hash, in place of the section the bare file name as an inline link to the file with the line anchors, `[finetune.py](URL#L18-L21)`. The directories stay in the URL only, because an underscored path does not wrap and would widen the column. Pin the link to the release tag where one exists (`blob/v2.0.0/…`) and to the full commit hash otherwise, and use the same version as the page column and the bibliography entry; check that the file and lines at that version still hold the passage. Never use reference-style links (`[name][c1]` with `[c1]: URL`). In the passage column give the line ranges, each with a short label of what they hold instead of the code itself (`6 – defaults 20/300/10000, 41–49 – rule`). Name a notebook cell by its first line, since the rendered notebook shows no cell numbers.
- **Section:** only the number, so the column stays narrow: `5.1`, `IV-B`, `App. E`, `Tab. C.1`, `§ 19 (2) sentence 1`, several separated by "; ". No heading and no description in brackets. Where the source has no numbered section (abstract, unnumbered paper), write "–"; the page is enough. Web pages and web books without a page give the heading instead, as their only pointer; code sources follow the rule above.
- **Passage:** every quote shows where the highlight starts and where it ends: a complete sentence or clause, or a long one as „start … end“ with real words on both sides of the ellipsis. Never a quote that begins or ends with an ellipsis („(1) a probabilistic surrogate model …“), because the end of the highlight is then unclear. Several separate passages are joined with " + " („A … B“ + „C … D“), each with its own start and end, and each is marked separately.
- Findings and fixes go below the table, not into it.
- **Large tables** (a long section, dozens of rows): do not print them whole in the chat. Either give them piece by piece (one subsection per message) or write them to a separate Markdown file in the temporary-files folder (for example `temp/<file>_citations.md`) and name the file, so a repeated output does not cost the whole table again.
