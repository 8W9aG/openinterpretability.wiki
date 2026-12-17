# EleutherAI/pythia-70m · L1/N935+

[← wiki home](Home)

**Latest status:** NEEDS_REVISION (2026-12-17)

> N935+ is a broad retrospective detector for a locally marked lexical token: it crosses the line on a non-initial piece of a tokenizer-split rare, foreign or long word (spiel+te, coast+line, venge+ful, un+characteristically), on a non-Latin-script continuation or byte piece (Greek λο/γ, Devanagari व/�, Japanese ク, Cyrillic р), and on a content word inside a tight conventional collocation, familiar set phrase or compact narrative scene (central station, sea level, the quick brown fox jumps over the lazy dog, sentence-initial After, took note, took everyone by surprise, cast a glance, through, beside, behind, empty, edge, dock, fields, killing, destroyed). It stays below the line for isolated concrete or descriptive words and generic report mentions (abandoned, rocky, gold, rainfall, revenge, poisoning, victims, opens), for routine administrative, legal, technical and instructional prose, code, and unsplit ordinary foreign prose; a revised scene sentence can still sit weakly above the line if it retains a light-verb collocation (took a deep breath) or concrete place/object nouns (table, under, window, room, sun, barn), while long plain prose loads only ordinary administrative or technical words such as regional, missing, districts, release and governing.

## Experiment history

| Date | Experiment | Kind | Status | Balanced acc. | Protocol | Hypothesis |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-17 14:52 | [20261217T145246Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T145246Z), revises [20261217T144021Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T144021Z) | review | NEEDS_REVISION | 0.70 | 0.12 | N935+ is a broad retrospective detector for a locally marked lexical token: it crosses... |
| 2026-12-17 14:40 | [20261217T144021Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T144021Z), revises [20261217T143104Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T143104Z) | review | NEEDS_REVISION | 0.76 | 0.12 | N935+ is a broad retrospective detector for a locally marked content token. It is... |
| 2026-12-17 14:31 | [20261217T143104Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T143104Z), revises [20261217T140537Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T140537Z) | review | NEEDS_REVISION | 0.62 | 0.12 | N935+ is a broad retrospective detector for locally marked lexical completion: it is... |
| 2026-12-17 14:20 | [20261217T142053Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T142053Z), revises [20261217T140537Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T140537Z) | review | VERIFIED | 0.73 | 0.12 | N935+ is a broad retrospective detector for locally marked lexical completion: it is... |
| 2026-12-17 14:05 | [20261217T140537Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T140537Z), revises [20261217T135321Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T135321Z) | review | NEEDS_REVISION | 0.78 | 0.12 | N935+ is a broad retrospective detector for the token completing or opening a compact... |
| 2026-12-17 13:53 | [20261217T135321Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T135321Z), revises [20261217T132217Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T132217Z) | review | NEEDS_REVISION | 0.74 | 0.12 | N935+ is a broad retrospective detector for the marked token that completes a tight... |
| 2026-12-17 13:33 | [20261217T133314Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T133314Z), revises [20261217T132217Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T132217Z) | review | VERIFIED | 0.73 | 0.12 | N935+ is a broad retrospective detector for the marked token that completes a tight... |
| 2026-12-17 13:22 | [20261217T132217Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T132217Z), revises [20261217T125246Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T125246Z) | review | NEEDS_REVISION | 0.88 | 0.12 | N935+ is a broad retrospective lexical-completion detector. It fires strongly when the... |
| 2026-12-17 13:03 | [20261217T130353Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T130353Z), revises [20261217T125246Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T125246Z) | review | VERIFIED | 0.88 | 0.12 | N935+ is a broad retrospective lexical-completion detector. It fires strongly when the... |
| 2026-12-17 12:52 | [20261217T125246Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T125246Z), revises [20261217T124025Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T124025Z) | review | REJECTED | 0.44 | 0.12 | N935+ is a broad retrospective lexical-marking detector. It fires strongly... |
| 2026-12-17 12:40 | [20261217T124025Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T124025Z), revises [20261217T120925Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T120925Z) | review | NEEDS_REVISION | 0.75 | 0.12 | N935+ is a broad retrospective lexical-marking detector: it fires strongly... |
| 2026-12-17 12:17 | [20261217T121754Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T121754Z), revises [20261217T120925Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T120925Z) | review | VERIFIED | 0.71 | 0.12 | N935+ is a broad retrospective lexical-marking detector: it fires strongly... |
| 2026-12-17 12:09 | [20261217T120925Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T120925Z), revises [20261217T115008Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T115008Z) | review | NEEDS_REVISION | 0.78 | 0.12 | N935+ is a broad retrospective detector for a locally marked content token: it is... |
| 2026-12-17 12:03 | [20261217T120305Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T120305Z), revises [20261217T115008Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T115008Z) | review | VERIFIED | 0.82 | 0.12 | N935+ is a broad retrospective detector for a locally marked content token: it is... |
| 2026-12-17 11:50 | [20261217T115008Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T115008Z), revises [20261217T113322Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T113322Z) | review | REJECTED | 0.58 | 0.12 | N935+ is a broad retrospective detector for a token that completes a lexically marked... |
| 2026-12-17 11:33 | [20261217T113322Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T113322Z) | review | NEEDS_REVISION | 0.85 | 0.12 | N935+ is a broad retrospective detector for the completion of a lexically marked... |
| 2026-12-17 07:16 | [20261217T071624Z](EleutherAI--pythia-70m-L1-N935-positive-20261217T071624Z) | review | VERIFIED | 0.85 | 0.12 | N935+ is a broad retrospective detector for the completion of a lexically marked... |

<!-- Generated by openinterpretability. Only Discussion edits are kept. -->

## Discussion

<!-- Notes go here. The export keeps this section and regenerates the rest. -->
