# EleutherAI/pythia-70m · L0/N1360− · scan stopped (default-on)

[← all experiments on this unit](EleutherAI--pythia-70m-L0-N1360-negative) · [wiki home](Home)

| | |
| --- | --- |
| Outcome | **default-on**, active on 54% of the scan's tokens |
| Date | 2026-11-26 06:26 UTC |
| Protocol | v0.10 |
| Selection | manual |
| Newest record | [20261126T062314Z](EleutherAI--pythia-70m-L0-N1360-negative-20261126T062314Z) |
| Corpus | NeelNanda/pile-10k@127bfedc (data/*.parquet, first 500 docs) · 462 snippets · 199,997 tokens · 1024-token windows every 512 tokens |
| Model revision | `a39f36b100fe8a5377810d56c3f4789b9c53ac42` · float32 |

## What happened

The scan stopped before this attempt wrote a hypothesis. This unit is active on 54% of the scan's tokens. The limit is 50% (`max_active_share`, docs/PROTOCOL.md §1). At that density, a probe of a few words almost always has one active token. So no hard negative can stay inactive, and the unit can't be audited as a detector.

## What this changes

This attempt tested no hypothesis, so it gives no verdict. The unit's newest record keeps its status. This unit was chosen, not drawn at random, so this stop doesn't count in random-draw statistics.

## Discussion

<!-- Notes go here. The rest of this page is generated and write-once. -->
