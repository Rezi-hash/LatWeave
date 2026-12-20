# MetaQA baseline comparisons in Strict Set-EM and Set-F1: same-model LLM-planned chain + KG BFS, and same-corpus subgraph-RAG

Prepared for 81vi W5/Q5 (also relevant to kjhW W1–W3, gSL5 W1–W2). All numbers below are computed from the per-question files listed in Section 4 and are reproduced exactly by `metrics/metaqa_bfs_and_open_rag_summaries.json`. Every set metric uses `strip().lower()` label normalization, matching `metrics/metaqa_set_metrics.md`.

Definitions: strict Set-EM is `Â = A*`; macro Set-F1 is per-question `2|Â∩A*|/(|Â|+|A*|)` averaged over questions (0 when both sets are empty); any-hit is `Â ∩ A* ≠ ∅` (coverage only); micro P/R pool element counts across all questions in the slice (`micro F1 = 2PR/(P+R)`).

---

## 1. Same-model LLM-planned relation chain + KG BFS (MetaQA official test, n = 39,093)

**Protocol and provenance.** To separate planner quality from executor algebra on identical plans, we evaluate the exact frozen planner chains produced by our planner model (`Qwen3.7-Plus`, non-thinking, temperature 0.0, seed 88) during the main MetaQA test run. Those chains come from the paper's frozen 9-shot directed relation-chain prompt (one relation from the closed 9-relation vocabulary plus forward/reverse direction per hop; seed entity matched by exact bracket match). No new LLM calls are needed: execution below is zero-LLM deterministic traversal on the raw knowledge graph (134,741 triples, 9 relations), starting from the seed entity and expanding the node set hop by hop along each planned relation in the planned direction.

Three arms are compared on identical questions and chains:
- **KG BFS (no fallback):** pure breadth-first set expansion along the planned directed relation chain on the raw KG triples; an empty intermediate frontier stays empty.
- **KG BFS + direction fallback (= LatWeave Table 2):** same KG BFS, except when a hop's frontier in the planned direction is empty, retry that hop in the opposite direction. This is the direction-fallback policy used by LatWeave's paper MetaQA run: this zero-LLM KG BFS reproduces every published Table 2 aggregate (any-hit 0.9990/0.9983/0.9955, strict Set-EM 0.6714, macro Set-F1 0.9508, micro P 0.9315/0.9417/0.9498, empty counts 7/18/44) to four decimals.
- **Lattice meet chain (no fallback):** the meet executor without direction fallback, taken from cached per-question predictions. It returns the **exact same normalized label set as KG BFS (no fallback) on 39,093 / 39,093 questions (100.000%)**.

### Main table (test, n = 39,093; values rounded to 4 decimals from exact aggregates in the JSON)

| Arm | Hop | n | any-hit | strict Set-EM | macro Set-F1 | micro P | micro R | micro F1 | mean \|Â\| | mean \|A*\| | empty |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| KG BFS (no fallback) | 1-hop | 9947 | 0.9986 | 0.9443 | 0.9794 | 0.9315 | 0.9981 | 0.9636 | 2.08 | 1.95 | 11 |
| KG BFS (no fallback) | 2-hop | 14872 | 0.9983 | 0.6239 | 0.9448 | 0.9417 | 0.9996 | 0.9698 | 6.59 | 6.21 | 18 |
| KG BFS (no fallback) | 3-hop | 14274 | 0.9744 | 0.5199 | 0.9173 | 0.9511 | 0.9809 | 0.9657 | 13.81 | 13.39 | 364 |
| KG BFS (no fallback) | **All** | 39,093 | **0.9897** | **0.6675** | **0.9435** | **0.9469** | **0.9877** | **0.9668** | **8.08** | **7.75** | **393** |
| KG BFS + direction fallback (LatWeave) | 1-hop | 9947 | 0.9990 | 0.9447 | 0.9798 | 0.9315 | 0.9984 | 0.9638 | 2.08 | 1.95 | 7 |
| KG BFS + direction fallback (LatWeave) | 2-hop | 14872 | 0.9983 | 0.6239 | 0.9448 | 0.9417 | 0.9996 | 0.9698 | 6.59 | 6.21 | 18 |
| KG BFS + direction fallback (LatWeave) | 3-hop | 14274 | 0.9955 | 0.5304 | 0.9369 | 0.9498 | 0.9970 | 0.9728 | 14.05 | 13.39 | 44 |
| KG BFS + direction fallback (LatWeave) | **All** | 39,093 | **0.9975** | **0.6714** | **0.9508** | **0.9461** | **0.9979** | **0.9713** | **8.17** | **7.75** | **69** |

