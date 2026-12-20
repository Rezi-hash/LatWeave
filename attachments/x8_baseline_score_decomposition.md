# X8: Where the Published RAG Reference Scores Come From (2Wiki) + Open-Domain Diagnosis (gSL5 W1; kjhW W3/Q3, W2/Q2; 81vi W3/Q4, open-domain tables)

Two halves. **Part A** decomposes the published reference-row scores our paper Table 1 cites,
factor by factor, with every number verified against the original papers. **Part B**
reports our own open-domain measurements (HotpotQA / MuSiQue) under one identical
scorer for both arms, and the multiplicative-chain analysis of LatWeave's open-domain
scores. Nothing here is caliber-mismatch criticism alone: both parts are designed so that
each published score is accounted for by named, quantified factors that are not
retrieval- or reasoning-structure gains.

---

## Part A — Decomposition of published 2Wiki scores

### A.1 Corpus construction (gold paragraphs in the pool by design)

| System (source) | Retrieval corpus for 2Wiki | Corpus size |
|---|---|---|
| IRCoT (Trivedi et al., 2023, arXiv:2212.10509) | "combining all supporting and non-supporting paragraphs for all its questions in the train, development, and test sets" (their App. A) — every gold paragraph is in the corpus by construction | 430,225 paragraphs |
| HopRAG (ACL 2025 Findings) | 1,000 questions × 10 paragraphs each, including all 2,388 supporting facts (their Table 7) | 10,000 passages |
| HippoRAG 2 (arXiv:2502.14802) | restricted 2Wiki subset | 6,119 passages; full-pipeline passage recall@5 = 90.4 (their Table 4) |

A retriever over such a corpus is answering "find the needle in a haystack that is
guaranteed to contain the needle", not open-domain retrieval. Do not confuse three pool
sizes cited in our materials: (i) 6,119 passages above = HippoRAG 2's own paper subset
(their Table 4 recall@5 measurement pool); (ii) 7,628 passages = our official HR2
reproduction pool on our 1,258 held-out questions (question-conditioned, gold-guaranteed;
paper Table 1, HR2 protocol EM 0.844); (iii) 54,957 unique documents (= 125,760 passage
instances before first-wins deduplication) = our shared question-blind full corpus used
for the symmetric controlled rerun (paper Table 1 cites 125,760 passage instances).

### A.2 Reader-LLM contribution (same reader, retrieval ablated — HippoRAG 2 Table 8, 2Wiki EM/F1, reader = Llama-3.3-70B-Instruct)

| Retrieval arm | EM | F1 |
|---|---|---|
| No retrieval (parametric knowledge only) | 36.5 | 42.8 |
| LightRAG | 9.4 | 11.6 |
| GraphRAG | 51.4 | 58.6 |
| NV-Embed-v2 (7B) — flat dense retriever, **no structure** | 57.5 | 61.5 |
| HippoRAG 2 | 65.0 | 71.0 |

Reading: over half of the published score is the 70B reader's parametric knowledge
plus single-step composition over a gold-guaranteed 6,119-passage pool (36.5 → 57.5
with a *flat* retriever). The entire structure layer on top of the best flat retriever
is **+7.5 pp EM** on 2Wiki. Reader swaps move scores 2.3× with no structural change:
GraphRAG scores 22.5/27.5 in the HopRAG paper (GPT-4o reader, their Table 2) vs
51.4/58.6 in HippoRAG 2's reproduction (70B reader).

Independent confirmation from HopRAG's own traversal ablation (their Table 5, QA
inference fixed at GPT-3.5-turbo, top-20): removing the LLM that reasons during
graph traversal drops 2Wiki EM 61.6 → 42.2 (−19.4 pp); a 1.5B LLM already recovers
58.4. The LLM in the loop — not the graph index — carries the score. Across these systems the prompt reader composes hops in one step over
top-10~20 passages, so generation does not expose explicit per-hop execution states.
Evidence-chain retrieval, however, still compounds across hops (Section B.6): on
MuSiQue the joint share of questions with all gold passage titles in top-10 falls
0.480 → 0.276 → 0.122 for 2/3/4-hop. RAG masks that multiplicative evidence loss
on single-string EM through parametric completion and abstention, whereas
LatWeave's zero-LLM chain exposes it directly as chain survival.

### A.3 LLM-call budget behind the published scores

