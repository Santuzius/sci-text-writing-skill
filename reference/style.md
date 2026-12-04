# Style without an AI tone

Content, formulas, citations and labels stay unchanged in a style pass.

These rules are the manual fallback when no humanizer tool is used (see step 5 of [SKILL.md](../SKILL.md)), and the targets against which a humanizer's measurements are read.

## General

- **No semicolons.** Colons only before formulas, lists or a real enumeration, not as a connector between clauses.
- **Plain words.** Replace inflated phrasing with the simple verb ("provides information about" → "shows"; "furthermore, nevertheless, moreover" → drop or "also").
- **Say it once.** A statement the previous sentence already carries goes.
- **No tacked-on contrast.** "X, not Y" (German „X, nicht Y“) is a typical AI pattern, precisely when it is a real contrast: write "not Y, but X" („nicht Y, sondern X“), or drop the negated part when "only" already carries it.
- **Mix sentence lengths.** Break long chains, but join closely related sentences with "because", "and", "so that" or a relative clause, and leave a very short sentence now and then. Chopping everything into equally short sentences reads just as artificial. Target: mean around 15 words, few sentences above 30, burstiness (standard deviation / mean of sentence length) around 0.5.
- **No colloquial tone** when simplifying.
- **Linking words** ("also", "therefore", "thus"; German "auch", "ebenso", "deshalb", "damit", "also") need a referent the reader can see just before. If the link exists only in the writer's head (for example "auch" meaning "even the paired difference"), state it or drop the word.
- **No pronoun opening a paragraph** that points back across the break.
- **Order of explanation:** the true quantity and its relation first, then what it means (interpretation, example), then how it is computed from data.
- **Showcase text describes what was done and why**, not discarded alternatives; decision history belongs in drafts and commit messages.
- **Results chapters** state only what the shown figure or table carries; unshown data supports nothing there.
- **Fix grammar and typos directly** and mention them briefly.

## German prose

- "ungefähr" instead of "etwa" before numbers; "zum Beispiel" or "beispielsweise" before examples.
- ", also" as a connector: replace by "das heißt", a parenthesis or a restructured sentence; as a conclusion by "deshalb" or "sodass".
- Watch for typical AI vocabulary ("maßgeblich", "hervorrufen", "tragen zu … bei", "gewährleisten", "im Hinblick auf"). A humanizer's word list catches these; without one, keep a list with preferred replacements and check each changed section against it. A hit is a hint, not a ban, because a technical term can be right.
- Separable verbs escape simple word lists ("ruft … hervor"); read for them.
- Keep established technical terms of the field (for example "Tagesgang", "Netzauslastung", "Wochensaisonalität") instead of paraphrasing them into images.
