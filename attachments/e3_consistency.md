# E3: Sampling-variance control experiment (2026-12-16)

> Addresses 81vi W2/Q3: "When the same question is run multiple times, does LatWeave
> always produce the same execution plan and final answer? How does this compare with RAG?"
> One-line design: **deliberately push planning to high temperature (temp 0.7, much harsher
> than production temp 0.0), re-plan each question 5 times independently, and measure how much
> variation the deterministic executor absorbs; on the same question set, sample the RAG arm 5
> times under the same protocol as a control.**

## 1. Design

- Sample: the stratified 300-question 2Wiki held-out sample (seed 88; per-question rows in `per_question_outputs/perq_2wiki_holdout_sample300.jsonl`; all 300 are answerable).
- LatWeave arm: production planner + chat model at temp 0.7 with caching disabled; each
  question is planned 5 times independently; after de-duplication, plans are executed by the
  deterministic meet executor on the same lattice loaded once (pure replay, zero LLM).
- RAG arm: Dense RAG (MiniLM top-5, no reranker) 5-sample runs at temperature 0.7, k=5 on the same 300 questions — the same standard top-5 reference arm reported in `e8_genside_multicandidate.md`.
- Metrics: plan all-identical rate; **answer all-identical rate**; executor absorption rate
  (plans differ but answers agree); number of EM flips; RAG answer all-identical rate as control.

## 2. Results (n=300)

| Metric | LatWeave (temp 0.7) | RAG (temp 0.7) |
|---|---|---|
| 5 plans/samples bit-identical | 284/300 = **94.7%** (Wilson 0.915–0.967) | — (not applicable) |
| **5 executed answers all identical** | **296/300 = 98.7%** (Wilson 0.966–0.995) | 262/300 = 87.3% (normalized-identical, Wilson 0.831–0.906; bit-identical 259/300 = 86.3%) |
| Plans differ but absorbed by executor | 12/16 questions | — |
| EM flips (correct/wrong changes within 5 runs) | 2 questions (one up, one down; see §3) | not applicable |
| Stable abstention/refusal | 25 questions empty in all 5 runs, 2 questions intermittent | 167 questions refuse in all 5 runs ("cannot determine"), 28 intermittent |
| Consistency on each arm's own non-all-abstain subset (different denominators: 275 LW / 133 RAG) | 271/275 = **98.5%** | 95/133 = 71.4% |
| Same common subset: RAG non-all-refuse (n=133) | **132/133 = 99.2%** | 95/133 = 71.4% |
| Same common subset: LW not stably empty in all 5 runs (n=275) | 271/275 = **98.5%** | 243/275 = 88.4% |
| Mean mode share | — | 0.965 |

### 2b. Paired tests and conditional decomposition (re-checked 2026-12-19)