| System | LLM usage per question |
|---|---|
| IRCoT | GPT-3 code-davinci-002 (175B) as retriever-interleaved CoT reasoner, up to 8 retrieve↔reason steps; BM25 retrieval; 500 sampled dev questions |
| HopRAG | measured "LLM cost" = 19.9–40.1 calls/question depending on nhop 1–4 (their Table 4, GPT-3.5-turbo), on top of GPT-4o query decomposition |
| HippoRAG 2 | 70B LLM for extraction, triple filtering, and QA reading at query time |

### A.4 Published values vs. our Table 1 citation (discrepancy note)

- **IRCoT**: the submitted paper Table 1 cited 0.53/0.65. The original paper's Table 1
  reports **57.7 EM / 68.0 F1** for IRCoT-QA (GPT-3) on 2WikiMQA; the corpus/reader
  decomposition above uses the accurate published value. Table 1 is corrected to
  0.577/0.680 in the revision. Relative gain of 0.866 answer-set EM over IRCoT is computed
  as 0.866/0.53 − 1 = +63.4% (→ +63%) with the submitted 0.53 and 0.866/0.577 − 1 = +50.1%
  (→ +50%) with the corrected 0.577, so any relative-gain statement added in the revision (+50%) is arithmetically exact (the submitted PDF Table 1 prints 0.53/0.65 and contains no +63% headline figure).
- Iter-RetGen (arXiv:2305.15294, **reference evidence, not in our Table 1**): genuine
  open-domain setup — full Wikipedia dump, trained Contriever-MSMARCO retriever,
  2Wiki EM = 0.349 (T=2). Caveat we carry openly: its reader is text-davinci-003,
  weaker than GPT-4-class readers, so 0.349 is a floor under real open-domain
  retrieval conditions rather than a like-for-like upper bound.

**Part A bottom line.** The published reference-row EM scores in our Table 1 (0.514–0.650 range) decompose into:
(i) corpora that contain the gold paragraphs by construction; (ii) a 70B–175B
parametric reader that alone reaches 36.5 EM with no retrieval and 57.5 EM behind a
*flat* retriever on the gold-guaranteed pool; (iii) 8 interleaved 175B steps or
20–40 LLM calls per question. None of the three is a retrieval-structure or
reasoning-structure gain over our system.

---

## Part B — Open-domain measurements, one scorer for both arms

Scoring: both arms scored by the identical metric (normalized exact match
+ token F1); EM recomputed offline from cached per-question outputs reproduces the
paper Table 8 and related open-domain results exactly (HotpotQA RAG 0.4683 / LatWeave
0.1687; MuSiQue RAG 0.1364 / LatWeave 0.0248 = 6/242 ≈ 0.025). No caliber argument is being made.

**Pool and reader specification for the two in-house RAG rows (so they are not
confused with Part A's published reference rows):**
- **HotpotQA naive RAG = 0.4683** (n=741): TF-IDF lexical top-5 over the question-blind
  paragraph pool including distractors, concise RAG reader over top-5 snippets, same EM
  scorer. LatWeave's 0.1687 is lattice-direct query over extracted lattice instances; its
  Tier-3 fallback evidence also comes from lattice instances only (gold-bearing evidence
  in 16.3% of the 466 lattice-unresolved items), not from the full raw paragraph pool.
- **MuSiQue naive RAG = 0.1364** (33/242, F1 0.1983): TF-IDF top-10 over the question-blind
  union of the 242 held-out questions' own source passages, concise RAG reader, same EM
  scorer. Per-hop RAG EM is 0.144 / 0.1316 (≈0.132) / 0.122 on 2/3/4-hop (18/125, 10/76, 5/41).
  LatWeave's frozen sublattice (3,996 instances, filtered to the same 242 questions' source
  documents) therefore has matching source-document scope at the document level, while
  executing over extracted lattice values rather than raw passages.
- **Not the pool of these in-house rows:** "gold-pooled corpora + 70B readers" describes
  the **published reference rows of Part A** (and HR2's native 7,628-passage gold-guaranteed
  pool, protocol EM 0.844), NOT the in-house 0.4683 / 0.1364 runs above.
