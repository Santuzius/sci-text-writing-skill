# Abbreviations

## Which guideline

The institution's or publisher's rules come first. Without them, follow the style guide of the field and say which one is used; record the choice in the project's memory, if the agent has one. The common ones differ mainly in which terms count as known and whether captions need definitions:

| Guideline | Abstract | Body | Captions | Known terms |
|---|---|---|---|---|
| [IEEE Editorial Style Manual](https://journals.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE-Editorial-Style-Manual-for-Authors.pdf) (engineering, computer science) | define at first use | define again at first use | no extra rule | the manual's list of common acronyms: terms without an asterisk (CPU, PC, RAM) need no definition |
| [APA](https://apastyle.apa.org/style-grammar-guidelines/abbreviations/definition) (social sciences) | define at first use | define again at first use | no extra rule | dictionary abbreviations |
| [EASE](https://ease.org.uk/learning-hub/author-toolkit-1/additional-material/abbreviations/) (journal editors) | avoid, otherwise define | define again | define in every caption and legend | no exception |

For an engineering text, IEEE is the default. Check a term against the guideline's list instead of judging from feel whether it is "common"; a term missing from the list is defined.

## Defining

- **Long form in the sentence, abbreviation in parentheses**, at the first use in each part the guideline names (abstract, body, and captions under EASE). A list of abbreviations does not replace this; IEEE exempts only a nomenclature list at the start of an article.
- **In the document's language:** where the long form is foreign and the language has a term of its own, the own term with the abbreviation in parentheses reads better ("Grafikspeicher (VRAM)" instead of "Video Random-Access Memory (VRAM)" in a German text).
- **No parentheses inside parentheses.** If the first use sits in a parenthesis, define the abbreviation at its next use outside one, or write the term out there and introduce the abbreviation later.
- **Used only once:** write the term out and drop the abbreviation.
- **Abbreviations in generated tables and figures** (row labels, axis titles) still need a definition at a first use in the text before them or in the caption.
- **Keep it readable:** a sentence that grows long through added long forms is split (check with the humanizer, as for any changed sentence).

## LaTeX acronym packages

With `acronym` (`\ac`, `\acs`, `\acsu`, starred forms):

- **Headings consume the first use in the table of contents.** A plain `\ac` or `\acp` in a heading that goes into the table of contents expands there, before the body, so the body's first use shows only the short form. Give such headings an optional title with a starred form: `\subsection[\acfp*{tsfm}]{\acp{tsfm}}`.
- **Front matter uses starred forms** (`\acs*`, `\acsp*`), so the abstract does not consume the body's first use. It defines the term itself with the long form written out.
- **`\acs` at the first use leaves the term undefined.** Use `\ac`, or write the explanation yourself and mark the term as used: "kleine und mittlere Unternehmen (`\acsu{kmu}`)".
- **`\acsu` as the only use** sets no link target, so the list entry links to nothing (warning "Hyper reference `acro:<key>` undefined"). Use `\acs` where the term occurs only once.

## Checking

Check the compiled PDF, not only the source: for each entry of the list of abbreviations, find its first expansion "Long form (ABBR)" or the author's own explanation. Report entries that are expanded only in the table of contents, never in the body, or only after their first short use, and abbreviations in the abstract or in captions that the chosen guideline wants defined there.
