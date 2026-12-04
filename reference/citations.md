# Citation placement and pinpoints

Written for numeric styles (IEEE, Vancouver), where a citation is a bracketed number and its scope is read from its position. The scope of a citation reaches back to the previous sentence end.

## Placement

- **Whole paragraph from one source**, even from several of its sections: one citation after the final period with all pinpoints, `… last sentence. [3, Sec. 2.1, 2.3 and 12.1]`. A citation after a period therefore means "the whole paragraph, and the paragraph ends here". Never put a citation after a period when the paragraph continues.
- **Group by source first:** when a paragraph draws on several sources, check before placing any citation whether its sentences form runs by source (sentences 1–2 from A, 3–4 from B). If so, split it into one paragraph per run, each with one citation after its final period. This is the preferred form: each paragraph reads as one source's content, and references such as "the authors" keep their meaning without switching to the author-naming form. A paragraph split this way must not open with a pronoun or an elliptical reference that points back across the break ("Its centre" → "The centre of the bootstrap distribution").
- **Mixed paragraph** only where sources interleave sentence by sentence, or the writer's own sentences sit between them and cannot move: a citation before the period of each sentence taken from a source. The writer's own sentences stay uncited between them. Reaching for per-sentence citations without first checking whether the paragraph can be grouped is a common slip.
- **Before adding a citation and after every edit to a cited paragraph** (rewording, merging, adding or deleting sentences), **re-check the whole paragraph.** If every sentence now comes from the same source, remove the per-sentence citations and use one citation after the final period; if the paragraph has become mixed, move the final citation before the period of its own sentence. Adding or editing sentence by sentence without this check is the most common slip.
- **List whose items share one source:** the citation goes before the colon of the introducing sentence.
- **Display equations:** cite before the colon that introduces the equation, so the formula is covered, and fold the source's interpretation of the formula into that sentence. The writer's own connection follows after the equation as an uncited sentence. If the sentence instead continues after the equation (equation ending with a comma), the citation goes before that sentence's period. Never leave a citation alone after an equation, because the reader cannot tell what it covers.
- **Every source-specific formula needs a citation**, including metrics and baseline models; a common name does not make a specific definition generic.
- **Named techniques** taken from a source (for example early stopping) need a citation whose scope visibly covers them. If the authors are named only in the second half of a sentence, the first half looks uncited; prefer one citation before the period for the whole sentence.
- **Authors as subject:** use the author-naming form (`\textcite`) only when the authors act in the sentence ("Smith et al. show …"). When the source is only the origin ("according to …", "a rule of thumb"), cite normally before the period. Inside a paragraph cited as a whole, name the authors without a number (`\citeauthor`) and leave the number to the final citation.
- **Tables and figures adapted from a source:** "after [n, Fig. 4]" in the long caption, not in the running text. The short caption for the list of figures stays without a citation.
- **Common knowledge** for the intended reader needs no citation; over-citing basics reads as padding. Facts the reader cannot check without the source always need one.
  - **What counts as basics is the author's decision:** usually the degree the text builds on (for example a B.Eng. in electrical engineering and information technology) plus named lecture scripts. If it is not known for the project, ask once, also whether the scripts are available as files, and remember the answer (in the project's memory, if the agent has one).
  - **Look it up in the script before adding a citation** to a definition, textbook formula or standard method. If it is there, leave it uncited. Do not remove a citation the author placed on a basic; mention it instead.
  - Write basics as a short reminder, not as a new explanation.

## Pinpoints

- **Number only** when the sentence reflects the source as a whole: its main contribution or result, the existence of a model or method, who uses it. The same applies to sources without internal structure (model cards, web pages, leaderboards, data sets).
- **With a pinpoint** when the sentence relies on a specific place: a number, a table value, a definition, a formula, a hyperparameter, a statement from one section. Always for books and long surveys.
- **Form:** section numbers by default; table, figure or equation numbers when the value is exactly there; pages only for documents without numbered sections; paragraph signs for laws and regulations; appendix labels for appendices; chapter only for a whole chapter. Use the abbreviations of the document's language (English "Sec.", "p.", "App."; German "Abschn.", "S.", "Anh.").
- **Pages:** if the printed page differs from the PDF page, record both in the citation table ("9 / 218148").
- **Verify the pinpoint in the source text.** The section must actually contain the passage; when a sentence draws on two places, give both.

## Cross-references inside the text

A fact the text has already stated with its citation in an earlier chapter (usually the theory chapter) is not cited again later, for example in the methods chapter: the later sentence points back with a cross-reference to that section and drops details such as dates that only the earlier passage needs. Use the earlier passage's wording for the same thing.

A reference from a section to the immediately preceding or following section of the same level can be written out ("in the next section") instead of being linked. From a subsection the link stays, because "the next section" would be ambiguous there.