### Strict Set-EM by gold-set size (all hops, test)

| Gold size \|A*\| | n | KG BFS (no fallback) strict Set-EM | LatWeave (direction fallback) strict Set-EM | KG BFS (no fallback) any-hit | LatWeave (direction fallback) any-hit |
|---|---:|---:|---:|---:|---:|
| 1 | 14,834 | 0.8306 | 0.8332 | 0.9937 | 0.9974 |
| 2 | 5,729 | 0.7375 | 0.7413 | 0.9904 | 0.9977 |
| 3–5 | 7,277 | 0.6398 | 0.6442 | 0.9902 | 0.9974 |
| 6–10 | 4,041 | 0.5437 | 0.5494 | 0.9844 | 0.9968 |
| ≥11 | 7,212 | 0.3735 | 0.3788 | 0.9832 | 0.9978 |

### What this establishes (and what it does not)

1. **Strict Set-EM decline is not a meet-executor artifact.** Given the identical planned chains, plain KG BFS also drops from 0.9443 to 0.5199 strict Set-EM (overall 0.6675), and its macro Set-F1 is 0.9794 → 0.9173 (overall 0.9435) versus LatWeave's 0.9798 → 0.9369 (overall 0.9508). Requiring exact set equality on answer sets averaging 13.39 gold entities at 3-hop (gold size ≥11 bucket alone drops to 0.3735 for BFS and 0.3788 for LatWeave), compounded by upstream planner chain errors, accounts for the steep Strict Set-EM decline.
2. **Upstream planner chain accuracy bounds no-fallback traversal.** Exact match of the planned chain against the template oracle chain is **0.9986 / 0.9973 / 0.9742** at 1/2/3-hop. Without direction fallback, 3-hop any-hit (0.9744) sits right at that 3-hop chain-match rate (0.9742). Direction fallback recovers wrong-direction hops when the directed frontier is empty, lifting 3-hop any-hit from 0.9744 to 0.9955 (+2.11pp) and strict Set-EM from 0.5199 to 0.5304 (+1.05pp), and reducing empty answer sets from 364 to 44.
3. **Scope honesty on executor vs. policy:** on MetaQA's pure single-relation chain lookups (no value predicates beyond the seed, no cross-dimension conjunction, no comparison), relation-directed BFS and meet are extensionally equivalent, and we observe 100% set identity on 39,093/39,093 rows. MetaQA therefore tests join/chain traversal, not the value-constrained meet, compare and abstention semantics where LatWeave differs from flat triples (see `metrics/flateq_ablation.md` Arm K and `attachments/x4_sqlprog_arms.md`). LatWeave's margin over *un-fallbacked* KG BFS on MetaQA comes from the direction-fallback policy, which is orthogonal to the executor and can be wrapped around either traversal engine. We do not claim this MetaQA margin as a join-algebra advantage.

---

## 2. Official published LLM-Plan + BFS values (Shrestha & Kim) and why official strict Set-EM is unavailable

Official LLM-Plan + BFS (reference [40] in the paper; Shrestha & Kim) uses **GPT-5-mini** as planner and a different prompt allowing **1–2 relation labels per hop** expanded by BFS (Algorithm 1). Its Table II reports (per hop 1/2/3):

