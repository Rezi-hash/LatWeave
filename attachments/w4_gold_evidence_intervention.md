# W4/Q4 supplement: gold-evidence intervention (kjhW W4/Q4)

This note carries the details behind the W4/Q4 response; the response itself states the
numbers only. Framing first, then the quantification.

## Framing (stance)

W4 names a failure channel shared by all LLM-calling pipelines: the frontend LLM can
mis-extract facts or misread questions, and wrong inputs are faithfully executed. We confine
LLM involvement to a narrow frontend; the rest of the system is detectable, attributable, and
abstainable. Provenance flags such inputs but cannot automatically prevent them; there is
**no deployable pre-execution detector** — static checks below are partial diagnosis only.
Our contribution is verifiable abstention with anchored precision under strict low leak, not
perfect fact extraction. **Deterministic execution is an executor-level guarantee, not an
end-to-end reliability claim.**

## Design

936 questions (2Wiki dev-tune: 1,000 minus 64 with empty plan graphs). Gold-evidence
intervention: for each question, the plan's required edges are checked against gold evidence.
Required-edge gold absent in 211/2,272 required edges (9.29%; a triage pool, not an error
rate). On the plan side, 54 automatic plan diffs were adjudicated item by item: 18 genuine
edge errors, 36 aliases/acceptable alternative paths. Plan error rate at question level is
**not separately adjudicated**; we report only the oracle correction impact (below).

## Pre-execution detection (partial diagnosis only)

Static checks catch 5/18 of the genuine errors; the remaining 13/18 are well-formed but
semantically wrong, i.e. not detectable without semantic adjudication. This is partial
diagnosis, **not** a deployable pre-execution detector.

## Accuracy ceiling (strict Set-EM, T=0; offline deterministic replay)

`strict Set-EM` = returned label set equals `{gold}` (set equality on the label list, not
committed-single-answer protocol EM). Deltas are computed from unrounded proportions
(e.g., 0.869658 − 0.775641 = 9.4017pp → +9.40pp; rounded 4-decimal endpoints give 9.41pp).
McNemar discordant counts are given as corrected-only vs original-only.

| arm | strict Set-EM | delta (unrounded) | discordant (corrected vs original) |
|---|---|---|---|
| original | 0.7756 | — | |
| fact-corrected | 0.8515 | +7.59 pp | 72 v 1 |
| plan-corrected | 0.7927 | +1.71 pp | 16 v 0 |
| both corrected | 0.8697 | +9.40 pp | 89 v 1 |

All numbers are **oracle upper-bound estimates** (correction uses gold evidence), not
deployable detection rates. No gold pruning: all questions retained in every arm.
11 lifespan corrections are benchmark-proxy.

## Reproduction

All four arms are computed by deterministic offline replay (zero LLM calls) over the
936 questions with frozen plans and gold-evidence labels (sampling: 936 = 1,000 tune-pool
questions − 64 with empty plan graphs, exclusion categories summing to 64). Per-question
labels are not separately shipped in this package, so the full audit aggregates are stated
here: strict Set-EM original / fact-corrected / plan-corrected / both-corrected =
0.775641 / 0.851496 / 0.792735 / 0.869658 (rounded to 0.7756 / 0.8515 / 0.7927 / 0.8697 in
the table above). Containment (`gold ∈` returned label set, i.e., any-hit on singleton
gold) for original vs fact-corrected is 0.8985 vs 0.9658. Correspondence to response W4/Q4:
A = original (0.776), B = fact-corrected (0.851, discordant 72 vs 1), C = plan-corrected
(0.793, 16 vs 0), D = both-corrected (0.870, 89 vs 1).
