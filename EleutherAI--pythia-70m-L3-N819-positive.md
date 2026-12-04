# EleutherAI/pythia-70m · L3/N819+

[← wiki home](Home)

**Latest status:** VERIFIED (2026-12-03)

> Retrospective broad-coherence dial: the window peak grows with constraining left context, so ordinary coherent prose of ~10+ tokens peaks active-mid (~1.4-3.2 of max 5.37) with the peak wandering, while a token completing a locally constraining head peaks strong (~3.5-5.4): a word-internal tail (gior-ni, gebru-iken, autogen-erated, General-na, phys-ed, attribute-__, -ly adverb tails such as night-ly sitting at the low end ~1.2-2), a mid-character CJK/Hangul/Bengali byte, a head-closed digit (29 after Article), or a frozen-frame closer (for example, described below, and_call_original). A bare trigger word without its head (bare below, 29, butter) peaks only mid, and only fragments of at most ~3 tokens built solely from common single-token words with no tail, digit, code, or frame word are predicted quiet (under ~1.3).

## Experiment history

| Date | Experiment | Kind | Status | Balanced acc. | Protocol | Hypothesis |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-03 11:42 | [20261203T114204Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T114204Z), revises [20261203T113039Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T113039Z) | review | VERIFIED (self-reviewed) | 0.82 | 0.10 | Retrospective broad-coherence dial: the window peak grows with constraining left... |
| 2026-12-03 11:30 | [20261203T113039Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T113039Z), revises [20261203T111146Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T111146Z) | review | NEEDS_REVISION (self-reviewed) | 0.62 | 0.10 | Retrospectively, the window peak (max over positions, max 5.37) is strong (about 3.5... |
| 2026-12-03 11:11 | [20261203T111146Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T111146Z), revises [20261203T100621Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T100621Z) | review | REJECTED | 0.58 | 0.10 | Retrospective broad coherence dial: the pole's peak at each position grows with the... |
| 2026-12-03 10:27 | [20261203T102748Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T102748Z), revises [20261203T100621Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T100621Z) | review | REJECTED (self-reviewed) | 0.57 | 0.10 | Retrospective broad coherence dial: the pole's peak at each position grows with the... |
| 2026-12-03 10:06 | [20261203T100621Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T100621Z), revises [20261203T092402Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T092402Z) | review | NEEDS_REVISION | 0.73 | 0.10 | Retrospectively reacting to tokens already seen, this pole is a pattern-completion... |
| 2026-12-03 09:24 | [20261203T092402Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T092402Z), revises [20261203T084842Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T084842Z) | review | NEEDS_REVISION | 0.60 | 0.10 | Retrospectively reacting to tokens already seen, this pole fires strongly (peak about... |
| 2026-12-03 08:48 | [20261203T084842Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T084842Z), revises [20261203T072250Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T072250Z) | review | NEEDS_REVISION | 0.72 | 0.10 | Retrospective marker-item detector: within a window the pole peaks on a lexically... |
| 2026-12-03 08:03 | [20261203T080308Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T080308Z), revises [20261203T072250Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T072250Z) | review | REJECTED (self-reviewed) | 0.45 | 0.10 | Retrospective marker-item detector: within a window the pole peaks on a lexically... |
| 2026-12-03 07:32 | [20261203T073220Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T073220Z), revises [20261203T072250Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T072250Z) | review | REJECTED (self-reviewed) | 0.51 | 0.10 | Retrospective marker-item detector: within a window the pole peaks on a lexically... |
| 2026-12-03 07:22 | [20261203T072250Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T072250Z), revises [20261203T071456Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T071456Z) | review | REJECTED (self-reviewed) | 0.54 | 0.10 | Retrospective constrained-slot completion detector: the pole peaks at >=3.5 of max... |
| 2026-12-03 07:14 | [20261203T071456Z](EleutherAI--pythia-70m-L3-N819-positive-20261203T071456Z), revises [20261130T013315Z](EleutherAI--pythia-70m-L3-N819-positive-20261130T013315Z) | review | NEEDS_REVISION (self-reviewed) | 0.60 | 0.10 | Retrospective completion detector: it peaks on a token that finishes a word or frozen... |
| 2026-11-30 01:33 | [20261130T013315Z](EleutherAI--pythia-70m-L3-N819-positive-20261130T013315Z), revises [20261130T011226Z](EleutherAI--pythia-70m-L3-N819-positive-20261130T011226Z) | review | NEEDS_REVISION | 0.75 | 0.10 | A dense retrospective dial (active line about 1.6 of max 6.4) that runs on connected... |
| 2026-11-30 01:12 | [20261130T011226Z](EleutherAI--pythia-70m-L3-N819-positive-20261130T011226Z), revises [20261130T004345Z](EleutherAI--pythia-70m-L3-N819-positive-20261130T004345Z) | review | NEEDS_REVISION | 0.84 | 0.10 | A dense retrospective dial (active line about 1.6 of max 6.4) whose strong band (3-6)... |
| 2026-11-30 00:43 | [20261130T004345Z](EleutherAI--pythia-70m-L3-N819-positive-20261130T004345Z), revises [20261130T002928Z](EleutherAI--pythia-70m-L3-N819-positive-20261130T002928Z) | review | NEEDS_REVISION | 0.71 | 0.10 | A dense dial whose strong band (about 2.5-6.4 of max 6.4) falls on a few word-internal... |
| 2026-11-30 00:29 | [20261130T002928Z](EleutherAI--pythia-70m-L3-N819-positive-20261130T002928Z), revises [20261130T000638Z](EleutherAI--pythia-70m-L3-N819-positive-20261130T000638Z) | review | NEEDS_REVISION | 0.76 | 0.10 | A dense dial over two kinds of continuation token. It is strongest (about 3-6 of max... |
| 2026-11-30 00:06 | [20261130T000638Z](EleutherAI--pythia-70m-L3-N819-positive-20261130T000638Z) | review | NEEDS_REVISION | 0.62 | 0.10 | Fires on the continuation token right after the first piece of a word or tight phrase,... |

<!-- Generated by openinterpretability. Only Discussion edits are kept. -->

## Discussion

<!-- Notes go here. The export keeps this section and regenerates the rest. -->
