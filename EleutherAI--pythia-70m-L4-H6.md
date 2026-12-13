# EleutherAI/pythia-70m · L4/H6

[← wiki home](Home)

**Latest status:** VERIFIED (2026-12-13)

> L4/H6 is a broad, retrospective content-copy head: at each position it either parks on the passage's first token, where its write sits at the floor, or locks (weight 0.75-1.0) onto one earlier content token and copies that token's value forward, so its strength above the median floor is how far the most outlying content word it copies lies from the head's mean write. A text reads active (0.25-0.6 of max) when it contains a concrete physical word anywhere in a sentence of about twelve or more tokens - an everyday object, material, substance, food, drink, animal, plant, body part, landscape or weather word, as subject, verb object, prepositional object, noun modifier or inside an idiom (milk, cake, bread, sugar, salt, water, wine, rice, fire, wood, glass, marble, stone, metal, copper, coal, smoke, cigarette, engine, virus, dog, cat, kitten, apple, beagle, sourdough, violin, saxophone, window, door, table, wall, river, garden, marsh, shore, mountain, school, price) - or in a shorter clause as the subject of a copula, the object of a physical verb (poured, lit, chased, burned, cut) or beside a high-value physical modifier (cold, warm, loud, frozen, antique); or when it carries a run of distinctive units (two or more [@X] tags, a numeral run, a code expression, a repeated non-Latin word, or a non-Latin glyph run inside a sentence of about twelve or more tokens; doubled Latin-script words such as muy muy do not count); or when it is a bare list that mixes a place or object word, a quoted or bracketed phrase containing a physical word, or a passage of a paragraph or more (roughly fifty-plus tokens), which accumulates some active position whatever its vocabulary. It reads inactive (below 0.25) for short plain English clauses (under about twelve tokens) whose physical nouns appear only inside a prepositional phrase, predicate or modifier (we sat beside the window, the wooden door creaked, the class worked at the table in the room), for text whose content words are all abstract, institutional, social-role, temporal or document words (plan, report, meeting, committee, class, group, work, year, time, family, doctor, king, letter, book, paper, page, notes, government, company, market, idea, story, answer, question, proposals), for function-word strings, for short pure non-Latin text, for a single rare name, single tag or single symbol in plain prose, and for multi-piece rare nouns (harpsichord, accordion, tundra).

## Experiment history

| Date | Experiment | Kind | Status | Balanced acc. | Protocol | Hypothesis |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-13 11:26 | [20261213T112624Z](EleutherAI--pythia-70m-L4-H6-20261213T112624Z) | review | VERIFIED | 0.92 | 0.12 | L4/H6 is a broad, retrospective content-copy head: at each position it either parks on... |
| 2026-12-12 21:42 | [20261212T214252Z](EleutherAI--pythia-70m-L4-H6-20261212T214252Z) | review | VERIFIED | 0.81 | 0.12 | L4/H6 is a broad retrospective copy head: at each position it rests on the passage's... |
| 2026-12-06 17:29 | [20261206T172917Z](EleutherAI--pythia-70m-L4-H6-20261206T172917Z), revises [20261206T165627Z](EleutherAI--pythia-70m-L4-H6-20261206T165627Z) | review | VERIFIED | 0.75 | 0.11 | L4/H6 is a broad single-anchor copy head: at each position it writes the value of the... |
| 2026-12-06 16:56 | [20261206T165627Z](EleutherAI--pythia-70m-L4-H6-20261206T165627Z) | review | NEEDS_REVISION | 0.72 | 0.11 | L4/H6 is a broad single-anchor copy head: its attention is near-uniform over the... |
| 2026-12-06 06:51 | [20261206T065135Z](EleutherAI--pythia-70m-L4-H6-20261206T065135Z) | review | VERIFIED | 0.89 | 0.11 | L4/H6 is a broad single-anchor copy head: at each position it gives nearly all its... |
| 2026-12-05 15:23 | [20261205T152310Z](EleutherAI--pythia-70m-L4-H6-20261205T152310Z) | review | NEEDS_REVISION | 1.00 | 0.11 | L4/H6 is a broad single-anchor copy head: at each position it puts nearly all its... |
| 2026-11-28 11:11 | [20261128T111123Z](EleutherAI--pythia-70m-L4-H6-20261128T111123Z) | review | NEEDS_REVISION | 0.80 | 0.10 | Bimodal single-anchor copy head: at each token it either parks on a sink (the... |
| 2026-11-28 03:47 | [20261128T034712Z](EleutherAI--pythia-70m-L4-H6-20261128T034712Z) | review | VERIFIED | 0.89 | 0.10 | Bimodal single-anchor pointer: at each token the head either parks on a sink (the... |
| 2026-11-24 05:51 | [20261124T055141Z](EleutherAI--pythia-70m-L4-H6-20261124T055141Z) | review | NEEDS_REVISION (self-reviewed) | 0.68 | 0.10 | A mostly-quiet head that parks on position 0 with near-zero strength on... |
| 2026-11-20 03:04 | [20261120T030418Z](EleutherAI--pythia-70m-L4-H6-20261120T030418Z), revises [20261117T062321Z](EleutherAI--pythia-70m-L4-H6-20261117T062321Z) | review | REJECTED (self-reviewed) | 0.50 | 0.10 | L4/H6 is a broad retrospective single-anchor pointer: by default it parks nearly all... |
| 2026-11-17 06:23 | [20261117T062321Z](EleutherAI--pythia-70m-L4-H6-20261117T062321Z) | review | REJECTED (self-reviewed) | 0.56 | 0.9 | L4/H6 is a retrospective copy head: at almost every position it gives nearly all of... |

<!-- Generated by openinterpretability. Only Discussion edits are kept. -->

## Discussion

<!-- Notes go here. The export keeps this section and regenerates the rest. -->
