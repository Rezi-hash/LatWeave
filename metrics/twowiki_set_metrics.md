# 2WikiMultihopQA held-out: answer-set precision/recall from untruncated full sets (n = 1,258)

Notation (matching `metrics/metaqa_set_metrics.md` and README `## Notes`): `Â` = the
**untruncated full returned label set** of a question (exact-string deduplicated executor
answer labels); `A*` = the gold answer set. Every 2Wiki held-out question has a single
reference string, so `|A*| = 1`.

**Scope of this file**: all numbers below use the full replayed returned sets on **all
1,258 rows** — no `labels[:10]` cap, no `[pred]` fallback on rows without cached label
lists, and zero LLM calls (deterministic replay of frozen plans on the compiled production
lattice using the paper's protocol normalization and alias scorer). Every row and both
returned sets are shipped in `per_question_outputs/twowiki_full_sets_1258.jsonl`, so every
number in both tables below can be recomputed directly from that file.

## Definitions (singleton gold `A* = {gold}`)

For each question, `hit = 1` iff at least one label in `Â` matches `gold` under the paper's
protocol normalization and alias rules (the same gold-in-set hit used for the paper's
headline answer-set EM), else `0`. For singleton `A*`, the gold-side intersection count
is taken as `|Â ∩ A*| = hit` (multiple surface variants of the same single gold entity in
`Â` count as retrieving the one gold item, so per-question precision never exceeds recall).

- Precision per question: `P_i = hit_i / |Â_i|` (`P_i := 0` when `Â_i = ∅`); with
  `hit_i ∈ {0,1}` and singleton `A*`, a hit with `|Â_i| = k` gives `P_i = 1/k`.
- Recall per question: `R_i = hit_i` (`|A*| = 1`), so **mean recall `R` = any-hit =
  gold-in-set EM**.
- **micro P** = `Σ_i hit_i / Σ_i |Â_i|` (pooled); **macro P** = mean of `P_i`.
- **set-F1 (macro)** = mean over questions of `2·P_i·R_i / (P_i + R_i)` (`0` when `P_i + R_i = 0`).
- **strict Set-EM** = fraction with `Â = A*` (i.e., `|Â_i| = 1` and `hit_i = 1` — exact
  set equality, **not** the committed single-answer protocol EM in Table 1's `strict` row).

## Main table — temperature-0.0 replay plans (paper `lw_aset` caliber, R = 0.8665)

These `hit` values reproduce `lw_aset` on all 1,258 rows with **0 mismatches** (1,090 hits,
0.86645, printed 0.866 in paper Table 1 `EM`).

| Split | n | R (= any-hit) | micro P | macro P | set-F1 (macro) | strict Set-EM (`Â = A*`) | mean \|Â\| | empty sets |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| bridge_comparison | 275 | 0.9745 | 0.9781 | 0.9745 | 0.9745 | 0.9745 | 0.9964 | 1 |
| comparison | 304 | 0.8882 | 0.9541 | 0.8882 | 0.8882 | 0.8882 | 0.9309 | 21 |
| compositional | 524 | 0.8168 | 0.6158 | 0.6731 | 0.7156 | 0.5573 | 1.3263 | 63 |
| inference | 155 | 0.8000 | 0.6889 | 0.7423 | 0.7599 | 0.6903 | 1.1613 | 10 |
| **All** | **1,258** | **0.8665** | 0.7612 | 0.7995 | 0.8193 | 0.7448 | 1.1383 | 95 |

Micro P denominator/numerator: All = **1090/1432 = 0.7612**
(0.761173); per-type micro P fractions:
bridge_comparison 268/274,
comparison 270/283,
compositional 428/695,
inference 124/180.

## Companion table — production frozen plans from the single scored run (cached `em` caliber, R = 0.8649)

These replay hits reproduce the production scored file's cached `em` column on **1,258/1,258**
rows with **0 mismatches** (1,088 hits, 0.8649), and replayed committed `ans` equals `pred`
on **1,258/1,258** rows. The two plan sets differ on 2 gold-in-set questions (1,090 vs 1,088),
as already noted in README `## Notes`.

| Split | n | R (= any-hit) | micro P | macro P | set-F1 (macro) | strict Set-EM (`Â = A*`) | mean \|Â\| | empty sets |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| bridge_comparison | 275 | 0.9745 | 0.9781 | 0.9745 | 0.9745 | 0.9745 | 0.9964 | 1 |
| comparison | 304 | 0.8882 | 0.9541 | 0.8882 | 0.8882 | 0.8882 | 0.9309 | 21 |
| compositional | 524 | 0.8149 | 0.6135 | 0.6712 | 0.7137 | 0.5553 | 1.3282 | 63 |
| inference | 155 | 0.7935 | 0.6949 | 0.7359 | 0.7534 | 0.6839 | 1.1419 | 13 |
| **All** | **1,258** | **0.8649** | 0.7608 | 0.7979 | 0.8178 | 0.7432 | 1.1367 | 98 |

Micro P All = **1088/1430 = 0.7608**
(0.760839). Production empty sets = 98 (= `resolved=False`:
63 compositional + 21 comparison + 13 inference + 1 bridge_comparison; `pred` non-empty on
1,160 rows), versus 95 empty sets under the temperature-0.0 re-planned set.

## Verification against cached label lists (why earlier cached-list P is retired)

- Cached `detail.answer_labels` in the temperature-0.0 replay log exist as non-empty lists
  on only **606/1,258** rows and were **capped at `labels[:10]`**.
- Comparing our untruncated lists with those 606 cached lists: **prefix match on 606/606
  rows (0 mismatches)**. Exactly **5 rows** have more than 10 distinct labels once
  untruncated (true lengths **11, 12, 12, 13, 17**; maximum **17**), whereas the capped
  cache showed length 10.
- On the other **557** non-empty-`pred` rows (and 95 empty rows), an earlier version of this
  file fell back to `L = [pred]` while using full-set `lw_aset` as the numerator. That mixed
  a full-set numerator with a truncated/singleton denominator (giving 0.7692/0.7996 and
  mean size 1.126 on an inconsistent 1,417-element denominator), so those fallback P values
  are retired and replaced by the uniform full-set numbers above. A 606-row-only reference
  is likewise no longer needed now that all 1,258 full sets are computed and shipped.

## How to read these numbers (caliber boundaries)

1. **Precision vs recall**: `R` (0.8665) is coverage of the singleton gold anywhere in `Â`;
   micro P (0.7612) penalizes extra labels per question. Mean `|Â|` is 1.1383 overall and
   largest on compositional questions (1.3263, micro P 0.6158) where meet chains return
   several valid lattice values for a single-gold benchmark. This differs from MetaQA
   (where `|A*|` grows to 13.39 on 3-hop and micro P stays 0.9461 while strict Set-EM drops
   on extras) because 2Wiki gold sets are singletons here.
2. **`R` here (`lw_aset`) ≠ committed single-answer protocol EM**: on `bridge_comparison`
   (0.9745) and `comparison` (0.8882) they coincide; on `compositional` (R = 0.8168 vs
   committed protocol EM 0.7309) and `inference` (R = 0.8000 vs committed protocol EM
   0.7677) they differ because a multi-label set can contain gold while its first committed
   label differs. Committed single-answer protocol EM overall is **0.8267** (Table 1 strict
   row **0.827**; per-type exact values in `attachments/w3w5_details.md`), and official EM
   on `pred` is **0.7536** (Table 5 **0.754**).
3. **`strict Set-EM` here (0.7448 / 0.7432) ≠ Table 1 strict row (0.827)**: strict Set-EM
   requires set equality `Â = A*`, so any multi-label return fails it even when gold is
   present — **165** rows in the temperature-0.0 table (and **166**
   in the production-plan table) have `|Â| ≥ 2` and all count as misses for set equality,
   even though many of them hit gold (`hit_i = 1`). Table 1's strict row scores only the
   single committed label `pred`. Full per-question sets let you compute any alternative
   convention directly.
4. **Relation to `metrics/span_support_audit.md`**: that audit intentionally reports its
   fixed cached-list scope (1,163 non-empty lists, 95 empty lists; `≥1` supported label per
   question) for which 0/1,163 LatWeave answered rows are unsupported. Its `95 abstentions`
   is that audit's empty-list count, whereas production `pred` abstentions number 98
   (and full-set empty sets are 95 under temp00 replay and 98 under production plans, as
   tabulated above).
