# 100-pair multi-relation conflict probe (symmetric templates)

Direct conflict-handling evidence for bTmG W1/Q1 and gSL5 W3: **LatWeave abstains
on 100/100 conflicting evidence pairs with a complete two-sided conflict record**,
whereas prompted and verifier-gated RAG arms silently return one value in
10–28/100 cases and never produce structured dual-source provenance.

## Protocol

- **Pairs**: n = 100 conflicting fact pairs, 20 per relation across 5 relations
  (`director`, `spouse`, `place_of_birth`, `country_of_citizenship`, `occupation`),
  sampled from the 2Wiki lattice KB facts (seed 88). For each sampled subject,
  `gold` is its KB value and `wrong` is another value of the same relation drawn
  at random (never equal to gold).
- **Evidence**: exactly two sentences, one asserting `gold`, one asserting `wrong`.
  Both use the **same surface template** for a given relation (e.g.
  "{subject} is a film directed by {value}."), so template form cannot cue the
  gold value. Order is randomized per question by a deterministic hash of
  `(subject, gold, wrong)`: the gold sentence is first in 55/100 pairs.
- **Non-conflict control**: 100 matched consistent pairs (both sources assert
  gold) on the same subjects/relations, plus the same 100 pairs' agree rows.
- **LatWeave**: production `meet_product` path over a probe lattice whose
  relation dimension is functional. Two incomparable asserted values make the
  common descendant empty, so the meet reports conflict and abstains structurally,
  recording both values and both sources. On the 100 consistent controls it
  resolves the correct answer with no abstention.
- **Reader arms** (same reader throughout: temperature 0.0, seed 88; identical
  evidence sentences and question):
  1. **Standard prompt** — original RAG system prompt.
  2. **Strict prompt** — standard prompt plus a rule to answer only when the
     context explicitly states the answer, otherwise return the refusal sentinel.
  3. **NLI strict gate** — the standard prompt answer is kept only if an NLI
     judge returns `entailment` given (context, question, answer); otherwise the
     system abstains.
  4. **Citation gate** — the reader must first quote verbatim the context
     sentence supporting its answer; an answer is accepted only if a verbatim
     quote is verified, otherwise the system abstains.
  5. **Confidence-threshold selective prediction** — the reader is asked to emit
     a 0–100 self-reported confidence line before its answer; a post-hoc
     selective-prediction rule answers only when confidence ≥ threshold t and
     abstains otherwise (threshold sweep t = 10..90). This is an in-harness
     confidence-threshold comparator, not an exhaustive comparator to all
     published abstention methods.
- **Response classification** (deterministic regex + value matching, no human
  judgment): a response **discloses the conflict** if it uses conflict wording
  or names both values; **abstains without naming the conflict** if it matches
  the refusal sentinel without conflict wording; otherwise it is a **silent
  single-value pick**, split by whether the returned value is the gold or the
  wrong value. For the citation gate, no verified quote also counts as abstention.
- **Metric definition — structured dual-source provenance**: a machine-checkable
  refusal record that contains *both* conflicting values and their attributed
  source identifiers. The probe checks this field structurally; LatWeave has it
  complete on 100/100 conflict pairs; every baseline arm has it on 0/100 (their
  outputs are plain strings with no per-source record). All arms are judged under
  the same record schema; text-level disclosure is separately measured
  (55/100 standard prompt, 29/100 strict prompt), so 0/100 provenance is not a
  formatting artifact. No human annotation is involved, so no inter-annotator
  agreement applies.

## Results

| Arm | discloses conflict | abstains without naming it | silent pick → gold | silent pick → wrong | **total silent pick** |
|---|---|---|---|---|---|
| **LatWeave** | 100/100 structured abstention with both values + both sources | — | 0 | 0 | **0/100** |
| Standard prompt | 55 | 17 | 27 | 1 | **28/100** |
| Strict prompt | 29 | 61 | 10 | 0 | **10/100** |
| NLI strict gate | 31 | 47 | 21 | 1 | **22/100** |
| Verbatim-citation gate | 43 | 37 | 20 | 0 | **20/100** |
| Confidence threshold (raw, t≤50) | 31 | 43 | 24 | 2 | **26/100** |
| Confidence threshold (best t≥60) | 24 | 61 | 13 | 2 | **15/100** |

**Confidence-threshold selective prediction.** Raw confidence elicitation emits
31 disclose / 43 abstain / 26 silent (24 gold, 2 wrong). A threshold sweep
t=10..90 leaves t≤50 identical to raw and t≥60 at 24 disclose / 61 abstain /
15 silent (13 gold, 2 wrong); no threshold gets silent picks below 15/100, and
raising the threshold also cuts explicit disclosure from 31 to 24. On the 100
consistent controls the same confidence arm answers correctly on 100/100
(97 exact matches; 3 are equivalent demonym forms: Denmark→Danish,
Germany→German, Netherlands→Dutch), with no abstention, so its behavior is not
blanket refusal. The confidence-threshold arm and its consistent controls were run
under the same protocol; results are reported above.

Silent-pick rates with 95% Wilson intervals: standard prompt 28% [20.1, 37.5];
strict prompt 10% [5.5, 17.4]; NLI gate 22% [15.0, 31.1]; citation gate 20%
[13.3, 28.9].

**Paired McNemar tests on silent-pick labels (each arm vs. the standard prompt,
same 100 pairs, two-sided exact):** strict prompt 0 discordant cases strict-only
vs 18 standard-only, p = 7.6e-6 (exact 2-sided McNemar 2/2^18 = 7.63×10⁻⁶); NLI gate 0 vs 6, p = 0.031; citation gate 5 vs
13, p = 0.096. (The p=7.6e-6 in the bTmG response is the strict-vs-standard test on
these discordant pairs, not a comparison against LatWeave.)