| Published metric (their Table II) | 1-hop | 2-hop | 3-hop |
|---|---:|---:|---:|
| Hit Rate (= our any-hit) | 0.999 | 0.999 | 0.970 |
| Macro F1 (averaged across relation types, not per question) | 0.957 | 0.993 | 0.937 |
| Micro Precision | 0.840 | 0.967 | 0.870 |
| Micro Recall | 0.998 | 1.000 | 0.982 |
| Micro F1 (pooled) | 0.912 | 0.983 | 0.923 |

- Their Hit Rate (.999/.999/.970) is directly comparable to LatWeave any-hit (.9990/.9983/.9955), as stated in the paper.
- Their Macro F1 averages across **relation types**, and their Micro F1 **pools** entity predictions across questions; neither is **question-macro Set-F1**, and neither gives **Strict Set-EM**.
- Because they do not release per-question predicted answer sets, **official strict Set-EM and question-macro Set-F1 cannot be computed from their published artifacts**. Our Section 1 run is therefore explicitly a *same-model (Qwen3.7-Plus), our frozen 9-shot planner* chain+BFS baseline — not a re-simulation of their official GPT-5-mini prompts. (Their own Qwen3-30B planner arm illustrates planner sensitivity at depth: Hit Rate 0.962/0.988/0.495, micro-F1 0.894/0.981/0.604.)

---

## 3. Same-corpus subgraph-RAG baseline vs. LatWeave on identical dev questions (paired n = 1,000/hop)

This is the subgraph-RAG baseline behind paper §7.2's `0.364` 3-hop coverage row, scored here on **strict Set-EM and macro Set-F1 with the identical set scorer for both arms**, paired question by question.

**Context, reader and prompt specification (disclosed in full).** The RAG run was executed on a fixed sample of 1,000 dev questions per hop (seed 88; 3,000 questions total). Each question's context window is a seed-neighborhood window (breadth-first order from the seed entity, undirected triples) **capped at 60 triples**, serialized as `subject | relation | object` lines, with mean window size 51.05 / 32.47 / 59.85 triples at 1/2/3-hop. In the original run configuration, the window radius parameter was fixed to 2 for all three buckets (verified by exact per-item triple-count match on all 3,000 rows). Because the 60-triple budget saturates before third-hop edges are added on these hubs, expanding the BFS window radius to 3 at cap 60 yields byte-identical windows on all 1,000 3-hop questions (fair-window control below). The RAG reader (**Qwen3.7-Plus**, the same underlying model as the planner, temperature 0.0, seed 88) is instructed to answer in JSON `{"answers":[...]}` **using only entity names that actually appear in the given window triples**. LatWeave executes over its full KB lattice (all 134,741 triples mapped to lattice points, no per-question 60-triple window truncation) on the exact same 3,000 questions.

**Metric label clarification for §7.2:** in the original RAG evaluation script, the summary field named `hits@1` is computed per item as `any(pred_label in gold_labels)` — i.e., **any-hit** (`Â ∩ A* ≠ ∅`), not first-ranked-only hit rate. We verified this equals set-based any-hit on **3,000 / 3,000** cached items (0 mismatches). Therefore paper §7.2's comparison of LatWeave any-hit against RAG `0.364` is an apples-to-apples any-hit comparison, and both metrics are reported explicitly below.

### 3.1 Paired per-hop results (identical 1,000 questions per hop)

