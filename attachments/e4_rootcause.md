# E4 Root-Cause Decomposition: Same-Budget Abstention Comparison on IIRC (kjhW W3/Q3)

This attachment dissects the three-arm same-budget comparison reported in the response
(IIRC dev_tune: 312 unanswerable + 859 answerable). Question answered: the strict
prompted-abstention arm reports a *tighter* leak budget (0.010 vs our 0.016) **and** a
higher answerable-axis score (EM 0.016 vs our 0.0070) — is that a decision-quality
advantage? Decomposition: it is attempt volume plus reader-specific luck plus
unverifiable self-certification, and it does not survive a reader swap.

## Protocol (identical across arms and readers)

- Retrieval: MiniLM cosine top-5 over all IIRC dev paragraph sentences (question-blind
  pool, 3,726 sentences), same encoder and pool everywhere.
- Arm A: standard RAG prompt (its own "cannot determine" clause).
- Arm B: Arm A plus one strict sentence — answer only if the context *explicitly*
  contains the answer; anything requiring inference must abstain.
- Readers: qwen-default (reader 1) and qwen-long (reader 2), temperature 0.0, seed 88;
  same exact-match scorer for all arms.
- LatWeave: production replay (same harness as paper Table 7; the sentinel string
  "no information" counts as abstention in this audit, so `coverage` = non-sentinel
  committed-answer rate). On dev_tune the 859 answerable items decompose as 632
  `no_hit` + 205 sentinel (`"no information"`) non-answers + **22 non-sentinel answers
  (6 correct)**: non-sentinel coverage 22/859 = 0.0256, answerable EM 6/859 = 0.0070,
  per-attempt EM 6/22 = 0.273; leaks 5/312 = 0.016 on unanswerable items. These match
  paper Table 7's `Recall measure (answerable EM)` 0.0070 and `Leak rate` 0.016 (5/312).
  Note Table 7's `Resolved` (26.4% dev_tune = 227/859; 25.3% held-out = 24/95) counts all
  lattice-direct hits *including* sentinels (205 sentinels + 22 non-sentinel on dev_tune;
  22 sentinels + 2 non-sentinel on held-out), and `Resolved-EM` is 6/227 = 0.0264 and
  1/24 = 0.0417. Held-out answerable EM is 1/95 and leak 1/35 (`e4d_heldout_samebudget.md`).

## Rulers

- **Answered / coverage**: fraction of answerable questions the arm commits an answer to.
- **Anchored (prompted arms)**: the gold string occurs, after normalization, inside that
  same arm's own top-5 retrieved context. Normalization (strict): lowercase, map every
  non-word character to a space, collapse whitespace; lenient variant additionally
  strips a trailing "s" on tokens. "Absent" means absent under both variants.
- **Anchored (LatWeave, lattice/corpus-span ruler)**: LatWeave's executor queries lattice
  nodes and does *not* read the MiniLM top-5. Its anchor is the corpus/lattice source
  span: the answer string occurs in the 3,726-sentence IIRC dev corpus the lattice was
  built from (`pred_in_corpus_verbatim` in `metrics/e4_iirc_latweave_perq.jsonl`).
  16/22 non-sentinel answers are verbatim in corpus; the 6 non-verbatim ones are all
  incorrect sentence-form outputs (see Reproduction). **All 6 correct answers are
  verbatim in corpus (6/6)** (support class details: X2 audit, 95.9% supported (T1–T3)
  over 1.15M conclusion values / 1.2M instances, residue flagged at build, gated at query).
  For transparency, if LatWeave is instead measured on the *RAG* ruler — gold present in
  the shared MiniLM top-5 (`gold_in_top5` in `metrics/e4_iirc_rootcause_perq.jsonl`, same
  retrieval for every arm) — only **1/6** of LatWeave's correct questions have gold in
  MiniLM top-5 (the 5 others are `'no'`, `'Nevada'`, `'England'`, `'Indiana'`, `'yes'`),
  because LatWeave answers from lattice chains over extracted facts rather than from
  the MiniLM top-5. Both rulers are reported side by side below.