- **Paired consistency (paper's normalized caliber)**: LatWeave-consistent/RAG-inconsistent 37
  questions, reverse 3, both consistent 259, both inconsistent 1; two-sided exact McNemar
  **p = 1.9×10⁻⁸ (paper writes 2×10⁻⁸)**. Under bit-identical string comparison (RAG
  259/300 = 86.3%), the split is 40 vs 3, p = 3.0×10⁻⁹.
- **Non-all-refuse subset (n=133)**: LatWeave consistent 132/133 (Wilson 0.959–0.999), RAG
  95/133 (Wilson 0.632–0.784); paired 37 vs 0, exact McNemar **p = 1.5×10⁻¹¹**.
- **Arithmetic behind 296 and 271/275**: 25 questions empty in all 5 runs (stable abstention)
  + 271 questions non-stably-abstaining with identical answers = 296; 275 questions are not
  stably abstaining, and 271/275 are consistent. The 4 inconsistent cases = 2 with unstable
  abstention (248eed6c, 83999612) + 2 with non-abstention answer changes (e6695706, f16f8558);
  EM flips total 2 questions (248eed6c and f16f8558, one up and one down, one in each group).
- **RAG's 87.3% needs a discount, and denominators must be paired**: of RAG's 262
  normalized-consistent questions, 167 refuse in all 5 runs ("cannot determine"). On the
  **same 133 questions where RAG is not all-refuse**, RAG is 95/133 = 71.4% consistent vs
  LatWeave **132/133 = 99.2%** (paired McNemar 37 vs 0, p = 1.5×10⁻¹¹). Symmetrically, on
  the **275 questions where LatWeave is not empty in all 5 runs**, LatWeave is 271/275 =
  98.5% vs RAG **243/275 = 88.4%** (RAG's 167 all-refuse questions mostly sit inside this
  275-question set, which is why RAG's 87.3% overall rate is higher here than its 71.4% on
  n=133). Never compare 95/133 (RAG on its subset) directly against 271/275 (LatWeave on a
  different subset) as a head-to-head rate. Much of RAG's overall consistency is stable
  refusal, not stable correctness.
- **Accuracy**: `Cached EM` below uses the cached run `em` field (mean 0.870 = 261/300 on
  sample300; paper Table 1 gold-in-set scorer `aset_em_paper` gives 0.873 = 262/300 on the
  same 300 rows and 0.866 on full held-out — see README Notes); RAG@1 EM 0.310. LatWeave
  committed single-answer protocol EM on this sample is 0.830 (249/300) and official EM 0.7567
  (227/300), also in `per_question_outputs/perq_2wiki_holdout_sample300.jsonl` (X1b/E8).
  All 300 2Wiki questions are answerable (not an unanswerable-distribution difference);
  RAG refuses 167/300 and LatWeave has 25/300 stable abstentions (26 empty predictions in
  the single production run). LatWeave's consistent subset EM is 0.878 (296 questions);
  its inconsistent subset EM is 0.25 (only 4 questions, Wilson 95% CI 0.05–0.70, descriptive
  only; these subset EMs use the cached run `em` field). RAG's bit-identical consistent/inconsistent
  subset EM is 0.293 / 0.415 (subsets n=259 and n=41; on normalized-identical subsets n=262/38
  it is 0.302 / 0.368; the consistent subset is dominated by refusals) —
  **consistency is not correctness**; we treat consistency only as evidence of execution stability.
- **Temperature vs repetition**: temp 0.1→0.0 full re-planning (n=1,258) is configuration
  sensitivity, not repeated sampling of one configuration: plan 1,238/1,258 = 98.4% (Wilson
  0.976–0.990), answers 1,251/1,258 = 99.4% (Wilson 0.989–0.997), ΔEM +0.16pp, 2 questions
  flip EM and both move up.
- **Cross-model** (separate 300-question dev sample, held-out excluded, temperature 0.1;
  Qwen3.7-Plus vs DeepSeek-V4.1-Flash, extraction frozen): plans
  token-identical 288/300 = 96.0% (Wilson 0.931–0.977), answers 300/300 = 100% (Wilson
  0.987–1.000), EM bit-identical (0.9033). Tests planner model swap only, not extraction
  robustness across models.
- **Boundary**: extraction is held frozen across all repeated runs (same lattice), so this
  experiment measures the propagation rate of "planning variation → answer" and RAG's
  answer-level variance; it does not generalize to "no uncertainty in extraction". Claim
  wording: upstream uncertainty not eliminated; bounded propagation.
- **Definitions and configuration**: bit-identical = final answer string exactly equal;
  normalized-identical = equal after lower-casing, punctuation removal and whitespace
  collapsing; abstention (empty string) is treated as an answer label in consistency counts,
  and abstention/refusal is always scored wrong in EM. Dense RAG (MiniLM top-5 retriever) uses
  the same gateway LLM (Qwen3.7-Plus) for its reader as LatWeave uses for its planner, at the
  same k=5 and T=0.7 sampling budget; retrieval and answering differ by design (MiniLM top-5
  passages + LLM reader for RAG vs lattice meet + zero-LLM executor for LatWeave). The
  cross-model probe replaces only the planner model with extraction frozen. This attachment
  is the E3 consistency supplement referenced in the responses (label E3 in README).
- **Unanswerable repeated-run stability (full IIRC dev, n=1,171: 312 unanswerable + 859
  answerable; k=5, T=0.7)**: standard RAG all-5-abstain 94.87%, decision all-identical 97.12%,
  any-run leak 5.13% (sample-level 3.14%), 9 questions flip; strict-abstain prompt
  all-5-abstain 98.40%, decision all-identical 99.04%, any-run leak 1.60% (sample-level 1.15%),
  3 questions flip. Single-run leak is 3.21%/0.96%; 5.13%/1.60% are k=5 any-run leak — different
  calibers. On the IIRC dev 312 unanswerable set, LatWeave leaks 5/312 = 1.6% (307/312 abstain;
  recorded in README): all 5 are retrieval-supported (4 predictions verbatim in context, 1
  paraphrase; see `pred_in_corpus_verbatim`/`leak_class` in
  `metrics/e4_iirc_latweave_perq.jsonl`), not "zero leak" or "structural leak"; this is a
  single-run result, with no batched LatWeave 5-run measurement (the 5-run T=0.7 IIRC stability
  run covers only the two prompted RAG arms), so the response says only `corpus-anchored /
  retrieval-supported; single run` (or `reader-invariant` for the reader-swap check), not
  "same 5 across 5 runs". Zero-variance decision stability refers only to the executor
  construction (same lattice + same plan/gate implies same answer/decision by construction). Note: the 35 unanswerable questions in
  the paper's IIRC evaluation subset are a different small set (LatWeave leak 1/35) and must not
  be conflated with the 312 in the full IIRC dev split. 2Wiki n=300 is fully answerable, so the
  unanswerable boundary is covered by IIRC dev (312).

Threefold evidence chain (this experiment + existing):
1. Production-caliber temp 0.1→0.0 full rerun: plan 98.4% bit-identical, ΔEM +0.16pp (planning-side temperature robustness attachment);
2. Cross-model probe: 288/300 (96%) plans agree across models, answers 300/300 identical (cross-model robustness attachment);
3. This experiment at temp 0.7 extreme perturbation: answers 98.7% unchanged.

## 3. Flip-case anatomy (honest disclosure)

| qid | Type | Production EM | Flip pattern |
|---|---|---|---|
| 248eed6c… | inference | 0 | Chain order swaps [spouse,sibling]↔[sibling,spouse]: one order gives an empty chain, the other answers correctly — **high temperature answers correctly** |
| f16f85580… | inference | 1 | Relation choice father/mother fluctuates: the mother path lands on the wrong entity — **high temperature answers wrongly** |

Both are near-synonym fluctuations in relation choice, one positive and one negative, with no
systematic bias.

## 4. Reading and honest boundaries

- **Conclusion**: LatWeave's reliability is not "the LLM never errs", nor "upstream uncertainty
  is eliminated"; it is that **variation is isolated in the planning layer and mostly absorbed
  by the deterministic executor** — even at planning temperature 0.7, 98.7% of questions end
  with the same answer (25 stable abstentions, 2 intermittent); under the same conditions RAG
  has only 87.3% of questions with normalized-identical answers across 5 runs, and 167 of those
  are all-5 refusals ("cannot determine"), leaving only 71.4% consistency after excluding
  all-refuse. Residual planning-layer variation (5.3% at plan level, 1.3% at answer level) is
  reported as-is.
- Boundary 1: executor consistency is a constructive guarantee (same plan + same lattice →
  same answer); this experiment measures the propagation rate "planning variation → answer";
  extraction is frozen across repeated runs (same lattice), and repeated extraction is not tested.
- Boundary 2: n=300 sample; the RAG control is the Dense (MiniLM top-5) arm (same gateway LLM
  as LatWeave's planner for its reader, same temperature T=0.7, same k=5; retrieval and
  execution mechanism differ by design).
- Boundary 3: same plan with different answers does not occur (determinism); every case of
  "answer_all5_same < 100%" comes from plan variants.
- Boundary 4: RAG's "consistency" includes stable refusals; its consistent-subset EM (0.293) is
  lower than its inconsistent-subset EM (0.415), so consistency is evidence of execution
  stability only, not of correctness.

## 5. Verifiable artifacts

- Summary statistics: all rates, CIs, McNemar counts, plan/answer splits, abstention
  decompositions, temperature-sweep and cross-model statistics are reported inline in §2
  above (raw 5-run plan tuples and local diagnostic caches are not separately shipped).
- Shipped per-question rows in this repository:
  `per_question_outputs/perq_2wiki_holdout_sample300.jsonl` (the 300-question sample with
  `aset_em_paper`, `protocol_em`, `official_em`, cached `em`, committed `pred` and `plan`)
  and `metrics/e4_iirc_latweave_perq.jsonl` (LatWeave per-question rows for the IIRC
  dev comparison, leak classes and `pred_in_corpus_verbatim`).

## 6. Ready-to-cite English paragraph

> We do not claim to eliminate upstream uncertainty: the executor is deterministic conditional on the plan and the lattice, and what we measure is how much planning variation reaches the final answer. On the same stratified 300-question held-out subset, we re-planned every question 5 times independently at temperature 0.7 (production is temperature 0.0, seed 88): 284/300 (94.7%, Wilson 0.915–0.967) yield bit-identical plans across all 5 runs, and after deterministic execution the final answer (including abstention) is identical on 296/300 (98.7%, Wilson 0.966–0.995). These decompose as 25 stable abstentions plus 271/275 consistent answers among the remaining questions; the 4 inconsistent cases are 2 abstention-unstable plus 2 non-abstention changes, with 2 EM flips overall (one in each group). Under the same k=5, T=0.7 sampling budget (MiniLM top-5 retrieval, Qwen3.7-Plus reader), Dense RAG produces normalized-identical answers on 262/300 (87.3%, Wilson 0.831–0.906); 167 of those are five-time refusals ("cannot determine"). On the same 133 non-all-refuse questions, consistency is 95/133 (71.4%, Wilson 0.632–0.784) for RAG vs 132/133 (99.2%) for LatWeave (on LatWeave's 275 non-all-abstain questions: 271/275 = 98.5% vs RAG 243/275 = 88.4%). McNemar on 300 paired normalized-identical final answers incl. abstention: LatWeave-consistent/RAG-inconsistent 37 vs. reverse 3, p=1.9×10⁻⁸ (printed as 2×10⁻⁸); on the 133 non-all-refuse questions: 37 vs. 0, p=1.5×10⁻¹¹. Consistency is not correctness: all 300 questions are answerable; RAG refuses 167/300 and LatWeave has 25/300 stable abstentions; cached run EM over the 300 answerable questions (`em` field, refusals counted wrong) is LatWeave 0.870 (26 empty predictions in the production run; 25 stable all-5 abstentions) vs. Dense RAG 0.310 (167 refusals), with paper Table 1 gold-in-set caliber `aset_em_paper` 0.873 on the same sample; LatWeave's consistent/inconsistent EM is 0.878/0.25 (n=4, Wilson 0.05–0.70, descriptive only). Separately, temperature sensitivity (n=1,258, not a k-run repeat): T 0.1→0.0 gives 98.4% plan-identical and 99.4% answer-identical, ΔEM +0.16pp; and the cross-model planner-swap probe (separate dev sample n=300, held-out excluded, T=0.1, extraction frozen) gives 96.0% plan-identical and 300/300 identical final answers—tests planner model swap only, not extraction robustness. Extraction is held fixed across these runs; the claim is bounded propagation, not zero upstream variance. On unanswerable IIRC items (n=312, k=5, T=0.7; 5-run RAG stability run): standard RAG all-5 abstain 94.87%, leak 5.13%; strict-abstain prompt all-5 abstain 98.40%, leak 1.60%; LatWeave's gate is deterministic by construction (same lattice + same plan), and in a single run its 5/312 leaks are corpus-anchored value-match false positives, not parametric fabrications. Definitions and Wilson CIs are given in §2 of this E3 supplement.
