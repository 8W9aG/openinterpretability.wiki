# EleutherAI/pythia-70m · L3/N768+

[← wiki home](Home)

**Latest status:** VERIFIED (2026-12-05)

> Broad retrospective dial for how much the model is assembling a written unit out of pieces rather than reading self-contained words: any running text of about 8+ tokens is above the line (ordinary English prose 0.35-0.55 of max, code 0.45-0.65, even strings of mixed function words or brackets 0.26-0.48), and it reads near zero (at most 0.02) only on a single token or a homogeneous run of one whole whitespace-delimited Latin word such as 'the', 'of' or 'cat'. It reaches its top band (0.55-0.85) at a token that completes a multi-piece written unit inside accumulated context (57% of the input attribution comes from more than 16 tokens back, mean distance 112.8) - a cut non-Latin word ('ビ' in ラグビー, 'αν', 'λη', 'ות', 'iu'), an element glued into an identifier or unit ('Axis' in ST_Axis, 'cf' in Tcf, 't' in Double_t, '58' in T58), or a later element of a multi-part proper name (' Ali') - while the same piece with no running context stays low ('ビ' alone 0.01, 'ラグ' 0.10), so the piece amplifies a context-driven reading rather than triggering the unit on its own.

## Experiment history

| Date | Experiment | Kind | Status | Balanced acc. | Protocol | Hypothesis |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-05 03:39 | [20261205T033942Z](EleutherAI--pythia-70m-L3-N768-positive-20261205T033942Z) | review | VERIFIED | 0.93 | 0.11 | Broad retrospective dial for how much the model is assembling a written unit out of... |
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