- **Leak types**: *distractor* = the arm's answer string is present in its own retrieved
  context but the question is unanswerable; *absent* = the arm answers with a string
  that does not appear in its own retrieved context at all.

## 1. Reader 1 (qwen-default): volume vs quality

| Arm | Answered | Correct | Per-attempt EM | Anchored-correct per answer (own-evidence ruler*) | Leak (n=312) |
|---|---:|---:|---:|---:|---|
| LatWeave | 22 | 6 | 0.273 | **6/22 = 0.273** | **5 (0.016, in budget)** |
| A: standard | 74 | 36 | 0.486 | 18/74 = 0.243 | 10 (0.032, 2× budget) |
| B: strict | 35 | 14 | 0.400 | 8/35 = 0.229 | 3 (0.010, in budget) |

\* Rulers differ by execution path (stated explicitly): for A/B the numerator counts
correct answers with gold in their own MiniLM top-5 (A: 18 correct-and-in-top-5 out of
36 correct and 74 answered; B: 8 out of 14 correct and 35 answered), divided by all
answered questions; for LatWeave the numerator counts correct answers verbatim in the
lattice corpus (6/6 correct), divided by 22 non-sentinel answers. On the *same* MiniLM
top-5 `gold_in_top5` flag for LatWeave, only 1 of 6 correct answers has gold in MiniLM
top-5 (`1/22` per answer on that flag).

On the per-committed-answer anchored-correct column under each arm's own evidence
source, the ordering is 0.273 (LW) vs 0.243 (A) and 0.229 (B). CIs are wide at this n
(Wilson 95%: LatWeave 6/22 [0.13, 0.48]; A 18/74 [0.16, 0.35]; B 8/35 [0.12, 0.39]) and
the difference is not statistically significant (Fisher two-sided p = 0.76 for 8/35
vs 6/22) — read as an in-this-audit comparison on stated rulers, not a population rate
or a significance claim.

Unanchored share of *correct* answers (reader 1): A 18/36 = 50% (CI [0.34, 0.66]);
B 6/14 = 43% (CI [0.21, 0.67]) on the MiniLM top-5 ruler; LatWeave 0/6 on its corpus
verbatim ruler (whereas 5/6 of its correct answers have gold outside MiniLM top-5).
Both prompted arms certify correct answers that their own retrieved context does not
contain.

## 2. The operating point is a dial, not a threshold

Arms A and B are the same system; the only variable is one added sentence. On reader 1
the cross-tab on answerable questions: both answer 34 (A 13 / B 14 correct); A-only 40
(A 23 correct, all forfeited by B); B-only 1; both abstain 784. The sentence moves the
operating point along a volume/leak frontier — attempts 74 → 35, leaks 10 → 3 — with no
calibration to any budget. Decision stability (temperature 0.7, 5 samples): A flips on
9/312 unanswerable questions, B on 3/312; LatWeave's structural gate has zero decision
variance by construction.

## 3. Reader 2 (qwen-long): the dial swings, the structural leak does not

Same prompts, same retrieval, same scorer, second reader:

| Arm | Answered | Correct | Per-attempt EM | Anchored-correct (same rulers as §1) | Leak (n=312) |
|---|---:|---:|---:|---:|---|
| A: standard | 198 | 55 | 0.278 | 20/198 = 0.101 | **32 (0.103)** |
| B: strict | 159 | 49 | 0.308 | 16/159 = 0.101 | **20 (0.064)** |
| LatWeave | 22 | 6 | 0.273 | 6/22 = 0.273 | **5 (0.016, unchanged)** |

Three facts. (i) **The strict arm's entire leak advantage was reader-specific luck**:
0.010 on reader 1 becomes 0.064 on reader 2 — four times LatWeave's budget — while
LatWeave's structural 0.016 does not move. Under reader 2, *no* prompted arm meets the
0.016 budget. (ii) **The judge failure replicates and worsens**: unanchored share of
correct answers rises to A 35/55 = 64% (CI [0.50, 0.75]) and B 33/49 = 67%
(CI [0.53, 0.79]); unanchored leaks appear at scale (A 24/32, B 18/20 absent-type).
(iii) **Anchored-correct collapses** for both prompted arms (0.101 each) while
LatWeave is unchanged (0.273).