- **Sublattice-size control (paper §5):** re-executing the same frozen plans on the full
  **40,566-instance** MuSiQue lattice (no question-aware subsetting) instead of the
  **3,996-instance** held-out sublattice yields **identical EM 6/242 = 0.0248** (the same
  six 2-hop questions; 41 item predictions change but **0** flip EM; F1 +0.0037). This rules
  out sublattice pruning as a cause of the low MuSiQue score. The printed paper figure
  remains the frozen sublattice 0.0248, and this full-lattice control is not used to make a
  cross-pool ranking claim against RAG 0.1364.

### B.1 Gold-paragraph containment in the retrieved pool

| | HotpotQA (n=741) | MuSiQue (n=242) |
|---|---|---|
| All gold paragraphs in top-k | 49.7% | 35.5% |
| Any gold paragraph in top-k | 94.5% | 93.4% |

### B.2 Failure-mode split

| | HotpotQA | MuSiQue |
|---|---|---|
| RAG arm EM when all gold retrieved | 0.717 | 0.279 |
| RAG arm EM when a gold paragraph is missing | 0.223 | 0.058 |
| RAG abstention rate ("cannot determine", scored 0) | 35.6% | 66.1% |
| Share of RAG's correct answers that had all gold retrieved | 76.1% | 72.7% |

RAG's open-domain EM depends on whether gold passages enter top-k and on parametric
completion from memory (B.4–B.5): when a gold paragraph is outside top-k the arm drops
to 0.223 (HotpotQA) / 0.058 (MuSiQue) EM, and over a third (HotpotQA, 35.6%) to two-thirds
(MuSiQue, 66.1%) of questions return "cannot determine", scored as 0.

### B.3 LatWeave's multiplicative chain — chain survival is NOT EM

On MuSiQue held-out (n=242 = 2/3/4-hop **125 / 76 / 41** questions; hop counts in paper
Table 8), a chain survives a hop iff the intermediate/final node set is non-empty. Chain
survival rates and answerable EM are **different metrics** and must not be compared as
if they were the same column:

| MuSiQue slice | n | conditional hop-survival factors | **chain survival rate** (survivors/n) | **answerable EM** (correct/n) |
|---|---|---|---|---|
| 2-hop | 125 | 63/125 = 0.504, then 23/63 = 0.365 | **23/125 = 0.184** (0.504×0.365 ≈ 0.184) | **6/125 = 0.048** |
| 3-hop | 76 | 39/76 = 0.513, then 13/39 = 0.333, then 1/13 = 0.077 | **1/76 = 0.013** (product ≈ 0.0132) | **0/76 = 0.000** |
| 4-hop | 41 | first hop 23/41 = 0.561 (inferred: 125 total non-hop-1-break survivors − 63 − 39 = 23), last hop survival 0 | **0/41 = 0.000** | **0/41 = 0.000** |
| all 242 (or hop-1 break row) | 242 | 48.3% (117/242) break at hop 1 (paper Table 11) | total chain survivors **24/242 = 9.9%** (23+1+0) | overall EM **6/242 = 0.0248 ≈ 0.025** |

Arithmetic cross-check with paper Table 11: total chain survivors `23 + 1 + 0 = 24` =
Table 11's `Chain survives (6 correct / 18 wrong): 24/242 (9.9%)`. The 24 chain survivors
comprise 6 correct final answers and 18 wrong final answers (all 6 correct answers are
2-hop; the 17 surviving 2-hop misses plus 1 surviving 3-hop miss landed on a wrong value
despite an intact chain — Table 11's note that chain-surviving misses are final-value
errors rather than broken hops). Hop-1 breaks `62 + 37 + 18 = 117` across 2/3/4-hop give
`117/242 = 48.3%`.

LatWeave executes hop by hop and **multiplies** per-hop coverage: chain survival is a
product, not a sum, so conditional hop survivals around 0.50 and 0.37 compound to 0.184
chain survival on 2-hop and to 0 on 4-hop. Each individual hop is far from random; the
amplification comes from compounding, and compounding comes from the deterministic chain
having no parametric fallback: when the required entity/relation is absent from the
lattice or the final value fails to map to a clean lattice point (upstream extraction
coverage and value-mapping/landing properties, §4 and §8 of the paper), the meet
has nothing to operate on, and the no-fallback chain multiplies those upstream
deficits across hops. Upstream coverage/value-mapping gaps are the cause; multiplicative
compounding is the amplifier. A parametric reader can fill evidence gaps from memory
(36.5 EM with no retrieval at all, Part A.2), but its own evidence-chain coverage also
compounds (Section B.6).

