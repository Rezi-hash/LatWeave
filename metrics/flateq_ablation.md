# Flat-Equality Ablation: meet vs. equality join (2Wiki tune pool, n = 1,000)

Purpose: isolate what the meet's matching semantics contribute to the end result,
with every other component held fixed. Aggregates are in `flateq_ablation/summary.json`
(containment caliber) and `flateq_ablation/summary_strict.json` (strict caliber plus
the per-question distribution); per-question rows are in `flateq_ablation/perq.jsonl`
(containment) and `flateq_ablation/perq_strict.jsonl` (strict).

## Protocol

| Component | Arm L (meet) | Arm F (equality join) |
|---|---|---|
| Lattice | one production lattice, built once from 2WikiMultihopQA and shared by both arms (identical extracted facts) | same lattice |
| Plans | single frozen plan per question, shared by both arms; deterministic execution; zero LLM calls | same plans |
| Entity / relation matching | alias expansion, relation aliasing and containment, token-subset resolution (precision gate 0.6) | exact string equality after unicode / case folding |
| Operators, labels, scorer | unchanged | unchanged |

- **Questions**: the first 1,000 tune-pool questions (dev minus the 1,258-question
  held-out split; the held-out split is untouched). Question-type distribution equals
  the pool: compositional 425, bridge_comparison 225, comparison 213, inference 137.
- **Scoring**: one shared scorer per caliber. **Strict Set-EM**: the returned label
  set equals `{gold}` (set equality; not the committed-single-answer caliber used in
  the 2Wiki main table). **Containment**: gold is in the returned label set (the
  paper's any-hit caliber; it does not penalize extra labels). The label list is the
  executor's declared answer-set output, capped at 10 labels per question on this
  domain (binding on 5 of the 1,000 questions); there is no ranker and no retrieval top-k.

## Result

| Arm | strict Set-EM | containment |
|---|---|---|
| Meet (production) | **0.753** | **0.881** |
| Flat equality | **0.704** | **0.808** |
| Difference | **+4.9 pp**, 95% CI [3.56, 6.24] pp | **+7.3 pp**, 95% CI [5.69, 8.91] pp |

Paired comparison: **49 questions are strict-correct only under meet, 0 only under
equality** (McNemar with continuity correction: χ² = 47.0, 1 df, p < 10⁻¹¹); under
containment, **73 vs. 0** (χ² = 71.0, p < 10⁻¹⁶). No question benefits from flattening
the matcher under either caliber.

## Per question type (strict)

| Type | n | meet | equality | Δ |
|---|---|---|---|---|
| bridge_comparison | 225 | 0.973 | 0.902 | +7.1 pp |
| comparison | 213 | 0.901 | 0.901 | 0 |
| compositional | 425 | 0.562 | 0.504 | +5.9 pp |
| inference | 137 | 0.752 | 0.693 | +5.8 pp |
| All | 1,000 | 0.753 | 0.704 | +4.9 pp |

Containment by type is in `flateq_ablation/summary.json` (`per_type`).

## Where the equality arm breaks

Of the 73 containment meet-only questions, 64 have a broken chain under the equality
arm: 60 `hop_empty` (an intermediate hop resolves to nothing once alias and containment
matching are removed) and 4 `seed_unresolved`. The remaining 9 keep an intact chain but
land on a shifted candidate set. The 49 strict meet-only questions break through the
same mechanism; the additional strict gap is the sub-set where meet also returns extra
labels.

## Reading

The degradation is strictly one-directional. The zero increment on `comparison` is
itself diagnostic — scalar operands resolve equally under either semantics, so meet's
contribution is the join under naming variance, while compare's contribution is the
lattice order.

Scope of the claim: this is a controlled ablation of the meet's matching semantics,
not a claim that conventional systems (relational DBs, knowledge graphs, or SQL/SPARQL
engines) are limited to exact string equality or cannot implement alias tables,
multi-value columns, or joins — a conventional system can emulate both alias resolution
(Arm K below) and set aggregation with added stages. Note also that `strict Set-EM` here is
label-set equality on this 1,000-question tune pool (0.753 for Arm L), not the committed
single-answer protocol EM on the 1,258-question held-out split (0.827). Unicode and case
folding are retained in Arm F as the standard normalization of an equality join, which
is generous to that arm — removing it would only widen the gap.

## Matching-equalized control (Arm K)

A third arm holds the matching semantics equal instead: the same extracted facts
are stored as flat triples, and the executor's own alias resolution (same source
as Arm L) is applied to entity and relation mentions — frozen plans,
zero LLM, same scorer. Per-question rows: `flateq_ablation/kg_perq.jsonl`; aggregates:
`flateq_ablation/kg_summary.json`.

| Subset | n | meet (Arm L) | flat + alias (Arm K) | Discordant (L only / K only) |
|---|---|---|---|---|
| meet types (compositional, inference) | 562 | 0.836 | 0.842 | 0 / 3 (95% CI for Δ: [−1.14, +0.07] pp) |
| full pool | 1,000 | 0.881 | 0.473 | 411 / 3 |

On the meet-type subset the gap closes and tilts slightly to the flat arm: once
naming variance is matched, the meet's join contributes nothing extra on these
questions. Arm K excludes the compare operator, so `comparison` and
`bridge_comparison` are N/A for this arm; the full-pool 0.881 vs 0.473 difference is
therefore driven by those two types (411 L-only = 219 `bridge_comparison` + 192
`comparison`, with `em_kg = 0`), not by matching or by complete-set semantics. The
valid matching-equalized comparison is the meet-type subset; complete-set semantics
is a separate property of the lattice representation (multi-value nodes) and is not
measured by Arm K.
