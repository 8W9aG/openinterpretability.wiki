# EleutherAI/pythia-70m · L5/N907+

[← wiki home](Home)

**Latest status:** VERIFIED (2026-12-03)

> A retrospective clause-level 'inanimate artifact description' dial whose level is set by the noun the clause is about, not by its function words: when the topic is a concrete made thing (engine, camera, guitar, lamp, oven, bicycle, hammer, printer) it holds a high band (0.7-1.0 of max) through the clause and peaks on the determiner, numeral, adjective or physical part noun that carries a part, material or property phrase (' a fixed', ' two', ' high', ' crystal', ' electric', ' camshaft'), so the identical tokens ' a fixed' reach 2.4-2.9 after 'The engine has'/'The camera has' but 0.00 after 'The policy has'/'The teacher has'. Topics that are persons, groups, cities, policies, plans, theories, budgets, dates, statistics or mathematics hold it at or near zero (<=0.25 of max), natural objects and places (mountain, river, tree, house) sit at 0.1-0.35, human works (song, film, painting) at 0.4-0.7, Chinese and Japanese text fires broadly at 0.2-1.2 on nearly every character whatever its topic, and German/French/other non-English Latin-script text is zero; it is not keyed to particular function words, since ' such as'->'notably', moving ' fixed' to predicative position, or swapping a part noun for ' budget' moves the peak by less than 0.1.

## Experiment history

| Date | Experiment | Kind | Status | Balanced acc. | Protocol | Hypothesis |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-03 06:59 | [20261203T065921Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T065921Z), revises [20261203T064911Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T064911Z) | review | VERIFIED | 0.90 | 0.10 | A retrospective clause-level 'inanimate artifact description' dial whose level is set... |
| 2026-12-03 06:49 | [20261203T064911Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T064911Z), revises [20261203T063526Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T063526Z) | review | NEEDS_REVISION | 0.85 | 0.10 | An attribute-specification unit: it fires strongly (0.6-1.0 of max) on the material... |
| 2026-12-03 06:35 | [20261203T063526Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T063526Z), revises [20261203T060707Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T060707Z) | review | REJECTED | 0.59 | 0.10 | A graded 'dense-nominal text' dial rather than a topic or apparatus detector: at the... |
| 2026-12-03 06:07 | [20261203T060707Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T060707Z), revises [20261203T052507Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T052507Z) | review | NEEDS_REVISION | 0.85 | 0.10 | A context-level dial for passages that describe a specific concrete physical object or... |
| 2026-12-03 05:25 | [20261203T052507Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T052507Z), revises [20261203T044306Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T044306Z) | review | NEEDS_REVISION | 0.74 | 0.10 | Retrospective broad accumulator over roughly a 100-token window of substantive... |
| 2026-12-03 04:43 | [20261203T044306Z](EleutherAI--pythia-70m-L5-N907-positive-20261203T044306Z), revises [20261202T115921Z](EleutherAI--pythia-70m-L5-N907-positive-20261202T115921Z) | review | NEEDS_REVISION | 0.82 | 0.10 | Retrospective 'detached specification' dial, not a topic detector: with a long window... |
| 2026-12-02 13:18 | [20261202T131804Z](EleutherAI--pythia-70m-L5-N907-positive-20261202T131804Z), revises [20261202T115921Z](EleutherAI--pythia-70m-L5-N907-positive-20261202T115921Z) | review | NEEDS_REVISION (self-reviewed) | 0.65 | 0.10 | Retrospective 'detached specification' dial, not a topic detector: with a long window... |
| 2026-12-02 11:59 | [20261202T115921Z](EleutherAI--pythia-70m-L5-N907-positive-20261202T115921Z), revises [20261202T104324Z](EleutherAI--pythia-70m-L5-N907-positive-20261202T104324Z) | review | NEEDS_REVISION (self-reviewed) | 0.76 | 0.10 | A retrospective "specification-register" detector: it accumulates over a long window... |
| 2026-12-02 10:43 | [20261202T104324Z](EleutherAI--pythia-70m-L5-N907-positive-20261202T104324Z), revises [20261130T010026Z](EleutherAI--pythia-70m-L5-N907-positive-20261130T010026Z) | review | NEEDS_REVISION (self-reviewed) | 0.80 | 0.10 | Fires on the token that closes a noun phrase and hands off to what that noun is... |
| 2026-11-30 01:00 | [20261130T010026Z](EleutherAI--pythia-70m-L5-N907-positive-20261130T010026Z), revises [20261130T002408Z](EleutherAI--pythia-70m-L5-N907-positive-20261130T002408Z) | review | NEEDS_REVISION | 0.82 | 0.10 | A graded dial for text stating the physical or measurable properties of a man-made... |
| 2026-11-30 00:24 | [20261130T002408Z](EleutherAI--pythia-70m-L5-N907-positive-20261130T002408Z), revises [20261130T000540Z](EleutherAI--pythia-70m-L5-N907-positive-20261130T000540Z) | review | NEEDS_REVISION | 0.68 | 0.10 | Fires inside a noun phrase before its head noun arrives, whatever the subject (device,... |
| 2026-11-30 00:05 | [20261130T000540Z](EleutherAI--pythia-70m-L5-N907-positive-20261130T000540Z), revises [20261129T232433Z](EleutherAI--pythia-70m-L5-N907-positive-20261129T232433Z) | review | NEEDS_REVISION | 0.82 | 0.10 | Fires on the property slots of a description whose subject is an inanimate physical or... |
| 2026-11-29 23:24 | [20261129T232433Z](EleutherAI--pythia-70m-L5-N907-positive-20261129T232433Z), revises [20261129T230954Z](EleutherAI--pythia-70m-L5-N907-positive-20261129T230954Z) | review | NEEDS_REVISION | 0.68 | 0.10 | Fires on the name of a device, machine or musical instrument (camera, microscope,... |
| 2026-11-29 23:09 | [20261129T230954Z](EleutherAI--pythia-70m-L5-N907-positive-20261129T230954Z) | review | NEEDS_REVISION | 0.82 | 0.10 | Fires while text describes the technical or physical specification of a device,... |

<!-- Generated by openinterpretability. Only Discussion edits are kept. -->

## Discussion

<!-- Notes go here. The export keeps this section and regenerates the rest. -->
