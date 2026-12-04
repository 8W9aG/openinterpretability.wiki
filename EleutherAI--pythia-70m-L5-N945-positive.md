# EleutherAI/pythia-70m · L5/N945+

[← wiki home](Home)

**Latest status:** NEEDS_REVISION (2026-12-03)

> N945+ is a retrospective detector of the word that bounds the reference of a noun phrase: it peaks on the token that carries a count, measure, partitive or possession, on a relator preposition introducing a rate, source, range or opponent, or on an attributive adjective giving the noun's size, shape, position or material -- ses, les, los, des, de, deux, 000, mile, iers (premiers), es (différentes), que (chaque), 's, per, of, against, circular, thin, lower, upper, narrow, wide, left, wooden, folded, rounded, large (measured 0.9-2.5 of its 2.45 max), strongest when the word opens a measure, rate or partitive frame (tons per year, rights of black, one count of theft, deux premiers points). The pole reacts to the modifier itself, not to the material that follows (swapping the following noun leaves the peak unchanged), and falls to the bulk (0-0.35 of max) for the same words as predicate, verb or bare mention ('was thin', 'to thin', 'she folded'), for plain head nouns, for evaluative or quality adjectives (beautiful, good, fresh, ancient), for vague quantifiers (many, several), and for locative prepositions (in, under, inside, beside, across); articles and the remaining prepositions are graded and inconsistent (0-0.65) and are not predicted active, and a shape adjective before a non-physical head ('a circular top') can also fall to the bulk.

## Experiment history

| Date | Experiment | Kind | Status | Balanced acc. | Protocol | Hypothesis |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-03 13:16 | [20261203T131637Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T131637Z), revises [20261203T115639Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T115639Z) | review | NEEDS_REVISION | 0.62 | 0.10 | N945+ is a retrospective detector of the word that bounds the reference of a noun... |
| 2026-12-03 12:56 | [20261203T125649Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T125649Z), revises [20261203T123728Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T123728Z) | review | NEEDS_REVISION | 0.62 | 0.10 | N945+ is a retrospective, graded detector of a modifier that states a definite... |
| 2026-12-03 12:37 | [20261203T123728Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T123728Z), revises [20261203T122538Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T122538Z) | review | NEEDS_REVISION | 0.82 | 0.10 | N945+ fires retrospectively on non-head material that occupies a nominal phrase's... |
| 2026-12-03 12:25 | [20261203T122538Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T122538Z), revises [20261203T115639Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T115639Z) | review | NEEDS_REVISION | 0.62 | 0.10 | N945+ retrospectively marks a closed pre-nominal modifier slot in an open noun phrase:... |
| 2026-12-03 11:56 | [20261203T115639Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T115639Z), revises [20261203T111829Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T111829Z) | review | NEEDS_REVISION | 0.82 | 0.10 | The pole fires retrospectively on a noun-phrase-internal dependent token -- a... |
| 2026-12-03 11:37 | [20261203T113737Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T113737Z), revises [20261203T111829Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T111829Z) | review | NEEDS_REVISION (self-reviewed) | 0.62 | 0.10 | The pole fires retrospectively on a noun-phrase-internal dependent token -- a... |
| 2026-12-03 11:18 | [20261203T111829Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T111829Z), revises [20261203T101346Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T101346Z) | review | NEEDS_REVISION | 0.70 | 0.10 | The pole fires retrospectively when the current token is a noun-phrase-internal... |
| 2026-12-03 10:47 | [20261203T104701Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T104701Z), revises [20261203T101346Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T101346Z) | review | REJECTED (self-reviewed) | 0.57 | 0.10 | The pole fires retrospectively when the current token is a noun-phrase-internal... |
| 2026-12-03 10:13 | [20261203T101346Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T101346Z), revises [20261203T093107Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T093107Z) | review | REJECTED | 0.57 | 0.10 | The pole is a lookahead unit: it fires on the token immediately before a highly... |
| 2026-12-03 09:31 | [20261203T093107Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T093107Z), revises [20261203T090636Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T090636Z) | review | REJECTED | 0.51 | 0.10 | N945+ is a role-independent lexical detector for a bounded set of short,... |
| 2026-12-03 09:06 | [20261203T090636Z](EleutherAI--pythia-70m-L5-N945-positive-20261203T090636Z), revises [20261202T122138Z](EleutherAI--pythia-70m-L5-N945-positive-20261202T122138Z) | review | REJECTED | 0.57 | 0.10 | A multilingual, position-driven 'modifier-slot-closing' marker: the pole is strongest... |
| 2026-12-02 13:25 | [20261202T132559Z](EleutherAI--pythia-70m-L5-N945-positive-20261202T132559Z), revises [20261202T122138Z](EleutherAI--pythia-70m-L5-N945-positive-20261202T122138Z) | review | NEEDS_REVISION (self-reviewed) | 0.60 | 0.10 | A multilingual, position-driven 'modifier-slot-closing' marker: the pole is strongest... |
| 2026-12-02 12:21 | [20261202T122138Z](EleutherAI--pythia-70m-L5-N945-positive-20261202T122138Z) | review | REJECTED (self-reviewed) | 0.55 | 0.10 | Fires on the word-final token of a pre-nominal modifier — attributive adjective,... |

<!-- Generated by openinterpretability. Only Discussion edits are kept. -->

## Discussion

<!-- Notes go here. The export keeps this section and regenerates the rest. -->
