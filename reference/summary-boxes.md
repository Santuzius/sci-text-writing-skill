# Summary boxes

Use these rules only when the author or the project explicitly asks for summary boxes (a framed block that sums up a section, such as a `summary` environment). Do not add such boxes on your own.

## Content

- **A box adds to the detailed overviews, it never replaces them.** Per-item tables or lists in the sections (for example a table of properties for each model, with a source on every row) stay where they are; the box only condenses them. Never delete or merge such overviews into the box.
- **Refer to sections and their detailed tables, not to sources.** The box carries no citations: each value is cited where it first appears in the referenced section, and the box points there (in its lead-ins or its caption, for example "condensed from Tables 3.4 to 3.8"). A value that appears only in the box needs a home in its section first.
- **Open with one short line saying what the box shows**, for example "Models selected for the evaluation:". Without it the reader cannot place the box.
- **Keep only what later sections use.** For each row or point, find the passage that needs it (a method step, a metric, a decision rule). If none does, drop it. Details that only the section's prose needs (byte sizes, mechanisms, history of versions) stay in the prose.
- **When a row is dropped, fix every reference to it**, such as "the row 'Output' in Table X" elsewhere in the text.
- **Summarise only what the section has already said.** A box must not introduce a fact or point ahead to a later section.

## Form

- **Mix forms where it helps:** bullet points for a single item, a table for several items compared on the same properties. A box need not be a table.
- **Bullets when a table would leave a gap.** A table must stay whole, so a table box that does not fit at the bottom of the page pushes everything down and leaves an empty space. Write such a box as bullet points instead, with nested points for subgroups (for example two schedules with their counts): bullets break anywhere.
- **Give each group a bold lead-in with a reference to its section or sections**, for example "**LightGBM** (Section 3.4.1):" and "**TSFMs**, selected by GIFT-Eval (Sections 3.4.2 to 3.4.7):". The lead-in also says how the group was chosen, if that differs between groups.
- **No gaps.** A box stays in place at the end of its section and fills the rest of the page: its running text (lead-ins, bullet points) may break anywhere onto the next page, while a table or figure inside it stays whole (in LaTeX a breakable box with the table and its `\captionof` in a minipage). Only if the author wants the box whole does it float to the top of a page instead, so the following text fills the space before it (an unbreakable box inside `table[!tp]`; under `floatrow` add `\RawFloats`, or the caption moves out of the box).

## Values

- **Answer the question the reader has, not the raw attribute.** A licence name forces the reader to interpret it; "commercially usable: yes/no" does not. Likewise "9 quantiles: yes/no" instead of a count that varies.
- **One value per cell.** Give a single number, approximate with "∼" where the source is vague ("∼260 M"), and use "up to x" for an upper bound instead of a range with conditions.
- **The same pattern along a row**, for example "up to 4096", "up to 2048", … rather than a mix of "free", "fixed" and bare numbers.
- **Spell out short lists** ("512, 1024, 1536, 2048, 2560, 3072") instead of ellipses.
- **Footnotes only where a cell would mislead without one.** Drop footnotes about history or about earlier versions the text does not use.
