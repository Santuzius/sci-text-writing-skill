# Writing and rewording scientific text

Rules for new or reworked passages, in addition to [style.md](style.md).

## Scope and length

- **The request verb sets the length**, in English or German: "mention"/"erwähnen" means half a sentence, "introduce"/"einführen" one or two sentences, "explain"/"erklären" a paragraph, and only then. If the content does not fit that length, say so instead of writing more.
- **As much text as necessary, as little as possible**, strictest for headings and for table and figure captions.
- **Write for the intended reader.** For an engineering thesis that is a reader with a bachelor's degree in the field: terms of the field may be assumed, statistics and machine-learning jargon must not stand unexplained.
- **No defence against imagined reviewers.** Passages of the form "one could object … however" stay out of the running text unless they matter for the results. If one seems needed, add it as a comment and let the author decide.
- **Didactic does not mean verbose.** Improve the order and the links between ideas, but keep each statement short; leave derivable arithmetic to the reader.

## Structure

- **Tables over prose** wherever content compares or contrasts: two worlds, several cases, rules with conditions. Keep the remaining prose short.
- **Outline first only for complex explanations** (several interlocking concepts, derivations): propose a bullet outline with the concept order and the source for each paragraph, wait for the author's approval, then write one complete draft. Ordinary sections are written directly.
- **Order of explanation:** the true quantity and the relation it obeys, then what it means (interpretation, example, figure), then how it is computed from data. In statistics, define the population quantity (R(τ), ρ_τ, σ²) and its formula before its estimator (R̂(τ), r_τ, s²), and label illustrations with the true values. Elsewhere the same order holds: the model or principle before its effect, the effect before the practical calculation or implementation.
- **Define before use, avoid forward references.** Introduce terms and symbols one after the other, each before its first use, so that the text reads front to back. A reference points back to where a term was defined; a forward reference ("see Section 4") is a last resort for content that cannot move, and a reference to a later section for something already defined earlier is simply dropped. Every reference must serve the passage: drop one that repeats what the sentence already says, or that points to details (concrete values, implementation) the passage does not use. The direction follows the dependency: the section that defines a quantity or decision does not point to the later sections that use it; those point back to it. The same order holds for paragraphs within a section: a paragraph that fixes something the following ones depend on (a normalisation that several metrics share, a common notation) comes before them.
- **Walk the reader through an explanatory figure.** When a passage has a figure that illustrates it (a schematic, a worked example), explain the concept along that figure: name the panel or the visible feature right in the sentence that states the general rule, instead of a bare "(Figure 3)" after an abstract description, so the reader can follow text and figure in step. Point only to what carries the idea; do not read out every value the figure shows (each origin, each count), the reader sees those.
- **Refer to important tables and figures in a sentence of their own.** A table or figure that carries the passage (a summary table, the central result, the overview the section builds on) is named as subject or object of a sentence ("Table 3.3 compares the two machines."), not tucked into a parenthesis after a statement ("… one machine per limit (Table 3.3)."). Parentheses suit only supporting material, such as a detail table or a cross-reference for a single value.
- **A section the sentence points back to belongs in the sentence.** When a later clause refers to it ("there", "as described there", "unlike there"), name the section in the running text ("a decoder-only Transformer from Section 2.5.1. Unlike described there, …"), not in a parenthesis ("… decoder-only Transformer (Section 2.5.1). Unlike described there, …"): the parenthesis reads as an aside, and the pointer word then has nothing in the sentence to refer to. As with tables and figures, the parenthesis stays for a plain cross-reference nothing else in the text refers to.
- **Restructuring is allowed** when it makes the text flow better: reorder paragraphs, turn an enumeration into a list.
- **Several reasons as a list.** A justification made of several independent reasons, wrapped in an image (lower and upper bound, pros and cons) or spread over interleaved sentences, becomes a numbered list with a bold label per reason, built like the neighbouring lists of the section. Drop sentences the list makes redundant.
- **Name the condition.** A consequence that holds only as a tendency or for some cases (some models, some data series) is written as such, with an example of the exception, not as a general rule.
- **Flag a bad position.** If a passage the author wants at a certain place breaks the flow there, say so and propose a better place.
- **Theory chapters stay theory.** Details of how the thesis applies a method belong in the methods chapter.

## Results and discussion

- **Only what the reader sees.** Every number or claim in a results passage must be readable from the figure or table shown at that point, in its quantity (median, not mean, if the figure shows medians; the difference, if the figure shows differences; the same time window). Data computed but not shown supports nothing, unless it is added as a visible table and marked as such.
- **Results chapters hold results.** Interpretation and comparison with the literature go into the discussion.
- **No decision history.** Describe what was done and why, not what was dropped on the way.

## Notation

- New symbols use English subscripts (`n_lag`, `n_mod`), following the document's existing convention.
- Before renaming a symbol, check whether it comes from a cited source and say which symbol the source uses; the author decides between fidelity to the source and a uniform convention.
- Add new symbols to the list of symbols.