The six world-knowledge questions the reader-1 strict arm certified without evidence
(Texas/Houston, England/Gloucestershire, England/Yorkshire, California/UCLA,
United States/Dallas, London-vs-Zimbabwe→No) were re-answered without evidence by
reader 2 as well — two still scored correct (Texas, California), three were attempted
parametrically and wrong ("United Kingdom" for England), one phrased right but
unscored. The containment judge cannot enforce its own rule on either reader.

## 4. Where LatWeave's answerable volume goes (and what 14.4% bounds)

**Dev_tune answerable funnel (n=859, from `metrics/e4_iirc_latweave_perq.jsonl`
filtering `answer_type != "none"`):** LatWeave's non-sentinel answer volume (22/859 =
2.56% coverage) is the residual of three sequential filters, not of one stage alone:

| Stage / outcome on 859 answerable | Count | Share of 859 | Meaning |
|---|---:|---:|---|
| `no_hit` (empty exact-only meet) | 632 | 73.6% | No non-sentinel lattice value set returned for the plan |
| Sentinel abstention | 205 | 23.9% | A lattice point IS met (`phase1_lattice`), but the gate declines to commit and renders `"no information"` |
| Non-sentinel committed answer | 22 | 2.6% | 6 correct (EM 6/859 = 0.0070; per-attempt 6/22 = 0.273; 6/6 verbatim in corpus) |

Sum check: 632 + 205 + 22 = 859. Paper Table 7 `Resolved` (26.4% = 227/859) counts the
205 sentinel lattice hits together with the 22 non-sentinel answers; its `Resolved-EM`
is 6/227 = 0.0264, whereas `Recall measure (answerable EM)` is 6/859 = 0.0070.

**What the 14.4% MiniLM top-5 figure bounds — and what it does not.** Deterministically
recomputed, 124/859 = 14.4% of dev_tune answerable questions have the gold string in
the MiniLM top-5 retrieved context. That is the retrieved-context ceiling of prompted
arms A and B, which read only those five passages/sentences. It is **not** LatWeave's
lattice coverage ceiling: LatWeave's executor queries lattice nodes and never reads
MiniLM top-5, and **5 of its 6 correct answers have gold outside MiniLM top-5**
(`'no'`, `'Nevada'`, `'England'`, `'Indiana'`, `'yes'`; only `'Full Moon Fever'` is in
top-5). Consequently, attributing LatWeave's 0.0070 EM primarily to a 14.4% top-5
retrieval ceiling would conflate two different execution paths.

**Three mechanisms jointly produce the low answerable EM.** (a) Extraction coverage:
part of the gold strings never enter the lattice value set. (b) Exact-only Phase-1
value granularity/mapping: a gold string present in the lattice value set is not
returned by the exact meet chain (`gold-in-grid no-hit`). (c) Sentinel abstention
gating: 205/859 (23.9%) dev_tune answerable items reach a lattice point but are
abstained by the sentinel gate — so on IIRC abstention conservatism/gating is a real,
sizeable component: neither extraction alone nor abstention alone explains the gap.
Paper §8.1 explicitly frames IIRC as an abstention stress test under exact-only
lattice-direct execution where low recall is expected by construction.

**Held-out attribution (paper Table 11 ("Failure attribution matrix", IIRC held-out row; terminology in Appendix B), n=95
answerable).** In Appendix B, *gold-in-grid* is defined as the gold string occurring
anywhere in the **lattice's value set** (answerable items only) — it is a lattice
value-set probe, not a MiniLM retrieval hit. The 95 items split as:
2 non-sentinel answers (1 correct, 1 wrong) + 22 sentinel abstentions (11 in-grid /
11 not-in-grid) + 39 `gold-in-grid no-hit` + 32 `never-extracted no-hit`
(39 + 32 = 71 `no_hit` items). Among the **93 answerable abstentions** (71 no-hit +
22 sentinel), **50 (53.8%) already have gold in the lattice value set** (39 meet
misses + 11 in-grid sentinels) and **43 (46.2%) do not** (32 never-extracted +
11 not-in-grid sentinels). Thus 32/95 is the fraction of all 95 held-out answerable
items whose gold is absent from the lattice value set — not "32 retrieved gold hits";
and on held-out, exact-only value granularity/mapping plus sentinel gating (50/93
abstentions in-grid) is at least as large a recoverable bucket as extraction coverage
(43/93 not in the lattice value set).

