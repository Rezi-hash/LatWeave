# X1b: Genuine beam-search control, local model (gSL5 W1)

Because the hosted endpoint cannot execute beam search (X1), we ran a genuine
`num_beams=5` arm on a local Qwen3-8B (fp16) with the identical retrieval
contexts, prompts, and the same 300 questions. Different model from Table 1 —
mechanism check only, absolute numbers not comparable.

| Caliber | EM | Notes |
|---|---|---|
| greedy (num_beams=1) | 0.287 | 129/300 abstentions |
| beam top-1 (num_beams=5) | 0.290 | +0.33pp; same abstention count |
| beam any-of-5 (oracle) | 0.517 | requires the gold to select |
| LatWeave strict (same 300 questions) | 0.830 | model-independent execution |

The 5 beams are 4.83/5 distinct — real exploration, unlike the hosted
endpoint's degenerate sampling — yet the deployable top-1 output barely
moves. Beam diversity is tested here, not by the low-diversity sampling arm.