| Arm | Hop | n | any-hit | strict Set-EM | macro Set-F1 | mean window triples | any gold in window | complete gold set in window |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Subgraph-RAG | 1-hop | 1,000 | 0.965 | 0.883 | 0.9353 | 51.05 | 100.0% | 100.0% (1,000/1,000) |
| LatWeave | 1-hop | 1,000 | 0.997 | 0.949 | 0.9804 | — | — | — |
| Subgraph-RAG | 2-hop | 1,000 | 0.944 | 0.729 | 0.8691 | 32.47 | 97.1% | 84.5% (845/1,000) |
| LatWeave | 2-hop | 1,000 | 0.999 | 0.616 | 0.9423 | — | — | — |
| Subgraph-RAG | 3-hop | 1,000 | 0.364 | 0.057 | 0.1434 | 59.85 | 43.3% | 6.4% (64/1,000) |
| LatWeave | 3-hop | 1,000 | 0.996 | 0.550 | 0.9388 | — | — | — |
| Subgraph-RAG | All | 3,000 | 0.7577 | 0.5563 | 0.6493 | — | — | — |
| LatWeave | All | 3,000 | 0.9973 | 0.7050 | 0.9538 | — | — | — |

- **2-hop strict-EM inversion is real and reported openly:** on 2-hop, RAG strict Set-EM (0.729) is higher than LatWeave's (0.616) even though RAG's macro Set-F1 (0.8691) is below LatWeave's (0.9423) and its any-hit (0.944) far below 0.999. Cause: LatWeave enumerates complete value sets at lattice points (returning supersets on high-fan-out values: 2-hop micro R 0.9997 but micro P 0.9407, with mean 6.60 returned vs 6.21 gold labels), which breaks exact set equality without losing gold; single-pass RAG on 2-hop emits tighter sets (micro P 0.9510) but much lower recall on 3-hop (3-hop micro R 0.0332). On 3-hop both strict Set-EM and Set-F1 separate sharply in LatWeave's favor.

### 3.2 Decomposition by whether the complete gold set is inside RAG's window

Strict Set-EM of `Â = A*` cannot exceed the share of items where the full gold set is available under a grounded-entity constraint. The table below splits the same 1,000 questions per hop by `complete gold set in window` (`A* ⊆ window entities`) vs. incomplete:

| Hop | Window condition | n | mean \|A*\| | RAG strict Set-EM (count) | RAG Set-F1 | RAG mean \|Â\| | LW strict Set-EM (count) | LW Set-F1 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1-hop | complete gold in window | 1,000 | 1.84 | 0.8830 (883/1,000) | 0.9353 | 1.96 | 0.9490 (949/1,000) | 0.9804 |
| 2-hop | complete gold in window | 845 | 3.01 | 0.8627 (729/845) | 0.9524 | 3.06 | 0.6509 (550/845) | 0.9362 |
| **2-hop** | **incomplete gold in window** | **155** | 23.63 | 0.0000 (0/155) | 0.4149 | 7.81 | 0.4258 (66/155) | 0.9755 |
| 3-hop | complete gold in window | 64 | 1.03 | 0.8906 (57/64) | 0.9297 | 1.08 | 0.9219 (59/64) | 0.9714 |
| **3-hop** | **incomplete gold in window** | **936** | 13.34 | 0.0000 (0/936) | 0.0896 | 1.18 | 0.5246 (491/936) | 0.9365 |