**Value cleaning: ingestion-only ablation and the frozen main lattice (paper §8.2 / App. D, Table 7, E4/E4d).**
Value cleaning rewrites sentence-level dimension values into clean entities on
entity-type dimensions at ingestion only (3,158 unique sentence values: 2,645
split/replaced, 544 kept; normalized dimensions 321 → 350, instances 5,862 → 6,768).
Query logic, prompts, temperature (0.0, seed 88) and scorer are unchanged, but
rebuilding the lattice changes the dimension inventory visible to the planner, so
pre- vs post-cleaning below is a frozen-pipeline system ablation (66/1,301 committed
strings differ: 6/130 on held-out, 60/1,171 on dev_tune), not a byte-identical-plan
replay.

**The post-cleaning lattice IS the paper's frozen main lattice.** The post-cleaning
per-question predictions here match the packaged Table 7 / E4 (`metrics/e4_iirc_latweave_perq.jsonl`)
and E4d (`metrics/e4d_iirc_heldout_latweave_perq.jsonl`) LatWeave rows on **0 prediction
mismatches out of 1,301 questions**, and the post-cleaning dev_tune row is Table 7's
dev_tune column (answerable EM 6/859 = 0.0070, Resolved 227/859 = 26.4%, leak 5/312 = 0.016).
A full-dev (1,301) replay and split-isolated replays (`--restrict-qids` held-out 130 and
dev_tune 1,171) give **0 prediction and 0 phase mismatches on all 1,301 items**, confirming
that held-out and tune-pool execution are unaffected by batch composition.

**Metric definitions (stated explicitly to avoid denominator confusion):**
- `EMfull` in the original ablation log (and paper §8.2) is **EM among Phase-1 lattice-resolved answerable items**
  (`phase = phase1_lattice` on answerable rows, including sentinel commitments) — the same quantity Table 7 labels `Resolved-EM (lattice-direct
  hits)` (post-cleaning denominators 251 on full dev, 227 on dev_tune, 24 on held-out;
  e.g. 7/251 = 0.0279 and 6/227 = 0.0264). It is **not** answerable EM.
- **Answerable EM** uses all answerable items as denominator (95 held-out, 859 dev_tune,
  954 full dev), matching Table 7's `Recall measure (answerable EM)`.
