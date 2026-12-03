# openai-community/gpt2 · L11/N1058− · scan stopped (default-on)

[← all experiments on this unit](openai-community--gpt2-L11-N1058-negative) · [wiki home](Home)

| | |
| --- | --- |
| Outcome | **default-on**, active on 70% of the scan's tokens |
| Date | 2026-11-30 03:45 UTC |
| Protocol | v0.10 |
| Selection | manual |
| Newest record | [20261028T102042Z](openai-community--gpt2-L11-N1058-negative-20261028T102042Z) |
| Corpus | mixed-v8 (11 presets, 500 docs, seed 2378824511) · 268 snippets · 199,955 tokens · 128-token windows every 64 tokens |
| Model revision | `607a30d783dfa663caf39e06633721c8d4cfcd7e` · float32 |

## What happened

The scan stopped before this attempt wrote a hypothesis. This unit is active on 70% of the scan's tokens. The limit is 50% (`max_active_share`, docs/PROTOCOL.md §1). At that density, a probe of a few words almost always has one active token. So no hard negative can stay inactive, and the unit can't be audited as a detector.

## What this changes

This attempt tested no hypothesis, so it gives no verdict. The unit's newest record keeps its status. This unit was chosen, not drawn at random, so this stop doesn't count in random-draw statistics.

## Discussion

<!-- Notes go here. The rest of this page is generated and write-once. -->
