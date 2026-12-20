# Span-support audit (2WikiMultihopQA held-out, n = 1,258)

Mechanical check of whether each emitted answer string occurs verbatim in the
evidence the system itself designates. It measures fabrication (a string absent
from the cited evidence), not human-judged groundedness.

## Criterion

An answer string `a` counts as **supported** iff `compact(a)` occurs as a substring in
the concatenated `compact` evidence, where `compact` = NFKD accent stripping, lower-casing,
and retention of alphanumeric characters only. Thus "verbatim" in the responses refers to
containment after this compact normalization, not byte-identical raw whitespace/punctuation.

- **LatWeave**: `source_text` of the lattice instances that assert the value;
  answer labels are aligned to instances through the lattice records (label ↔ predicate
  value), with no fuzzy matching.
- **HippoRAG 2**: the retrieved candidate titles plus their passage texts.

Explicit refusals ("does not contain", "no information", "unable to", …) are
reported separately and are not counted as unsupported.

## Result

| System | answered | unsupported | rate | refusals | abstentions |
|---|---|---|---|---|---|
| LatWeave | 1,163 | 0 | 0.00% | 0 | 95 |
| HippoRAG 2 | 1,258 outputs (incl. 11 refusals) | 62 | 4.93% | 11 | 0 |

Scope and criterion notes (important for exact interpretation):
1. *LatWeave label-list scope*: LatWeave's cached label lists `L` are taken from the
   deterministic temp00 replay (`detail.answer_labels` on 606/1,258 rows; fallback to
   `[pred]` on rows without cached `answer_labels`, giving 1,163 non-empty lists and 95
   empty lists — an audit-specific cached-list scope, narrower than the untruncated
   full-set replay on all 1,258 rows in `metrics/twowiki_set_metrics.md` and
   `per_question_outputs/twowiki_full_sets_1258.jsonl`). In the production scored file,
   `pred` is non-empty on 1,160 rows (98 `resolved=False`) — the 3-row difference comes
   from temp00 plan changes. Because all LatWeave `unsupported` cells are **0** across
   every question type, `0 unsupported` is invariant to this label-list scope difference.
2. *Per-question aggregation*: a question's LatWeave row is marked supported if **at least
   one** string in its label list `L` is supported by its asserting instance `source_text`
   (the audit loop breaks on the first supported string); RAG is checked on its single
   committed output string. The LatWeave row therefore reports that **no answered question
   lacked a supported label under its designated instance spans**, which together with the
   lattice-node construction bounds fabrication — it is not a claim that every individual
   label or human-judged entailment has been manually verified (see Reading).
3. *HippoRAG 2 denominator*: `62/1,258 = 4.93%` and the per-type denominators include the 11
   refusals (so refusals count as non-unsupported in the denominator, while not counted in
   the 62 unsupported numerator). Excluding the 11 refusals from the denominator, unsupported
   per RAG output is `62/1,247 = 4.97%`. Per-type counts `41+17+2+2 = 62` match the total.

Unsupported rate by question type:

| Type | LatWeave | HippoRAG 2 |
|---|---|---|
| compositional | 0/461 = 0.00% | 41/524 = 7.82% |
| inference | 0/145 = 0.00% | 17/155 = 10.97% |
| comparison | 0/283 = 0.00% | 2/304 = 0.66% |
| bridge_comparison | 0/274 = 0.00% | 2/275 = 0.73% |

## Reading

- The zero row is partly structural: answers are lattice node labels, and nodes
  are populated from instance predicates whose spans contain the surface form.
  It therefore bounds **fabrication**, not **answer correctness** (EM/any-hit
  are reported separately).
- The RAG figure is a favourable lower bound: every retrieved candidate title and
  its passage is admitted as evidence, whereas the reader saw a smaller context.
- Neither column captures "string present but semantically unrelated", which
  requires human annotation; that evaluation is committed for revision.

## Reproduce

The audit is zero-LLM and deterministic; it takes the cached predictions and the lattice
instance spans as inputs.