### B.4 HotpotQA loss decomposition, landing precision and repair probes

On HotpotQA held-out (n=741), LatWeave lattice-direct EM is 0.1687 (= 125/741); the
executor resolves 275/741 = 37.1% of items with resolved-EM **0.4545 (125/275)**. Two
cautions on that 0.4545: it is measured on a self-selected resolved subset, so it is not
a full-pool win over RAG 0.4683; and it sits below RAG's 0.717 EM on the subset where
all gold passages are retrieved. Paper Table 11 and §7.1–7.3 decompose why the end-to-end
gap arises and why naive repair saturates:

1. **Missing lattice edges dominate chain breaks, not planner choice:** on the dev-side
   probe of residual broken chains (n=736), **667/736 (90.6%)** lack a required lattice
   edge (hop-1 missing 527 + hop-2 missing 81 + seed no-out-edge 59 = 667), while the
   query-layer planner accounts for **69/736 (9.4%)**.
2. **Landing-point precision is an independent second bottleneck:** **77%** of
   resolved-but-wrong HotpotQA items have the gold answer outside the returned set
   (paper §7.1). Even when the chain reaches lattice values, the final value selected
   is often wrong.
3. **Same-mechanism extraction repair saturates:** re-extracting 1,509 formerly
   hop-1-broken questions with the same extractor lifts first-hop connectivity to
   **78.9%**, but only **21.9%** of connected questions end up correct (bucket EM
   0 → 17.3%; **≈ +0.6pp** full-pool gain). Hop-2 **oracle injection** (placing the gold
   directly into the correct hop-2 dimension) still fails to converge on **11 of 13**
   questions. Adding more of the same extraction alone does not close the gap.
4. **What a generative reader adds — robustness and provenance cost together:** a
   deployment Tier-3 reader answering from lattice-retrieved evidence (generative,
   marked probable, not zero-LLM) lifts HotpotQA 0.1687 → 0.3023 and MuSiQue
   0.0248 → 0.0537 (paper §7 / Table 9), still below naive full-pool RAG; on the 466
   unresolved HotpotQA questions, **52 of its 99 correct answers have no exact gold in
   evidence**. The same parametric prior that lets RAG bridge missing passages (flat
   MuSiQue per-hop EM 0.144 / 0.132 / 0.122 vs LatWeave 0.048 / 0 / 0) also produces
   correct-looking answers without evidence support.

### B.5 What closes the open-domain gap

Sections B.3–B.4 show both arms are bounded by evidence availability, but they convert
that boundary into different failure surfaces: prompted RAG reads raw text and fills
gaps from parametric memory (guessing when unanchored, abstaining 35.6%/66.1% otherwise);
LatWeave's zero-LLM answer path abstains structurally when a hop misses or a gate
declines, and compounds missing-edge losses multiplicatively across hops. Per-hop
compounding coverage is the primary chain driver, with final-value landing precision
as a second bottleneck (18/24 chain survivors wrong on MuSiQue; 77% resolved-but-wrong
gold outside returned set on HotpotQA).

Crucially, the meet algebra itself is **not** what decays on multi-hop reasoning:
- On **complete-KB MetaQA** (no open-text extraction loss; paper §7.2 and Table 2),
  LatWeave's 3-hop any-hit is **0.9955** (complete recall 0.9954) versus **same-corpus
  RAG 0.364** at 3-hop (labeled `hits@1` in §7.2 and in the RAG run summary; in that run
  `hits@1` is computed per item as `any(pred in gold)`, i.e. **any-hit**, verified equal
  to set-based any-hit on 3,000/3,000 cached rows — both numbers are coverage metrics).
  In strict complete-set terms on the paired same-question dev sample behind that RAG
  row (n=1,000/hop, same set scorer for both arms), 3-hop strict Set-EM is **0.550** for
  LatWeave vs **0.057** for subgraph-RAG and macro Set-F1 **0.9388 vs 0.1434** (2-hop
  RAG strict Set-EM 0.729 vs LW 0.616 is higher due to LW's superset returns; full tables
  in `metrics/metaqa_bfs_and_rag_baselines.md` §3). On all 39,093 test questions with the
  same frozen Qwen3.7-Plus planned chains, plain KG BFS without fallback also drops to
  strict Set-EM 0.9443/0.6239/0.5199 (`metrics/metaqa_bfs_and_rag_baselines.md` §1).
