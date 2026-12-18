# EleutherAI/pythia-70m · L1/N1899+

[← wiki home](Home)

**Latest status:** VERIFIED (2026-12-18)

> General rule: this is a retrospective, sparse detector of contextually marked content-completion. It fires strongly when the current token is a non-initial or final tokenizer piece of a low-frequency, vivid, or evaluatively loaded word or collocation (-ivers in 'sent shivers', -us in 'humus', -racting in 'distracting', -ive in scare-quoted 'incentive', -ceptions in 'misconceptions', -usted in 'disgusted', -sembling in 'dissembling', -ms in plural 'harms', -ropic in 'entropic', -ulsion in 'revulsion'), and it crosses weakly on a small context-sensitive whole-token band of stance, spatial, modal, or social terms ('well' in 'how/very well' or 'well documented', 'above' in foregrounded 'hung/stood/towered above', 'ahead' in 'go ahead', 'outward' in 'no outward sign' or 'outward violence', 'trusted' in personal-evaluative frames, 'would prefer', and occasional marked nouns such as 'discipline', 'trauma', or 'media' in 'social media'). Its weak band also includes ordinary non-English prose: Chinese character pieces can cross weakly (the measured Chinese weather sentence and the 京官日常開支 near miss), non-initial pieces of long Greek words can touch the line (προγραμμάτ), book-title abstract plurals can cross at a final -ies piece ('Learning Difficulties'), short vivid narrative verbs can cross at a final consonant piece ('trod'), and modal 'would prefer' can cross. It stays below on ordinary predictable prose and long plain paragraphs unless they contain one of these learned marked pieces (then a single weak piece can carry the paragraph over, as in the measured science-project/funnels paragraph), on code, on common predictable derivational pieces (incomprehensible, misinterpretations, assembling, better, and 'shivered' at -ivered), and on bare or neutral uses (performed well, generic path 'outward', 'forward', legal 'in trust', community/'in trust' trust, neutral scare-free 'incentive', singular 'harm', and vaccine-caused harm).

## Experiment history

| Date | Experiment | Kind | Status | Balanced acc. | Protocol | Hypothesis |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-18 13:55 | [20261218T135551Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T135551Z), revises [20261218T095255Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T095255Z) | review | VERIFIED | 0.93 | 0.12 | General rule: this is a retrospective, sparse detector of contextually marked... |
| 2026-12-18 10:04 | [20261218T100417Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T100417Z), revises [20261218T095255Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T095255Z) | review | VERIFIED | 0.82 | 0.12 | General rule: this is a retrospective, sparse detector of contextually marked... |
| 2026-12-18 09:52 | [20261218T095255Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T095255Z), revises [20261218T092920Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T092920Z) | review | NEEDS_REVISION | 0.97 | 0.12 | Retrospective, sparse detector that crosses when a clause's marked content is... |
| 2026-12-18 09:29 | [20261218T092920Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T092920Z), revises [20261218T090025Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T090025Z) | review | NEEDS_REVISION | 0.71 | 0.12 | General rule: this is a retrospective, sparse detector of the final or non-initial... |
| 2026-12-18 09:11 | [20261218T091135Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T091135Z), revises [20261218T090025Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T090025Z) | review | VERIFIED | 0.74 | 0.12 | General rule: this is a retrospective, sparse detector of the final or non-initial... |
| 2026-12-18 09:00 | [20261218T090025Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T090025Z), revises [20261218T084334Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T084334Z) | review | NEEDS_REVISION | 0.92 | 0.12 | General rule: this is a retrospective, sparse detector that fires on (i) a late or... |
| 2026-12-18 08:43 | [20261218T084334Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T084334Z), revises [20261218T022749Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T022749Z) | review | NEEDS_REVISION | 0.72 | 0.12 | General rule: this is a retrospective detector of foregrounded affect, stance, or... |
| 2026-12-18 02:37 | [20261218T023716Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T023716Z), revises [20261218T022749Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T022749Z) | review | VERIFIED | 0.85 | 0.12 | General rule: this is a retrospective detector of foregrounded affect, stance, or... |
| 2026-12-18 02:27 | [20261218T022749Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T022749Z), revises [20261217T235238Z](EleutherAI--pythia-70m-L1-N1899-positive-20261217T235238Z) | review | REJECTED | 0.57 | 0.12 | General rule: this is a retrospective salience marker for the current token. It fires... |
| 2026-12-18 00:02 | [20261218T000233Z](EleutherAI--pythia-70m-L1-N1899-positive-20261218T000233Z), revises [20261217T235238Z](EleutherAI--pythia-70m-L1-N1899-positive-20261217T235238Z) | review | VERIFIED | 0.80 | 0.12 | General rule: this is a retrospective salience marker for the current token. It fires... |
| 2026-12-17 23:52 | [20261217T235238Z](EleutherAI--pythia-70m-L1-N1899-positive-20261217T235238Z) | review | NEEDS_REVISION | 0.68 | 0.12 | General rule: this pole is a retrospective leaf-token detector for morphologically... |
| 2026-12-17 23:06 | [20261217T230610Z](EleutherAI--pythia-70m-L1-N1899-positive-20261217T230610Z) | review | VERIFIED | 0.90 | 0.12 | General rule: this pole is a retrospective leaf-token detector for morphologically... |

<!-- Generated by openinterpretability. Only Discussion edits are kept. -->

## Discussion

<!-- Notes go here. The export keeps this section and regenerates the rest. -->
