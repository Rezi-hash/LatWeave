# X2: lattice-side faithfulness audit (gSL5 W3)

Reviewer concern: the lattice is built by an LLM, so the lattice itself may contain hallucinations.
This audit does not look at answers; it checks **every fact stored in the lattice** against the
Wikipedia paragraph the instance designates as its source. It is fully deterministic (zero LLM calls).

## What is audited

- Object: all **1,203,786 extracted instances** in the 2Wiki lattice, covering every
  conclusion value and every predicate `source_text`.
- Reference: a global title -> paragraph index built from the full 2Wiki corpus
  (train contexts + dev paragraphs), the same Wikipedia text regardless of which question
  an instance came from.
- Criterion (four deterministic tiers, same ruler for every instance):
  - **T1** strict verbatim occurrence in the designated paragraph;
  - **T2** occurrence after compact normalization (NFKC, lowercase, alphanumerics only);
  - **T3** component-level (all words and numbers present, order-insensitive);
  - **MISS** none of the three — the fact is not found in its designated source.

## Headline results

- **95.9%** of conclusion values are supported in their designated source paragraphs
  (T1+T2+T3 = 1,105,945 of 1,153,402; MISS = 47,457, i.e. 4.1%).
- Per-dimension MISS rate varies (e.g. `country of citizenship` 12.8% vs `date of birth` ~0%),
  so unsupported content is **localized by dimension**, not diffusely spread.
- Predicate `source_text` strings: 95.0% supported (MISS 5.0%).

## What happens to the unsupported residue (the flags)

Unsupported (MISS) content is not silently executed:

1. **Build-time extraction audit** (deterministic rules with three severities): every extraction
   batch is checked. `error`-level findings (e.g. time contradictions, value-level evidence
   re-verification failures) block the batch pending human disposition; `warn`-level findings
   above a 30% ratio trigger human-in-the-loop approval before the instances enter the lattice.
2. **Query-time trust gating**: instances carry a trust mark; values whose support is not
   `confirmed` are treated as low-confidence by the query engine. When support is insufficient
   the engine **abstains** (empty result with `explanation.abstained=True`) instead of returning
   a low-trust value — which is exactly the abstention behavior reported in the main tables.

So the 4.1% residue is flagged at extraction, gated at query time, and localized by dimension
for cleanup — it does not flow into answers unchecked.

## Caveats (same as in the response)

- The audit bounds **fabrication** (facts absent from their source), not semantic correctness.
- Verbatim-traceability uses the instance's designated source paragraph; paragraphs resolved
  via the question evidence-pack fallback (32,040 instances) are reported separately.
- Meet-failure boundary (paper main text and robustness probes): on 784 unresolved 2Wiki
  dev compositional questions, a lattice-level probe attributes 782/784 (99.7%) to
  extraction-coverage misses and 0 to meet-execution failures (96.3% relational).

## Reproduction

The audit is zero-LLM and deterministic (~3 min on one CPU). Inputs: the 2Wiki lattice
instances and the 2Wiki train/dev paragraph corpora. Output: tier counts/rates overall and per
dimension — the summary behind the numbers above.
