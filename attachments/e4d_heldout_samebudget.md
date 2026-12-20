# E4d — IIRC held-out (Q3 original scene): same-budget three-arm comparison

> Supplement E4d (2026-12-18). kjhW W3/Q3 asked about IIRC held-out ("1 of 95 answerable");
> the 859+312 dev_tune comparison in `e4_rootcause.md` (labeled E4 in the README) is a
> controlled same-budget experiment on dev_tune (with its second-reader rerun). This note
> adds the minimal experiment for Q3's original scene, with a protocol identical to that
> dev_tune experiment (same retrieval, same prompts, same scorer, temp 0.0 / seed 88).
> In this note, `dev_tune` refers to those E4 numbers.

## Setup

- Data: IIRC held-out 130 questions (35 unanswerable + 95 answerable), qids fixed by the held-out
  manifest, the same set as paper Table 7.
- Retrieval: MiniLM cosine top-5 over all IIRC dev paragraph sentences (question-blind,
  symmetric with the lattice-construction discipline).
- Arms: A = standard RAG (the baseline RAG answer path, whose prompt includes a "cannot
  determine" fallback); B = strict abstention prompt (answer only if the context explicitly
  contains the answer).
- Readers: qwen-default (the same reader as the dev_tune quoted numbers) and qwen-long (second-reader
  robustness), 130 questions × 2 arms each.
- LatWeave reference row: production replay under the same harness as paper Table 7 (the
  sentinel string "no information" counts as abstention; per-question rows in `metrics/e4d_iirc_heldout_latweave_perq.jsonl`).

## Results (leak = wrong-answer rate on unanswerable; coverage = answer rate on answerable; EM = accuracy on answerable)

| Arm | Reader | leak | coverage | EM | anchored among correct |
|---|---|---|---|---|---|
| LatWeave | — (executor independent of LLM reader) | **1/35 = 0.0286** | 2/95 = 0.0211 | **1/95 = 0.0105** | lattice/corpus provenance (lattice-derived label, phase `phase1_lattice`); on MiniLM top-5 string ruler: 0/1 (see note) |
| Standard RAG | qwen-default | 3/35 = 0.0857 (**3× ours**) | 6/95 = 0.0632 | 3/95 = 0.0316 | 1/3 |
| Strict abstention | qwen-default | 2/35 = 0.0571 (**2× ours**) | 3/95 = 0.0316 | 1/95 = 0.0105 (ties ours) | 0/1 (the only correct answer is unsupported by its context) |
| Standard RAG | qwen-long | 6/35 = 0.1714 | 22/95 = 0.2316 | 4/95 = 0.0421 | 1/4 |
| Strict abstention | qwen-long | 5/35 = 0.1429 | 12/95 = 0.1263 | 3/95 = 0.0316 | 1/3 |

## Reading (direct answer to Q3)

1. **Same-budget verdict**: Q3 requires "both must meet the same limit on incorrect answers to
   unanswerable questions". The ceiling is defined on each scene's own unanswerable denominator:
   IIRC scene = LatWeave operating point 1/35 (0.0286), dev_tune scene = 5/312 (0.016). In both scenes
   **standard RAG exceeds the budget** (IIRC 3/35; dev_tune 0.032); the strict arm meets dev_tune (0.010) but exceeds
   IIRC (2/35), and after a reader swap both scenes exceed (0.064, 5/35) — the prompt arms' leak
   swings with the reader, with no stable knob; LatWeave's leak is reader-invariant (1/35 unchanged).
2. **Read EM honestly (paired tests, not point ratios)**: on IIRC held-out the strict arm ties our
   raw EM (1/95, exact McNemar p=1.0), with 2/35 vs 1/35 leak (point ratio 2×, but exact McNemar
   p=1.0) and 0/1 of its correct answers anchored in its own top-5 context. Standard RAG's raw EM
   point estimate is higher (3/95 vs 1/95), but the paired edge is **not statistically significant**
   (discordant 3 vs 1, exact McNemar p=0.625; Fisher p=0.621 for EM), its leak point estimate is also higher
   (3/35 vs 1/35, exact McNemar p=0.625) and exceeds our budget, and 2 of its 3 correct answers are
   not supported by its retrieved top-5. Counting source-anchored correct answers (lattice-derived
   ruler for LatWeave, own top-5 ruler for RAG; both rulers stated in point 3 below) gives **1 vs 1**
   (per-question anchored-correct McNemar p=1.0) — RAG's extra two correct answers add **zero**
   top-5-anchored correct answers on held-out. On dev_tune (larger n), standard RAG's raw EM point
   estimate is genuinely higher (0.042 vs 0.0070), while its leak also exceeds budget (0.032 vs 0.016)
   and 50% of its correct answers (18/36) are unanchored in its top-5. Our claim is verifiable
   abstention under low, reader-invariant leak — **not** raw EM dominance on IIRC.
