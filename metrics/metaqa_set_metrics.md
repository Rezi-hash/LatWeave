# MetaQA answer-set metrics (test split, n = 39,093)

Reference values computed offline from the cached per-question predictions of the
deterministic meet-chain executor (no LLM calls at evaluation time).

## Definitions

Notation (matching the paper's Table 2): `Â` = returned answer set (the executor's
declared answer-set output); `A*` = gold answer set (the benchmark's reference answer
set); `|Â|` and `|A*|` are their cardinalities.

For a returned set `Â` and gold set `A*`:

- precision `P = |Â ∩ A*| / |Â|` (P := 0 when `Â = ∅`; 69 questions return the empty set)
- recall `R = |Â ∩ A*| / |A*|`
- set-F1 `= 2PR / (P + R)`, computed per question and averaged (macro)
- strict Set-EM: `Â = A*`; any-hit: `Â ∩ A* ≠ ∅`

`micro` pools intersections over the whole split; `macro` averages per question.
Terminology: **strict Set-EM** here means set equality `Â = A*` (the paper's Table 2
caption); it is distinct from the **strict single-answer** EM in §5.4 (committed label
only), which is used for the single-answer benchmarks.

## Main table

| Split | n | micro P | micro R | macro P | macro R | set-F1 | strict Set-EM | any-hit |
|---|---|---|---|---|---|---|---|---|
| 1-hop | 9,947  | 0.9315 | 0.9984 | 0.9714 | 0.9989 | 0.9798 | 0.9447 | 0.9990 |
| 2-hop | 14,872 | 0.9417 | 0.9996 | 0.9114 | 0.9983 | 0.9448 | 0.6239 | 0.9983 |
| 3-hop | 14,274 | 0.9498 | 0.9970 | 0.9003 | 0.9955 | 0.9369 | 0.5304 | 0.9955 |
| All   | 39,093 | 0.9461 | 0.9979 | 0.9226 | 0.9974 | 0.9508 | 0.6714 | 0.9975 |

## By gold answer-set size (singleton rows cited in the responses)

| Subset | n | any-hit | micro R | strict Set-EM | set-F1 | micro P | macro P | mean \|Â\| | mean FP | empty | EM misses ∩ gold |
|---|---|---|---|---|---|---|---|---|---|---|---|
| All | 39,093 | 0.9975 | 0.9979 | 0.6714 | 0.9508 | 0.9461 | 0.9226 | 8.17 | 0.44 | 69 | 12,747 (99.2%) |
| \|A\*\| = 1 | 14,834 | 0.9974 | 0.9974 | 0.8332 | 0.9393 | 0.8150 | 0.9121 | 1.22 | 0.23 | 27 | 2,436 (98.5%) |
| \|A\*\| ≥ 2 | 24,259 | 0.9975 | 0.9979 | 0.5724 | 0.9578 | 0.9540 | 0.9291 | 12.42 | 0.57 | 42 | 10,311 (99.4%) |

"mean FP" = mean per-question false positives, `|Â \ A*|`; per-question distribution: median 0,
P90 1, P99 4, P99.9 7, and 2.6% of questions return ≥ 3 extras (max 270 for a single
high-fan-out question). "set-F1" is the per-question macro average, matching the main table.

"empty" counts questions whose returned set is ∅ (these score 0 on precision and on both EM
measures). "EM misses ∩ gold" counts strict-EM misses whose returned set still intersects
the gold set—extra entities rather than wrong ones. Of the 12,747 intersecting misses,
12,742 contain all gold labels plus extras (strict supersets); 5 intersect the gold set
but miss at least one gold label. "EM misses ∩ gold" is therefore an intersection count,
not a strict-superset count.

## Grouped gold answer-set size buckets (buckets cited in the response)

| \|A*\| bucket | n | any-hit | complete recall (`A*⊆Â`) | strict Set-EM | set-F1 | EM misses | misses ∩ gold | empty |
|---|---|---|---|---|---|---|---|---|
| 1 | 14,834 | 0.9974 | 0.9974 | 0.8332 | 0.9393 | 2,474 | 2,436 | 27 |
| 2 | 5,729 | 0.9977 | 0.9977 | 0.7413 | 0.9410 | 1,482 | 1,469 | 11 |
| 3–5 | 7,277 | 0.9974 | 0.9968 | 0.6442 | 0.9469 | 2,589 | 2,570 | 12 |
| 6–10 | 4,041 | 0.9968 | 0.9968 | 0.5494 | 0.9626 | 1,821 | 1,808 | 9 |
| ≥11 | 7,212 | 0.9978 | 0.9976 | 0.3788 | 0.9796 | 4,480 | 4,464 | 10 |
| All | 39,093 | 0.9975 | 0.9973 | 0.6714 | 0.9508 | 12,846 | 12,747 | 69 |

Any-hit stays ≥0.9968 in every grouped bucket; strict Set-EM falls 0.833→0.379 as the
gold set grows. Column note: `complete recall` (`A* ⊆ Â`) equals paper Table 2's
`recall (complete)` column (0.9973 on All) and equals `any-hit` whenever `|A*| = 1`;
it differs from the main table's `micro R` (`Σ|Â∩A*| / Σ|A*|`, 0.9979 on All, macro R
0.9974), which averages element-wise recall rather than per-question completeness.