- **Leak** = non-sentinel committed answer on unanswerable items (`pred` outside
  `{"", "no information"}`, identical to `leak_class = vacuous_leak` in the LatWeave
  per-question files). **Abstention accuracy** on unanswerable items is `1 − leak`
  (paper's 34/35 = 0.971 on held-out, 307/312 = 0.984 on dev_tune). Paper's "abstention
  score" `0.899 → 0.966` on full dev is `(1 − leak)²` (`0.8989 → 0.9657`).

| Split | Arm | Answerable EM | Leak (unanswerable) | Abstention accuracy (1 − leak) | Non-sentinel committed on answerable | Resolved-EM (`EMfull`, Phase-1 answerable denominator) |
|---|---|---|---|---|---|---|
| Held-out 130 (95+35) | Pre-cleaning (`iirc_dev`) | 1/95 (0.0105) | **3/35 (0.0857)** | 32/35 (0.914) | 1/95 | 1/24 (0.0417) |
| Held-out 130 | Post-cleaning = **Table 7 frozen row** | **1/95 (0.0105)** | **1/35 (0.0286)** | **34/35 (0.971)** | **2/95** | 1/24 (0.0417) |
| dev_tune 1,171 (859+312) | Pre-cleaning (`iirc_dev`) | 3/859 (0.0035) | **15/312 (0.0481)** | 297/312 (0.952) | 36/859 | 3/232 (0.0129) |
| dev_tune 1,171 | Post-cleaning = **Table 7 frozen row** | **6/859 (0.0070)** | **5/312 (0.0160)** | **307/312 (0.984)** | 22/859 | 6/227 (0.0264) |
| Full dev 1,301 (954+347) | Pre-cleaning (paper §8.2 baseline) | 4/954 (0.0042) | **18/347 (0.052)** | 329/347 (0.948) | 37/954 | **4/256 (0.0156)** |
| Full dev 1,301 | Post-cleaning (paper §8.2 cleaned) | **7/954 (0.0073)** | **6/347 (0.017)** | **341/347 (0.983)** | 24/954 | **7/251 (0.0279)** |

**Paired exact tests and item-level mechanics (recomputable from `metrics/iirc_value_clean_ablation_perq.jsonl`):**
- **Held-out 130**: leak falls **3/35 → 1/35** (−66.7% relative; 3 pre-cleaning leaks
  removed, 1 new leak added; discordant 3 vs 1, exact two-sided McNemar **p = 0.625**, n.s.
  at n=35), abstention accuracy rises 0.914 → 0.971, and answerable EM is unchanged at
  1/95 (discordant 0 vs 0, p = 1.0). All 6 changed held-out predictions: `q_11263`,
  `q_11367`, `q_11981` go from leaked full-sentence strings to `"no information"`; `q_10901`
  goes from `"no information"` to a short non-answer (`Category 3 status`); `q_12074` goes
  from empty string to `"no information"` (both count as abstention); `q_10912` (answerable)
  goes from `"no information"` to a wrong date (`2007`, EM 0 → 0). The one held-out correct
  answer is identical pre/post.
- **dev_tune 1,171**: leak falls **15/312 → 5/312** (discordant 12 vs 2, exact two-sided
  McNemar **p = 0.0129**, significant at α=0.05) and answerable EM doubles **3/859 → 6/859**
  (+100% relative; discordant 1 lost vs 4 gained, p = 0.375, n.s.). Non-sentinel committed
  volume on answerable items drops 36 → 22 because wrong sentence-fragment answers are
  replaced by clean abstentions while correct answers double.
- **Full dev 1,301**: leak falls **18/347 → 6/347** (discordant 15 vs 3, exact McNemar
  **p = 0.0075**) and Resolved-EM (`EMfull`) rises **0.0156 → 0.0279** (4/256 → 7/251, +79%
  relative); answerable EM rises 0.0042 → 0.0073 (4/954 → 7/954, discordant 1 vs 4, p = 0.375).

**Caliber separation:** paper §8.2's `0.0156 → 0.0279` and `0.052 → 0.017` pair the
**pre-cleaning full-dev** row (`iirc_dev`, 954 answerable + 347 unanswerable, Phase-1
resolved denominator 256 → 251) with the **post-cleaning full-dev** row — not with
Table 7's dev_tune tune pool (n = 1,171, answerable denominator 859, dev_tune leak
5/312 = 0.016) and not with held-out (95 + 35). `EMfull` 0.0279 (7/251 resolved) therefore
does not contradict Table 7's answerable EM 0.0070 (6/859): different numerators'
denominators (resolved vs all answerable) and different subsets (full dev vs dev_tune).

