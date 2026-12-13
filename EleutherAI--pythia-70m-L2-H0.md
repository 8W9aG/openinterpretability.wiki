# EleutherAI/pythia-70m · L2/H0

[← wiki home](Home)

**Latest status:** NEEDS_REVISION (2026-12-12)

> L2H0 is a broad retrospective frame-closure head: it attends back to one earlier frame opener and writes hardest where the phrase or clause that opener introduced closes. It is active (0.25-1.10 of max) when (a) a superlative/degree word ('most', 'least', an -est form such as best, finest, longest, smallest, tallest, tiniest, or the same word used as a verb like 'best his rival') closes in a predicate nominal or partitive ('it was/it became/this is the most ADJ NOUN', 'one of the most ADJ NOUNs', 0.30-0.70) or is followed by 'ever' or a relative-clause subject pronoun (0.45-1.10); replacing the degree word with a plain adjective removes the peak and drops it to the 0.15-0.28 opening response; (b) a code declaration line has its keyword ('private/public/import/def/class', '#', a line break) after the text's first token (0.27-0.70), whereas a bare '#define' that opens the text is not seen and stays at 0.20; (c) a fronted subordinator clause in running text has its opener 8+ tokens back from its close and peaks on the comma or main-clause subject (0.35-0.75), while short standalone 'If/Although/When the X ..., the Y ...' clauses stay below the line (0.10-0.21) and only a main clause opening with a personal pronoun is active there ('as he ... , he noticed' 0.25, 'every time we use X, we increase' 0.48); (d) the text's first two tokens contain a capitalized name, a numeral, a conjunction or preposition, a punctuation or code marker, a degree word, or a split word fragment (0.25-0.37), whereas a text opening with an ordinary article, pronoun or auxiliary has its opening response below the line (0.12-0.25); and (e) a subword fragment (a mid-word piece such as ' Xen', 'ics', 'ox', 'th', 'ensible', or the 't' of a contraction like 'don't') is usually active at 0.25-0.37, except unstressed endings such as 'yer' (0.21). It stays below the line (0.10-0.25) on short, roughly 8-30 token single- or two-clause declarative prose with no degree/-est word, subordinator, relative or complement clause, code marker, line break or subword fragment (22 of 24 measured, e.g. 'The team won the match on Saturday' 0.14, 'They drank most of the coffee in the kitchen' 0.19, 'She admired a tall tower in the city' 0.25); attributive superlative object NPs stay below the line (0.16-0.25 in five of nine measured, e.g. 'chose the least costly option' 0.17, 'kept the tiniest puppy' 0.21, 'found the most scenic overlook' 0.24) except the two active lexical forms 'carried the smallest cabin bag on the ship' (0.59) and 'identified the smallest sample' (0.37), and mid-clause quantifier 'most of the X' stays below the line (0.19-0.23) while 'most' as a text's second token is active (0.34); it is not a lookahead head (copying score +0.27, no token's own logit in the OV top 10).

## Experiment history

| Date | Experiment | Kind | Status | Balanced acc. | Protocol | Hypothesis |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-12 14:54 | [20261212T145442Z](EleutherAI--pythia-70m-L2-H0-20261212T145442Z) | review | NEEDS_REVISION | 0.62 | 0.12 | L2H0 is a broad retrospective frame-closure head: it attends back to one earlier frame... |
| 2026-12-05 16:53 | [20261205T165315Z](EleutherAI--pythia-70m-L2-H0-20261205T165315Z) | review | NEEDS_REVISION | 0.65 | 0.11 | L2H0 is a broad retrospective degree-pointer: it fires most when the token it is... |
| 2026-12-05 13:21 | [20261205T132105Z](EleutherAI--pythia-70m-L2-H0-20261205T132105Z) | review | NEEDS_REVISION | 0.78 | 0.11 | L2H0 is a broad retrospective degree-scope head: on ordinary declarative English with... |
| 2026-12-02 09:12 | [20261202T091253Z](EleutherAI--pythia-70m-L2-H0-20261202T091253Z) | review | NEEDS_REVISION (self-reviewed) | 0.80 | 0.10 | A retrospective phrase-frame pointer: at each token it puts most of its attention... |
| 2026-11-28 10:52 | [20261128T105220Z](EleutherAI--pythia-70m-L2-H0-20261128T105220Z) | review | NEEDS_REVISION (self-reviewed) | 0.65 | 0.10 | L2H0 is a broad retrospective phrase-frame routing head: at each token it attends back... |
| 2026-11-28 05:02 | [20261128T050238Z](EleutherAI--pythia-70m-L2-H0-20261128T050238Z) | review | NEEDS_REVISION (self-reviewed) | 0.75 | 0.10 | L2H0 is a phrase-frame routing head: at each token it attends back (typically weight... |
| 2026-11-20 14:52 | [20261120T145201Z](EleutherAI--pythia-70m-L2-H0-20261120T145201Z) | review | NEEDS_REVISION (self-reviewed) | 0.75 | 0.10 | A constituent-closing head: at each token it attends (weight 0.4-0.95) to an earlier... |
| 2026-11-18 21:12 | [20261118T211215Z](EleutherAI--pythia-70m-L2-H0-20261118T211215Z) | review | NEEDS_REVISION (self-reviewed) | 0.75 | 0.10 | The head attends back to a maximum-degree superlative word in the noun phrase it is... |
| 2026-11-17 18:29 | [20261117T182931Z](EleutherAI--pythia-70m-L2-H0-20261117T182931Z) | review | VERIFIED | 0.93 | 0.10 | Phrase-frame head: it attends (weight >0.8) to one earlier token that opens the... |

<!-- Generated by openinterpretability. Only Discussion edits are kept. -->

## Discussion

<!-- Notes go here. The export keeps this section and regenerates the rest. -->