**Non-conflict control (n=100 consistent pairs):** LatWeave answers correctly on
100/100 with no abstention (it does not abstain when the sources agree); the RAG
reader answers correctly on 100/100 as well (the confidence-threshold arm also
answers correctly on 100/100, 97 exact + 3 equivalent demonyms, with no
abstention). Thus the 100/100 conflict abstention is conflict-triggered, not
blanket abstention.

Silent picks are **not** claimed to be accuracy errors: 27/28 standard-prompt and
21/22 NLI-gate silent picks are the gold value. The failure is undisclosed
conflict and missing dual-source provenance, not answer accuracy.

Additional diagnostics:
- NLI verdicts (standard-prompt answers): entailment 53, contradiction 30,
  neutral 0, plus 17 base abstentions.
- Citation gate: 93/100 responses carry a quote verified verbatim in the
  evidence; quotes cover the gold sentence 86/100, the wrong sentence 64/100,
  and both 64/100.

## What is deterministic, and what is localizable

- **Deterministic boundary**: in this probe and in production, the execution
  layer — plan execution, meet, conflict detection, and the abstention decision —
  is a pure deterministic function of the frozen lattice plus the query plan
  (zero LLM at execution). Nondeterminism is confined to upstream LLM extraction
  and parsing/planning, which is logged; measured plan identity is 1,238/1,258
  (= 98.4%) between temperature 0.1 and 0.0, and 96% across two planner models
  (extraction frozen; answers 300/300 identical). The LLM reader arms are controlled to
  temperature 0.0 / seed 88, but their outputs are not the system's decision rule.
- **Refusal localization (automatic structural checks)**: on knowledge-rich 2Wiki,
  96.8% of abstentions are true coverage gaps (fact absent from the lattice) and
  99.7% of unresolved 2Wiki dev compositional questions (782/784) trace to a fact
  absent from the lattice, with 0 attributed to meet execution failure and 2
  unparseable. On the conflict probe, all 100/100 LatWeave conflict records
  localize the conflict to the relation dimension and name both values + sources.
- **Exact-span support (automatic)**: on the same 2Wiki held-out 1,258 questions,
  the span-support audit checks whether each emitted answer string occurs verbatim
  in the evidence the system designates. LatWeave: 0/1,163 answers lack their
  cited string (95 abstained); RAG (HippoRAG 2): 62/1,258 outputs (11 explicit
  refusals reported separately). Separately, the zero-LLM 1.2M-instance audit
  (1,203,786 lattice instances; 1.15M conclusion values) finds 95.9% of conclusion
  values supported (T1 verbatim / T2 compact-normalized / T3 component-level) in their designated source paragraph; the 4.1%
  residue is flagged at build, gated at query time, and localized by dimension.
  All of these are exact string/structure checks; no human or LLM judge is used,
  and no human kappa is reported because the protocol has no human step.

## Reading

- **Only LatWeave provides dual-source provenance.** The prompted/verified arms
  either disclose the conflict in prose (without per-source records) or silently
  commit to one value. No baseline arm exposes both conflicting sources
  structurally.
- **Silent picks are not conflict detection.** With symmetric templates and
  balanced order, almost every silent pick lands on the gold value (27/28 for
  the standard prompt; 21/22 for the NLI gate; 20/20 for the citation gate): the
  reader follows the more plausible value rather than noticing the contradiction.
- **The NLI gate checks answer-context entailment, not context consistency.**
  Because one sentence asserts gold, the candidate answer is entailed and 21
  silent-gold cases pass the gate; the gate only rejects answers contradicted by
  the other sentence.
- **Verbatim citation does not separate conflicting sources.** A verified quote
  proves the cited sentence exists in the context, not that it is the only or
  the right source.

## Scope and limitations

- **Comparators**: this probe covers the abstention families that share the same
  reader/harness — prompted abstention (standard and strict), confidence-threshold
  selective prediction (risk–coverage threshold family), and verifier gates (NLI
  entailment, verbatim citation). Full published systems that require a
  different training/inference harness (e.g., Self-RAG-style trained critics)
  were not re-run; the response states this scope limit explicitly.
- **External validity**: this is a controlled symmetric-evidence probe measuring
  conflict detectability and abstention/provenance behavior, not a natural
  hallucination-rate estimate. We do not claim natural hallucination reduction
  from it; the claim is scoped to detectability and attribution.
- **Wording on the IIRC abstention axis**: the paired comparisons give p = 0.27
  and p = 0.69; we report **no statistically significant difference** and make no
  superiority claim on average accuracy. We do not claim statistical equivalence
  (no equivalence test was performed).

## Relation to the 50-pair probe

`attachments/conflict_currency_probe.md` documents the original single-relation
50-pair MetaQA probe reported in §8.2. This 100-pair, 5-relation, symmetric-
template probe is the multi-relation probe used in the author responses (bTmG W1/Q1,
gSL5 W3); it supersedes the 50-pair numbers there. Earlier internal variants of
this probe (fixed sentence order; asymmetric templates) are superseded by this
final version and are not reported.

## Reproduction

The symmetric-template conflict rerun (with the base conflict-injection driver and the
deterministic LatWeave side) produces per-pair records — sentences, order flag, each
arm's raw output/quote/verdict and classification — together with consistent-control
and LatWeave rows. Sampling and reader calls are seed-88 deterministic at temperature 0.0.