**Relation to RAG on held-out (honest boundary):** pre-cleaning LatWeave's held-out leak
point (`3/35 = 0.0857`) equals standard RAG's measured held-out leak point (`3/35` in E4d);
value cleaning brings LatWeave's leak point down to **1/35**, one third of standard RAG's
point estimate. Cleaning does **not** lift LatWeave's held-out raw EM point to standard
RAG's 3/95 (both pre- and post-cleaning are 1/95; RAG's 3/95 vs 1/95 edge is non-significant,
McNemar p = 0.625, and 2/3 of RAG's held-out correct answers are absent from its own top-5).
What cleaning establishes on held-out and dev_tune is the **abstention/leak axis**: a large
share of low-recall and leak behavior is controlled by ingestion value granularity, while
the residual answerable-EM ceiling on held-out (50/93 abstentions still having gold in
lattice values post-cleaning) is governed by exact-meet granularity/mapping and sentinel
gating, and on value-type items by derived-quantity abstention (paper's value boundary).

## 5. Leak anatomy, same ruler

| Arm | Leaks | Distractor (string in own evidence) | Absent (string not in own evidence) |
|---|---:|---:|---:|
| LatWeave | 5 | 4 + 1 compression-of-source (all `vacuous_leak`: evidence-anchored, semantically wrong) | **0** |
| A: standard (r1) | 10 | 6 | 4 |
| B: strict (r1) | 3 | 3 | 0 |
| A: standard (r2) | 32 | 8 | 24 |
| B: strict (r2) | 20 | 2 | 18 |

LatWeave's five leaks are all evidence-anchored value-match false positives (the
lattice returns a true fact that does not answer the question) — a failure of match
semantics, never of fabrication. Prompted arms leak both ways, and the absent-type
leaks (answers with no trace in the arm's own evidence) grow with reader looseness.

## 6. Reading

The strict arm's higher total EM under a nominally tighter budget decomposes into:
(i) more committed answers (35 vs 22) — a volume difference set by prompt wording;
(ii) 43% (reader 2: 67%) of its correct answers produced with the gold string absent
from its own retrieved context — parametric answers certified as "explicitly
contained"; (iii) a leak figure that is a property of the reader-prompt pairing, not of
the method — it violates the same budget by 4× under a second reader, while LatWeave's
structural leak is reader-invariant. On the anchored-correct ruler per committed
answer, in this audit, LatWeave is not behind (6/22 vs 8/35), and it is the only arm
inside the leak budget on both readers. The standard arm wins the raw answerable axis
(0.042) while leaking at 2× budget with half of its correct answers unanchored.

## Reproduction

- Per-question rows (prompted arms, reader 1):
  `metrics/e4_iirc_rootcause_perq.jsonl` — question, gold, both arms' answers /
  abstention / EM, and `gold_in_top5` from a local recomputation of the same MiniLM
  top-5 retrieval.
- Per-question rows (prompted arms, reader 2):
  `metrics/e4_iirc_reader2_perq.jsonl` — same fields under qwen-long.
- Per-question rows (LatWeave): `metrics/e4_iirc_latweave_perq.jsonl` — 1,171 rows:
  pred, phase, EM, `answered`, `leak_class`, and `pred_in_corpus_verbatim` against the
  IIRC dev corpus. Note on `answered` in this file: `answered=True` is set on 27 rows —
  the 22 non-sentinel answers on answerable items (22 = 16 verbatim-corpus + 6
  non-verbatim sentence-form, all 6 wrong) *plus* the 5 unanswerable `vacuous_leak`
  rows. The coverage figure 22/859 filters to `answer_type != "none"`. The 6 correct
  answers are `no` (gold `no`), `Full Moon Fever`, `Nevada`, `England`, `Indiana`,
  `yes`; only `Full Moon Fever` has `gold_in_top5=True` in `metrics/e4_iirc_rootcause_perq.jsonl`
  (join on `qid`).
- Mechanical details: retrieval = all-MiniLM-L6-v2 cosine, top-5, over the 3,726-sentence
  question-blind pool; readers at temperature 0.0, seed 88 (reader 1: qwen-default;
  reader 2: qwen-long); abstention markers for prompted arms: "无法确定" / "no
  information" / "cannot determine" / "无法回答" / "不足以"; LatWeave sentinel string:
  "no information" (counts as abstention, as in the paper). Anchoring normalization:
  strict = lowercase, non-word characters to space, whitespace collapsed; lenient adds
  a trailing-"s" strip on tokens. Both variants were computed for every flag above; all
  reported "absent"/"unanchored" counts are absent under *both* variants. Wilson CIs are
  score intervals on the stated counts.
- Experiment scope: §1 covers the dev_tune reader-1 comparison; decision stability
  at temperature 0.7 is summarized in §2 (5 samples on the two prompted arms only);
  §3 reports the second-reader (qwen-long) rerun of the same dev_tune prompts; the
  95-question held-out attribution is paper Table 11 (and `e4d_heldout_samebudget.md`
  for the same-budget held-out comparison); the construction-time faithfulness audit
  is attachment `x2_lattice_faithfulness.md` (X2).