## Singleton gold (`|A*| = 1`) by hop

| hop | n | any-hit | strict Set-EM | mean \|Â\| |
|---|---|---|---|---|
| 1 | 6,636 | 0.9991 | 0.9450 | 1.146 |
| 2 | 5,942 | 0.9970 | 0.7890 | 1.224 |
| 3 | 2,256 | 0.9938 | 0.6210 | 1.453 |
| All | 14,834 | 0.9974 | 0.8332 | 1.224 |

Within singleton gold, strict Set-EM still falls across hops while any-hit stays
≥0.9938; both gold-set size and hop depth contribute to the strict-EM collapse.

Reading: micro precision is flat-to-slightly-rising over hop depth
(0.9315 → 0.9498) and recall stays ≈ 0.998, while strict Set-EM collapses
(0.9447 → 0.5304). The exactness loss therefore sits in set size and enumeration
completeness, not in discriminating wrong entities.

Note on singleton-gold questions (`|A*| = 1`, n = 14,834): because `A*` has one
element, `gold ∈ Â` and `A* ⊆ Â` coincide, so any-hit = complete recall = 0.9974 (14,796/14,834 = 0.99744). Strict
Set-EM is nevertheless only 0.8332 (12,360/14,834 strict hits, each with `|Â|=1`)
and micro precision 0.8150 (14,796 / Σ|Â| = 14,796/18,154 = 0.8150, mean `|Â|` =
1.224): the remaining rows partition exactly as 27 empty (`|Â|=0`), 2,436 strict
supersets that return gold plus further KB values for the same name-keyed point,
and 11 other non-empty strict misses without gold (`12,360 + 27 + 2,436 + 11 =
14,834`). Between 16.42% (`2,436/14,834`, gold plus extras, guaranteed multi-label)
and 16.50% (`2,447/14,834`, all non-empty misses) of singleton-gold questions
return more than one label — summarized as ≈16.5% multi-label returns.
The four numbers are therefore consistent—any-hit equals complete recall, not set-EM.

## Ranking

The executor returns an unordered set, so MRR/NDCG are not defined without an
internal ordering. The fixed-order Hits@1 (normalized lexicographically-first
answer) is 0.970 / 0.910 / 0.902 at 1/2/3-hop; it is an order-invariant floor,
and within the returned set it is statistically indistinguishable from a random
pick (0.971 / 0.911 / 0.900).

## Baseline comparisons (Set-F1 and strict Set-EM)

Recomputed under the identical set scorer and normalization as the tables above; full tables, protocols and per-question files are in `metrics/metaqa_bfs_and_rag_baselines.md`:

- **Same-model KG BFS on the same frozen Qwen3.7-Plus 9-shot planner chains (test, all n=39,093; zero-LLM execution):**
  - KG BFS without direction fallback: strict Set-EM 0.9443 / 0.6239 / 0.5199 (all 0.6675), macro Set-F1 0.9794 / 0.9448 / 0.9173 (all 0.9435), any-hit 0.9986 / 0.9983 / 0.9744 (all 0.9897) at 1/2/3-hop. Without fallback its normalized answer sets are identical to the cached lattice meet executor (without fallback) on 39,093/39,093 rows.
  - LatWeave Table 2 (direction-fallback policy on the same chains): strict Set-EM 0.9447 / 0.6239 / 0.5304 (all 0.6714), macro Set-F1 0.9798 / 0.9448 / 0.9369 (all 0.9508). Per-row sets: `per_question_outputs/metaqa_llm_chain_bfs_perq.jsonl`.
  - Official LLM-Plan+BFS [40] (GPT-5-mini planner, different prompt) publishes Hit Rate 0.999/0.999/0.970 and pooled micro F1 0.912/0.983/0.923 but no per-question answer sets, so its strict Set-EM and question-macro Set-F1 are not recomputable.
- **Same-corpus subgraph-RAG on paired dev items (n=1,000 per hop, 3,000 total; RAG reader Qwen3.7-Plus, grounded to its ≤60-triple window):**
  - RAG strict Set-EM 0.883 / 0.729 / 0.057 (all 0.5563), macro Set-F1 0.9353 / 0.8691 / 0.1434 (all 0.6493), any-hit 0.965 / 0.944 / 0.364 (all 0.7577). (The run's `hits@1` field equals any-hit on 3,000/3,000 rows.)
  - LatWeave on the exact same 3,000 questions (untruncated full-KB lattice): strict Set-EM 0.949 / 0.616 / 0.550 (all 0.7050), macro Set-F1 0.9804 / 0.9423 / 0.9388 (all 0.9538), any-hit 0.997 / 0.999 / 0.996 (all 0.9973). 2-hop RAG strict Set-EM is higher due to LW's superset returns; at 3-hop LW leads by +49.3pp strict Set-EM and +0.795 Set-F1. On the 155 (2-hop) and 936 (3-hop) items whose complete gold set is absent from RAG's window, RAG strict Set-EM is literally 0/155 and 0/936.
  - Per-row sets: `metrics/metaqa_subgraph_rag_dev_paired_perq.jsonl`; aggregates: `metrics/metaqa_bfs_and_open_rag_summaries.json`.
