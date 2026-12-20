# X1: Beam-objective proxy on the hosted endpoint (gSL5 W1)

The hosted API exposes only the chat-completions route; beam decoding cannot
be issued there. We therefore reranked K=5 samples (T=0.7) by the model's own
sequence log-likelihood — the objective beam search optimizes.

| Caliber | EM |
|---|---|
| beam@5 (sum log-prob) | 0.420 |
| beam@5 (length-normalised) | 0.423 |
| single draw T=0.7 | 0.400 |
| greedy T=0 (same retrieval) | 0.423 |
| union of five draws | 0.443 |
| LatWeave strict (same 300 questions) | 0.830 |

The five samples are byte-identical on 255/300 questions (mean 1.20 distinct;
per-token log-prob ≈ −0.048, p≈0.95), so alternative beams carry almost no
probability mass on this task. We do not claim this bounds real beam search;
see X1b for a genuine beam control.
