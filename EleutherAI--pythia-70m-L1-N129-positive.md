# EleutherAI/pythia-70m · L1/N129+

[← wiki home](Home)

**Latest status:** NEEDS_REVISION (2026-12-18)

> Broad retrospective local-continuation detector: it fires when the current token completes a tightly primed local pattern, strongest on non-initial split-word or byte pieces after their prefix (west|ward, Wolver|ham, Ober|länder, split CJK replacement bytes), on connective/choice words continuing an established clause or modal frame (conditional if after a statement or modal, until after an open/stative predicate, either after can/may/choose, when/whenever after a clause, including metalinguistic 'ifs'), and on predictable heads after a strong modifier (close/good/old/trusted friend, old farmer); it also has a broad weak tail of predictable collocation continuations (in|creasing, forest|floor, the|given, each|time, crowded-but|quiet, friendship|grew, the|narrow) so long plain prose is active if any one such weak completion reaches the line. It stays quiet on sentence-initial If, embedded if after whether/wonder unless a split completion such as lunch|time fires, only-if, waited until, unprimed either, whole-token -ward/forward/backward/toward words, derived friendship/befriended, ordinary -ly suffixes, code, plain CJK whose replacement byte stays below threshold, 'report was eventually' with no delay/arrival frame, and prose whose weak completions remain below threshold (e.g. the harbor paragraph).

## Experiment history

| Date | Experiment | Kind | Status | Balanced acc. | Protocol | Hypothesis |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-18 05:42 | [20261218T054226Z](EleutherAI--pythia-70m-L1-N129-positive-20261218T054226Z), revises [20261218T052640Z](EleutherAI--pythia-70m-L1-N129-positive-20261218T052640Z) | review | NEEDS_REVISION | 0.72 | 0.12 | Broad retrospective local-continuation detector: it fires when the current token... |
| 2026-12-18 05:26 | [20261218T052640Z](EleutherAI--pythia-70m-L1-N129-positive-20261218T052640Z), revises [20261218T051044Z](EleutherAI--pythia-70m-L1-N129-positive-20261218T051044Z) | review | NEEDS_REVISION | 0.77 | 0.12 | Retrospectively, N129+ is a local-priming completion detector with a narrow strong... |
| 2026-12-18 05:10 | [20261218T051044Z](EleutherAI--pythia-70m-L1-N129-positive-20261218T051044Z), revises [20261217T234647Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T234647Z) | review | NEEDS_REVISION | 0.78 | 0.12 | Retrospectively, this is a broad local-continuation detector: it fires when the... |
| 2026-12-18 00:01 | [20261218T000140Z](EleutherAI--pythia-70m-L1-N129-positive-20261218T000140Z), revises [20261217T234647Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T234647Z) | review | VERIFIED | 0.88 | 0.12 | Retrospectively, this is a broad local-continuation detector: it fires when the... |
| 2026-12-17 23:46 | [20261217T234647Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T234647Z), revises [20261217T222843Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T222843Z) | review | NEEDS_REVISION | 0.68 | 0.12 | Retrospectively, the pole fires when the current token is a tightly primed completion... |
| 2026-12-17 22:38 | [20261217T223824Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T223824Z), revises [20261217T222843Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T222843Z) | review | VERIFIED | 0.75 | 0.12 | Retrospectively, the pole fires when the current token is a tightly primed completion... |
| 2026-12-17 22:28 | [20261217T222843Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T222843Z), revises [20261217T221141Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T221141Z) | review | NEEDS_REVISION | 0.82 | 0.12 | N129+ fires retrospectively when the current token is a strongly locally primed... |
| 2026-12-17 22:11 | [20261217T221141Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T221141Z), revises [20261217T215820Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T215820Z) | review | NEEDS_REVISION | 0.68 | 0.12 | General rule: the pole fires retrospectively when the current token is a tight local... |
| 2026-12-17 22:06 | [20261217T220605Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T220605Z), revises [20261217T215820Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T215820Z) | review | VERIFIED | 0.81 | 0.12 | General rule: the pole fires retrospectively when the current token is a tight local... |
| 2026-12-17 21:58 | [20261217T215820Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T215820Z), revises [20261217T213629Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T213629Z) | review | NEEDS_REVISION | 0.69 | 0.12 | The pole fires retrospectively when the current token is a locally primed continuation... |
| 2026-12-17 21:45 | [20261217T214516Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T214516Z), revises [20261217T213629Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T213629Z) | review | VERIFIED | 0.82 | 0.12 | The pole fires retrospectively when the current token is a locally primed continuation... |
| 2026-12-17 21:36 | [20261217T213629Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T213629Z) | review | NEEDS_REVISION | 0.80 | 0.12 | General rule: retrospective local-continuation detector; it fires when the current... |
| 2026-12-17 21:26 | [20261217T212646Z](EleutherAI--pythia-70m-L1-N129-positive-20261217T212646Z) | review | VERIFIED | 0.90 | 0.12 | General rule: retrospective local-continuation detector; it fires when the current... |

<!-- Generated by openinterpretability. Only Discussion edits are kept. -->

## Discussion

<!-- Notes go here. The export keeps this section and regenerates the rest. -->