3. **Anchored audit caliber (two rulers stated explicitly)**: for prompted arms, anchored =
   the answer string occurs (strict normalization: lowercase + strip punctuation + collapse
   whitespace) in that arm's retrieved MiniLM top-5 context, identical to `e4_rootcause.md`.
   LatWeave's executor queries lattice nodes rather than MiniLM top-5. On LatWeave's lattice-span
   ruler the correct held-out answer is a lattice-derived node value (1/1 lattice-derived);
   on the MiniLM top-5 string ruler it is **0/1**: its only correct answer is `'France'`
   (`q_11974`), which is **absent from the 5 retrieved `chunks`** stored in
   `metrics/e4d_iirc_heldout_qwen-default_perq_1797593758.jsonl` (chunk 2 mentions `Paris`,
   not `France`). By contrast, its wrong non-sentinel answer `'2007'` (`q_10912`) *is* a
   substring of a retrieved chunk, illustrating that MiniLM top-5 containment and question
   correctness are different things. Readers should therefore read `anchored among correct`
   with the ruler column, not as one identical string-membership test for all three arms.

## Multi-ceiling sensitivity (feasibility filtering of fixed T=0 operating points — prompt arms have NO threshold knob)

Prompt arms have **one fixed T=0 operating point each and no threshold knob** that can be dialed
to a target leak ceiling. The tables below are therefore **ex post feasibility filters on measured
points** (`measured leak ≤ ceiling`), not response curves showing how each arm's EM improves as a
leak budget is relaxed. In particular, setting the ceiling to 3/35 simply sets the shared budget
equal to standard RAG's own measured leak so that RAG's fixed point becomes eligible; it does not
make RAG better or change its behavior.

**IIRC held-out (reader1; 35 unanswerable + 95 answerable)**

| ceiling | feasible arm (measured leak) | coverage | EM (raw point estimate) | anchored among correct |
|---|---|---|---|---|
| 1/35 = 0.0286 | LatWeave (1/35) | 2/95 | 1/95 | 1/1 lattice-derived (0/1 MiniLM top-5 string ruler) |
| 2/35 = 0.0571 | + strict arm (2/35) | 3/95 | 1/95 (ties LW) | strict 0/1 (only correct answer unsupported) |
| 3/35 = 0.0857 | + standard RAG (3/35) | 6/95 | 3/95 (highest point estimate) | standard RAG 1/3 (2/3 unanchored) |

**Paired tests on held-out (computed from `metrics/e4d_iirc_heldout_*_perq_*.jsonl` and `metrics/e4d_iirc_heldout_latweave_perq.jsonl`; exact two-sided McNemar)**:
- Standard RAG vs LatWeave at the 3/35 ceiling: EM **3/95 vs 1/95**, discordant 3 vs 1, **p = 0.625** (n.s.);
  leak **3/35 vs 1/35**, discordant 3 vs 1, **p = 0.625** (n.s.; Fisher p = 0.614 for leak). Admitting RAG's fixed point at this
  ceiling admits **2 extra unanchored guesses and 2 extra leaks** (EM and leak edges both n.s.):
  source-anchored correct counts on each arm's stated ruler are **1 vs our 1 lattice-derived**
  (per-question McNemar **p = 1.0**; on the common MiniLM top-5 string flag alone, RAG has 1
  top-5-anchored correct and LW has 0).
- Strict arm at the 2/35 ceiling: EM **1/95 vs 1/95** (exact tie, **p = 1.0**), leak **2/35 vs 1/35** (**p = 1.0**),
  and **0/1** of its correct answers anchored in its own top-5 (0 anchored-correct answers vs 1 lattice-derived).
- With the **qwen-long** reader: standard RAG EM **4/95 vs 1/95** (McNemar **p = 0.25**) at leak **6/35** (p = 0.0625
  for leak), anchored 1/4 → anchored-correct count **1 vs 1** (p = 1.0); strict EM **3/95 vs 1/95** (**p = 0.50**)
  at leak **5/35** (p = 0.125), anchored 1/3 → anchored-correct count **1 vs 1**. So under a second reader,
  higher raw-EM point estimates are again non-significant and still add no extra anchored-correct answers.