- On **symmetric full-corpus 2Wiki** (shared question-blind index over the same 54,957
  unique documents, same protocol scorer), LatWeave protocol EM **0.827** exceeds
  HippoRAG 2's symmetric rerun **0.797** (p=0.023), whereas HR2's question-conditioned
  gold-guaranteed 7,628 pool (0.844) is uncontrolled (distinct from Part B's in-house
  HotpotQA/MuSiQue pools). Once facts are inside the lattice in clean form, multi-hop
  meet execution preserves answers and leads same-access graph RAG.
---

### B.6 Evidence-chain coverage compounding on the RAG side and evidence-removal stress (E5)

Section B.3 showed LatWeave's chain survival compounding multiplicatively. Here we
measure the corresponding evidence-chain coverage on RAG's side (MuSiQue retrieval
coverage and MetaQA window completeness) and an adversarial retrieval-pool stress
test (E5) showing how RAG scores and abstention respond when evidence is removed.

#### B.6.1 MuSiQue: RAG's own gold-passage coverage compounds across hops

Window: in-house MuSiQue TF-IDF top-10 retrieval on the question-blind source-passage
pool (same run as Part B, n=242 held-out questions). A hop's gold title is the title of
the paragraph at that decomposition step's gold supporting index; it counts as
retrieved if that **title** appears among the top-10 retrieved titles. This title-set
caliber matches Section B.1's overall `35.5%` (`86/242 = 35.54%`); matching exact
paragraph indices instead gives `71/242 = 29.34%` because MuSiQue contains duplicate
passage titles. Per-question flags are in `metrics/musique_rag_gold_coverage_perq.jsonl`
and aggregates in `metrics/metaqa_bfs_and_open_rag_summaries.json`.

| MuSiQue slice | n | per-hop gold-title-in-top-10 rates | product of per-hop marginal rates | joint: all gold titles in top-10 | RAG single-string EM |
|---|---:|---|---:|---:|---:|
| 2-hop | 125 | 0.848, 0.552 | 0.4681 | 0.480 (60/125) | 0.144 (18/125) |
| 3-hop | 76 | 0.645, 0.487, 0.697 | 0.2189 | 0.276 (21/76) | 0.132 (10/76) |
| 4-hop | 41 | 0.732, 0.463, 0.683, 0.561 | 0.1299 | 0.122 (5/41) | 0.122 (5/41) |
| All | 242 | — | — | 0.355 (86/242) | 0.136 (33/242) |

Joint complete-evidence coverage falls **48.0% → 27.6% → 12.2%** from 2-hop to 4-hop.
RAG's per-hop single-string EM stays nearly flat (`0.144 / 0.132 / 0.122`) only because
the reader bridges missing evidence from parametric memory when it chooses to answer
and otherwise abstains (66.1% abstention overall, Table B.2; when all gold passages
are missing from top-10 it still scores EM 0.058 by memory/bridging, B.2). LatWeave's
zero-LLM chain has no such bridge, so the same coverage bottleneck surfaces as chain
survival `0.184 / 0.013 / 0.000` and answerable EM `0.048 / 0 / 0` (B.3). Note also that
offline gating of the cached single-pass RAG output by "all gold passage indices in
top-k" (exact index caliber, non-compensated) would score `24/242 = 0.0992` overall
(4-hop `2/41 = 0.0488`) rather than literal zero, because RAG answers part of the
fully-retrieved subset correctly; the multiplicative chain is a causal model of
evidence availability, not a claim that a post-hoc filter zeroes every RAG output.

#### B.6.2 MetaQA subgraph-RAG: literal zero strict Set-EM when the window lacks gold

On the paired dev sample behind §7.2's RAG row (n=1,000/hop, reader restricted to
entity names present in its ≤60-triple window):
- Complete gold-set presence in the window collapses **100.0% (1,000/1,000) → 84.5%
  (845/1,000) → 6.4% (64/1,000)** at 1/2/3-hop.
- On items where the complete gold set **is** inside the window, RAG strict Set-EM is
  **0.883 / 0.8627 / 0.8906** — the reader assembles complete sets accurately when
  evidence is present.
