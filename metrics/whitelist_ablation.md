# Relation-whitelist prompt ablation (2Wiki tuning pool, n = 200)

Purpose: isolate the contribution of governing relation names to the planner's
34-relation vocabulary from other factors, and contrast it with removing train gold
evidence (no-transfer rebuild in `attachments/w3w5_details.md`).

## Design (single prompt-line variable)

- Sample: the **first 200 question IDs of the tuning pool** (dev minus held-out; tuning
  pool, **not** a random draw and **not** held-out). Identical 200 questions in both arms.
- Input text to extraction: the dataset **context paragraphs** (paragraph title and
  sentences) of those 200 questions (identical paragraph sets in both arms). The
  extractor reads only the record ID and context columns — never question, answer or
  evidence-annotation fields.
- Only one line of the system prompt changes: the line specifying how to name the
  relation dimension. Every other instruction (subject/title rule, pronoun handling,
  value completeness for multi-object facts, extraction-only-from-stated-facts rule,
  JSON output schema and format) is identical.
  - **Whitelist-hint arm**: production behavior — the extractor is given the **34 most
    frequent relation names counted from training gold-evidence annotations** as naming
    hints, with a fallback allowing a short snake_case name when no listed name fits.
    (Because the fallback is allowed, this is the production governed prompt, not a
    hard closed-schema parser.)
  - **Free-naming arm**: asks for a short snake_case relation name of the model's choice
    with no prescribed vocabulary.
- Extraction decoding: same LLM client settings in both arms (temperature 0.0, seed 88;
  note production bulk extraction used temperature 0.1, so both arms here are re-extracted
  at 0.0 for clean isolation and never share cache with production). One extraction call
  per paragraph in both arms.
- Lattice construction and evaluation (identical path in both arms):
  - Deduplicate triples on normalized `(subject, relation, value)`; index dimensions by
    the stripped relation string. Each arm's lattice is an **in-memory mini-lattice over
    only these 200 questions' context-paragraph triples** (not the full 1.20M-instance
    corpus lattice).
  - Execute the **same frozen production plans** for these questions in both arms with
    **zero LLM calls** during execution and scoring.
  - Apply the **same production relation-alias mapping** when mapping plan relations to
    lattice dimensions in both arms.
  - Metric: **answer-set gold-in-set EM** under the paper's protocol normalization/alias
    scorer — 1 if any returned label matches `gold` (or the committed answer is scored
    when no label list is returned), else 0. This is the same gold-in-set family as the
    paper Table 1 headline EM on 2Wiki.
- Per-question outputs: `metrics/whitelist_ablation_perq.jsonl` (200 rows; recomputing
  the means and discordant counts from this file reproduces every EM below).

## Results

| Subset | n | Whitelist hint EM | Free naming EM | Difference (hint − free) |
|---|---:|---:|---:|---:|
| All | 200 | 0.7650 (153/200) | 0.5600 (112/200) | +20.5 pp (free naming −20.5 pp) |
| bridge_comparison | 38 | 0.9211 (35/38) | 0.8947 (34/38) | +2.6 pp |
| comparison | 48 | 0.8125 (39/48) | 0.3958 (19/48) | +41.7 pp |
| compositional | 86 | 0.6395 (55/86) | 0.4186 (36/86) | +22.1 pp |
| inference | 28 | 0.8571 (24/28) | 0.8214 (23/28) | +3.6 pp |

Overall change from removing the hint: **−20.5 percentage points** (0.765 → 0.560).
- Paired discordant questions: **43** answered correctly only with the hint vs **2**
  answered correctly only with free naming.
- **Exact two-sided McNemar (sign) test: p = 5.89e-11** (binomial exact on 45 discordant
  pairs; 5.9e-11 in the replies is its rounded form).
- 95% CI for the paired difference (normal approximation on paired differences):
  **[14.57, 26.43] pp** (printed [14.6, 26.4] pp in `attachments/w3w5_details.md`).
- Largest per-type drop: `comparison` (0.8125 → 0.3958, −41.7 pp) and `compositional`
  (0.6395 → 0.4186, −22.1 pp); bridge_comparison and inference are nearly unchanged.

## Mechanism: relation-name shattering and unmapped plan relations

| Quantity | Whitelist hint | Free naming | Ratio / change |
|---|---:|---:|---:|
| Raw extracted triples (per-question lists, before dedup) | 11,933 | 21,220 | +77.8% (~78% more) |
| Deduplicated `(s, r, v)` triples in mini-lattices | 9,439 | 16,865 | +78.7% |
| Distinct raw relation strings (stripped) | 197 | 4,103 | ~20.8× more names |
| Distinct normalized relation strings (alphanumeric-normalized) | 175 | 4,093 | space/underscore variants merged |