**dev_tune (E4 in README; reader1; 312 unanswerable + 859 answerable)**

| ceiling | feasible arm (measured leak) | coverage | EM (raw point estimate) | anchored |
|---|---|---|---|---|
| 0.010 | strict arm (0.010) | 0.041 | 0.016 (highest point estimate at this row) | 6/14 correct unanchored; anchored precision 8/35 = 0.229 |
| 0.016 | + LatWeave (0.016) | 0.026 | 0.0070 | corpus-span ruler: 0/6 unanchored, 6/22 = 0.273 per answer; MiniLM top-5 flag: 5/6 correct unanchored (1/6 in top-5); anchored EM 6/859 vs 8/859 |
| 0.032 | + standard RAG (0.032) | 0.086 | 0.042 (highest point estimate) | 18/36 correct unanchored (50%) |

Note on the two dev_tune rows above: LatWeave's `6/22 = 0.273` uses its corpus-span ruler
(6/6 correct answers verbatim in corpus). On the MiniLM top-5 `gold_in_top5` flag (the
ruler behind strict arm's `8/35`), LatWeave's correct answers are 1/6 (`1/22` per answer),
and its unanchored share of correct answers on that MiniLM top-5 flag is 5/6. The two
tables in this section report coverage as non-sentinel committed-answer rate on answerable
questions; paper Table 7's `Resolved` (`25.3% = 24/95` held-out, `26.4% = 227/859` dev_tune)
additionally includes sentinel hits (22 and 205 respectively).

**Reading**: on held-out, looser ceilings do **not** unlock a better RAG tradeoff curve: prompt arms
have no knob, and the higher raw-EM point estimates admitted by looser ceilings are **non-significant**
and **unanchored** (source-anchored correct counts on stated rulers stay 1 vs 1 on held-out for standard RAG, and strict's correct
answer is unanchored). On dev_tune we openly acknowledge that standard RAG's fixed point achieves higher raw EM
(0.042 vs 0.0070) and strict achieves 0.016 — at higher leak than LatWeave for standard RAG (0.032 vs 0.016) and
with 50% of standard RAG's correct answers unanchored in its top-5 (and 43% for strict, 6/14). Root cause of LatWeave's low answerable EM here is multi-causal — extraction coverage, exact-only
value granularity/mapping, and sentinel gating (IIRC is an abstention stress test in paper §8.1 where
low recall is expected by construction): on dev_tune the 859 answerable items split into **632 no_hit
(73.6%)**, **205 sentinel abstentions (23.9%, lattice point met but gate returns `"no information"`)**
and **22 non-sentinel answers** (6 correct; see `attachments/e4_rootcause.md`). The **124/859 = 14.4%**
gold-in-MiniLM-top-5 rate bounds prompted RAG's context, **not** LatWeave's lattice coverage (LatWeave
never reads MiniLM top-5; 5/6 of its correct dev answers have gold outside top-5). On held-out Table 11's
attribution of the 95 answerable questions (`gold-in-grid` = gold string in the lattice value set,
Appendix B — not a retrieval flag), **32/95** are `never-extracted no-hit` (gold absent from the lattice
value set), **39/95** are `gold-in-grid no-hit` (gold in the lattice value set, not returned by exact
meet — value granularity/mapping), **22** are sentinel abstentions (**11 in-grid / 11 not-in-grid**) and
**2** are answered (32+39+22+2 = 95). Hence **50 of the 93 answerable abstentions (53.8%)** already have
gold in the lattice value set (39+11) and **43 (46.2%)** do not (32+11). With the qwen-long reader, prompt-arm leaks shift up (IIRC
6/35, 5/35; dev_tune 0.103, 0.064) while LatWeave's stays fixed (1/35, 5/312). We claim **verifiable, low-leak,
reader-invariant abstention with provenance**, not EM dominance on IIRC.

## Mechanical reproducibility

- Per-question outputs: `metrics/e4d_iirc_heldout_qwen-default_perq_*.jsonl` and
  `metrics/e4d_iirc_heldout_qwen-long_perq_*.jsonl` (each row: both arms' raw answers, abstain
  flag, EM, anchored verdict for correct answers, retrieved top-5 sentences).
- Summaries: `metrics/e4d_iirc_heldout_qwen-default_summary_*.json` and
  `metrics/e4d_iirc_heldout_qwen-long_summary_*.json`.
- Determinism: temp 0.0 / seed 88; scorer = the paper's exact-match scorer. The retrieval index
  is rebuilt deterministically with no randomness.
