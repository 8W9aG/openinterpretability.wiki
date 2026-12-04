# EleutherAI/pythia-70m · L3/N768+

[← wiki home](Home)

**Latest status:** VERIFIED (2026-12-03)

> Retrospective dial for how content-bearing and tokenizer-opaque the current token is: after the first token of a prompt (which reads near zero for ordinary text) it is ~0.0-0.2 of max on formatting whitespace and on the most frequent English function words (' the', ' a', ' to', ' on', ' in', ' at'), ~1.3-2.8 (0.25-0.5 of max) on ordinary content words, names, numerals and identifier or non-Latin pieces (' cat', ' table', ' Ali', 'cf', 'ビ'), and 3-4.6 (0.55-0.85 of max) when a passage stacks several opaque pieces (Hebrew, Swahili, Japanese, underscore-separated identifiers, number+unit pairs), while a few other very frequent function words (' of', ' and', ' is', ' was', ' from', ' she', ' you') read weakly active at 1.4-2.2. Because a prompt's strength is its maximum over measured tokens, any prompt with one ordinary content word is already over 0.25 of max (plain 'The cat sat on the mat.' peaks at 0.35, 'The old city of Athens is full of small shops and old stone walls.' at 0.50), and below 0.25 of max stay only prompts made solely of repeated copies of one common English word, a lone whitespace/punctuation token, or a bare one- to two-token fragment with no running context ('ラグ' 0.10, '0x1C' 0.07).

## Experiment history

| Date | Experiment | Kind | Status | Balanced acc. | Protocol | Hypothesis |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-03 19:10 | [20261203T191041Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T191041Z), revises [20261203T182810Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T182810Z) | review | VERIFIED | 0.93 | 0.10 | Retrospective dial for how content-bearing and tokenizer-opaque the current token is:... |
| 2026-12-03 18:28 | [20261203T182810Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T182810Z), revises [20261203T173628Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T173628Z) | review | NEEDS_REVISION | 0.79 | 0.10 | Broad retrospective dial for how much varied content-bearing structure the preceding... |
| 2026-12-03 17:59 | [20261203T175916Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T175916Z), revises [20261203T173628Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T173628Z) | review | NEEDS_REVISION (self-reviewed) | 0.77 | 0.10 | Broad retrospective dial for how much varied content-bearing structure the preceding... |
| 2026-12-03 17:36 | [20261203T173628Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T173628Z), revises [20261203T170627Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T170627Z) | review | NEEDS_REVISION | 0.94 | 0.10 | Retrospective dial for how much varied content-bearing structure the preceding context... |
| 2026-12-03 17:06 | [20261203T170627Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T170627Z), revises [20261203T161834Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T161834Z) | review | NEEDS_REVISION | 0.85 | 0.10 | A broad, retrospective dial for how much structured, non-repetitive text the model is... |
| 2026-12-03 16:52 | [20261203T165214Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T165214Z), revises [20261203T161834Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T161834Z) | review | NEEDS_REVISION (self-reviewed) | 0.71 | 0.10 | A broad, retrospective dial for how much structured, non-repetitive text the model is... |
| 2026-12-03 16:18 | [20261203T161834Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T161834Z), revises [20261203T154129Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T154129Z) | review | REJECTED | 0.50 | 0.10 | The pole reads the tokenizer's cut: it fires on a non-initial piece of a one-word... |
| 2026-12-03 15:41 | [20261203T154129Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T154129Z), revises [20261203T152900Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T152900Z) | review | REJECTED | 0.59 | 0.10 | Fires when the current token completes (or, for single-token words, is) a lexical... |
| 2026-12-03 15:29 | [20261203T152900Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T152900Z), revises [20261203T151955Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T151955Z) | review | REJECTED | 0.50 | 0.10 | This pole is a retrospective context-density dial: baseline activation rises as dense,... |
| 2026-12-03 15:19 | [20261203T151955Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T151955Z), revises [20261203T150245Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T150245Z) | review | REJECTED | 0.50 | 0.10 | This pole fires retrospectively when the current token completes the second or later... |
| 2026-12-03 15:02 | [20261203T150245Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T150245Z) | review | REJECTED (self-reviewed) | 0.50 | 0.10 | The pole fires on a non-initial piece of a lexical unit that the tokenizer has split... |
| 2026-12-03 14:33 | [20261203T143312Z](EleutherAI--pythia-70m-L3-N768-positive-20261203T143312Z) | review | REJECTED (self-reviewed) | 0.53 | 0.10 | The pole fires on a non-initial piece of a lexical unit that the tokenizer has split... |

<!-- Generated by openinterpretability. Only Discussion edits are kept. -->

## Discussion

<!-- Notes go here. The export keeps this section and regenerates the rest. -->