Reading (causal mechanism, not reader bashing):
- **Complete-window coverage itself collapses multiplicatively with hop depth:** 100% → 84.5% → 6.4%. A 60-triple local window cannot hold the full answer sets of dense 3-hop fan-outs (those 64 items that do fit have mean gold size **1.03**, i.e., almost entirely singleton-gold questions — reported openly).
- **RAG's reader assembles complete sets well when evidence is present** (strict Set-EM 0.883 / 0.863 / 0.891 on the full-coverage subsets). Its 3-hop strict Set-EM of `.057` is therefore **not** weak multi-hop reasoning by the LLM reader.
- **When evidence is missing from its window, RAG's strict Set-EM is literally zero** (0/155 on 2-hop, 0/936 on 3-hop). Under the grounded-entity rule it cannot emit gold labels absent from the window; on 3-hop non-full items it returns on average just 1.18 entities against 13.34 gold labels (Set-F1 0.0896; 262/936 return empty sets). Its overall 3-hop strict Set-EM of 0.057 is composed entirely of the 57 correct items on that 64-item full-coverage slice.
- **LatWeave on those exact same evidence-deficient RAG items** (same questions, but reading its untruncated full-KB lattice rather than a 60-triple window) scores 0.4258 / 0.5246 strict Set-EM and 0.9755 / 0.9365 Set-F1. Conversely, on open text (MuSiQue/HotpotQA) where extraction coverage — not window cap — is the binding constraint, LatWeave's chain suffers its own coverage multiplicative compounding (X8 B.3–B.5; MuSiQue RAG's own gold-title retrieval coverage product 0.468 / 0.219 / 0.130 and joint 0.480 / 0.276 / 0.122 are quantified in X8 B.6). Both arms are governed by complete-evidence availability compounded across hops; single-string EM hides missing evidence via parametric bridging, while strict complete-set EM exposes it.

### 3.3 Fair-window controls on 3-hop (same 1,000 dev questions, same reader prompt and model)

To check whether the 0.364 any-hit / 0.057 strict Set-EM figures are merely an artifact of using a radius-2 neighborhood, we also ran wider local windows with radius 3 on the same 1,000 3-hop dev questions (per-question predictions included in `metrics/metaqa_subgraph_rag_dev_paired_perq.jsonl`):

| 3-hop RAG window | any-hit | strict Set-EM | macro Set-F1 | avg window triples | any gold in window | complete gold set in window |
|---|---:|---:|---:|---:|---:|---:|
| Main window (radius 2, cap 60) | 0.364 | 0.057 | 0.1434 | 59.85 | 43.3% | 6.4% (64/1,000) |
| Fair window (radius 3, cap 60) | 0.364 | 0.057 | 0.1434 | 59.85 | 43.3% | 6.4% (64/1,000) |
| Fair window (radius 3, cap 200) | 0.399 | 0.057 | 0.1483 | 197.58 | 43.5% | 6.4% (64/1,000) |

Strict Set-EM and macro Set-F1 above are recomputed directly from the per-question prediction lists in `metrics/metaqa_subgraph_rag_dev_paired_perq.jsonl`. Window sizes, any-gold and complete-gold window membership are recomputed by exact replay of the undirected neighborhood window builder and match the original run's per-item `n_triples` and `gold_in_window` fields on 1,000/1,000 rows for both controls. Radius-3 cap-60 windows are identical to the main radius-2 cap-60 windows on all 1,000 rows. Even at 3.3× context budget (radius-3 cap 200, mean 197.58 triples/question), complete gold coverage stays at **6.4%** and 3-hop strict Set-EM stays at **0.057**.

---

## 4. Files for independent verification

- `per_question_outputs/metaqa_llm_chain_bfs_perq.jsonl` — all 39,093 test rows: `hop`, `seed`, planned `chain`, `ref_chain`, `gold`, `bfs_no_fallback_pred`, `lw_with_fallback_pred` (recomputes Section 1 main and bucket tables).
- `metrics/metaqa_subgraph_rag_dev_paired_perq.jsonl` — all 3,000 paired dev rows: `hop`, `question`, `seed`, `chain`, `n_window_triples`, `any_gold_in_window`, `complete_gold_in_window`, `gold`, `rag_pred`, `lw_pred`, per-row `rag_strict_set_em`/`rag_set_f1` and `lw_strict_set_em`/`lw_set_f1`, plus `rag_fair1_*` / `rag_fair2_*` prediction lists and strict Set-EM flags on 3-hop rows (recomputes Sections 3.1–3.3).
- `metrics/metaqa_bfs_and_open_rag_summaries.json` — machine-readable aggregates for this file plus the MuSiQue gold-coverage product and E5 grayzone summaries (reported in `attachments/x8_baseline_score_decomposition.md` Part B.6, with their per-question JSONL files).