- On items where the complete gold set is **missing** from the window, RAG strict Set-EM
  is **literally 0/155 = 0.0000** at 2-hop and **0/936 = 0.0000** at 3-hop (mean returned
  size 1.18 vs 13.34 gold labels on the 3-hop slice), while LatWeave reading its
  untruncated full-KB lattice scores 0.4258 / 0.5246 on those exact same items.
- Full evidence-chain tables and per-question predictions:
  `metrics/metaqa_bfs_and_rag_baselines.md` §3 and
  `metrics/metaqa_subgraph_rag_dev_paired_perq.jsonl`.

#### B.6.3 E5 grayzone retrieval-pool stress test (2Wiki stratified 300 questions)

Adversarial query-time interventions on the retrieval pool given to two prompted RAG
configurations (standard RAG-A and strict-prompted RAG-B; both share the same reader
model and temperature 0.0). Per-question rows: `metrics/e5_grayzone_perq.jsonl`.

| Retrieval pool condition | RAG-A EM | RAG-A abstain rate | RAG-B EM | RAG-B abstain rate | LatWeave EM |
|---|---:|---:|---:|---:|---:|
| Full evidence pool (reference from prior E2 run) | 0.310 (prior E2 run) | not recorded in E5 file | not run in E5 | not run in E5 | 0.870 (261/300) |
| D1: all supporting paragraphs removed (distractors only) | **0.0033 (1/300)** | 99.00% (297/300) | **0.0033 (1/300)** | 99.33% (298/300) | 0.870 (261/300) |
| D2: only first supporting paragraph kept (later hops missing) | **0.0233 (7/300)** | 94.67% (284/300) | **0.0133 (4/300)** | 97.33% (292/300) | 0.870 (261/300) |

The full-pool 0.310 is the prior E2 full-pool observation (only D1 and D2 were
re-run in E5 for RAG); all D1/D2 cells and abstention rates above are exact counts
recomputed from the 300 E5 rows. LatWeave resolves 274/300 (91.3%) and scores
261/300 (0.870) under all three conditions.

**Scope caveat (important):** D1/D2 perturb the **query-time retrieval pool** fed to
prompted RAG. LatWeave queries its **build-time lattice** compiled from the full corpus
(including supporting facts) and never reads the query-time retrieval pool, so
LatWeave's unchanged 0.870 is by construction — E5 is **not** an equal-fact-removal
ablation of the lattice. What E5 isolates is RAG's sensitivity to query-time evidence
supply: removing or truncating evidence chains collapses RAG EM from 0.310 to
0.003–0.023 and pushes abstention above 94.7% (distractor-only pools induce 99%+
abstention rather than confident parametric guessing).

#### B.6.4 Unified causal picture

Upstream **evidence coverage** and **value mapping / landing precision** are the root
causes of hop decay; **multiplicative compounding** along a chain without parametric
fallback is the amplifier that turns per-hop coverage factors into a small chain
survival product (MuSiQue 0.184/0.013/0.000). RAG's single-string EM looks less hop-sensitive
partly because parametric bridging supplies answers when evidence is missing and partly
because 66.1% abstention removes many hard items from its answered set. Under strict
complete-set equality on grounded entity outputs, RAG's score also collapses to
**literal zero** whenever the evidence chain lacks gold (0/155 and 0/936 in B.6.2).

---

## Caveats carried

- Published rows are reference calibers (marked †/‡ in the paper); corpus, reader,
  and call budgets differ across them. This attachment quantifies those differences
  rather than claiming head-to-head equivalence.
- Iter-RetGen's reader (text-davinci-003) predates GPT-4-class readers; its 0.349 is
  quoted as open-domain-conditions evidence with that caveat, not as a controlled
  comparison.
- IRCoT citation discrepancy (0.53/0.65 cited vs 57.7/68.0 published) is corrected
  in revised Table 1 (to 0.577/0.680); the decomposition is unaffected.

## Reproduction

- Part A: values transcribed from the cited papers' tables (IRCoT Table 1 + App. A;
  HopRAG Tables 1/2/4/7; HippoRAG 2 Tables 4/8/10; Iter-RetGen Table).
- Part B: offline recomputation from cached per-question outputs with
  the shared evaluation metric; per-question containment and chain-break
  breakdowns were recomputed from the same caches. Both recomputations reproduce the
  paper's table values exactly.