Free naming extracts **more** triples, not fewer, but fragments one logical relation into
many surface/granularity variants that the shared production alias layer does not all map
back to the planner's relation names:
- Synonym drift outside shared alias coverage: e.g., `nationality` (899 free-naming
  triples) instead of the plan relation `country_of_citizenship`. Unmapped plan-relation
  counts over the 200 frozen plans: `country_of_citizenship` fails to map on **28**
  questions under free naming vs **0** under the whitelist hint (`inception` also fails
  to map on 1 question under free naming vs 0 with the hint).
- Date granularity shattering: `release_year` (385 triples) alongside `release_date`
  (69), `birth_year` (267) alongside `birth_date` (714) — different granularity tokens
  are not interchangeable for range/date meet chains even where a general alias exists
  for one of them.
- Crucially, this happens **even though both arms share the production relation-alias
  mapping at evaluation**: the whitelist hint prevents naming divergence at extraction
  time, upstream of alias resolution.

## Honest boundaries (read before citing)

1. **Subset and split**: first 200 tuning-pool questions (used for prompt/tuning pool
   work, not held-out); results characterize paired sensitivity on this pool, not a new
   held-out benchmark number. Per-type cells are small (n = 28 to 86).
2. **Context-paragraph mini-lattices, not the full corpus lattice**: each arm only sees
   the ~10 context paragraphs per question, while frozen plans come from the full-corpus
   production run. Absolute whitelist-arm EM here (0.765) is therefore lower than full-corpus
   held-out production answer-set EM (0.8665); interpret the **paired difference (−20.5 pp)**,
   not the absolute level.
3. **What this isolates and what it does not**: this ablates the 34-relation naming hint in
   extraction (relation-name governance). It does not vary the meet/alias matcher at query
   time (that is `metrics/flateq_ablation.md`), nor does it remove all schema structure
   from the pipeline (the governed executor, plan grammar and 34-relation vocabulary used
   by the planner are still present).
4. **Temperature**: both arms are extracted at temperature 0.0 (production bulk extraction
   used 0.1), identically across arms.

## How this relates to no-transfer and to the minimal OpenIE rebuild (0.060)

- **No-transfer rebuild** (removes 409,882 train gold-evidence triples while **keeping**
  the governed schema/whitelist and full-corpus extraction governance):
  answer-set EM goes 0.866 → 0.809 (**5.6 pp unrounded**, 5.7 pp from rounded endpoints;
  see `attachments/w3w5_details.md`), still above Table 1 Naive/Dense/FLARE-style RAG
  (best 0.602). Train-specific gold facts contribute modestly and are not required for
  competitiveness.
- **Prompt-whitelist ablation above**: removing only the 34-relation naming hint costs
  **20.5 pp** despite extracting 78% more triples. Together with no-transfer, this supports
  the attribution that **relation-name governance to the planner's vocabulary is a major
  driver of the governed lattice's advantage**, far larger than train gold-fact transfer.
- **Minimal OpenIE rebuild on a separate n=300 sample (protocol EM 0.060 vs 0.830, official
  0.0567 vs 0.7567 on the same 300 questions)** is **not** an isolated schema ablation:
  it also changes single-round extraction (vs 15 merged rounds in the governed lattice),
  triple scale (20,353 triples and 5,917 raw relation phrases over 2,057 question-conditioned
  paragraphs vs 1,203,786 governed instances over the full corpus), cross-paragraph
  coreference resolution (absent; phrase coreference gaps noted in failure analysis) and
  entity/relation alignment (local MiniLM alignment vs LLM alignment). Its four alignment
  iterations move protocol EM **0.000 → 0.0033 → 0.0633 → 0.060**, and the only large jump
  (0.0033 → 0.0633) comes from **hand-adding a 38-entry relation morphological-variant
  table — i.e., manually rebuilding schema**. In the final iteration, question statuses
  include `hop_miss` 90 and `compare_miss` 113 (coverage/alignment misses), `seed_unresolved`
  5, and 92 non-empty `ok` returns of which only **18/300** match gold under the protocol
  scorer (heavy multi-value fan-out pollution under loose alignment). Consequently,
  0.060 measures **whole-pipeline ungoverned OpenIE failure under that engineering budget**:
  we do **not** cite it as proof that schema alone dominates (nor as proof that schema is
  irrelevant). Within the OpenIE rebuild itself, the 20,353 extracted triples were held fixed
  across all four alignment rounds (extracted once, never re-extracted), so the
  0.000→0.0633 jump came from adding relation-schema rules on fixed triples rather
  than new extraction. Per-question files for that separate OpenIE rebuild are not
  shipped here.
