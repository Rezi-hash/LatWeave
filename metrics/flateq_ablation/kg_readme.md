# Arm K: conventional KG + the same alias resolution (2026-12-16)

## Motivation

Arm F flattens all smart matching to exact lexical equality, giving containment EM 0.881 → 0.808
(−7.3 pp). A reviewer could object that a conventional KG/DB can also perform alias resolution,
so the ablation would demonstrate the value of **matching rules**, not of the **lattice
representation**. Arm K separates these two layers.

## Design

- **Data**: the same 2Wiki lattice instances rebuilt as a triple store `(subject, dimension,
  value)`, with 1,127,404 `(subject, dimension)` edges.
- **Matching**: reuses exactly the same entity/alias resolution as the production arm
  (parenthesis stripping, prefix/suffix handling, token-subset matching, alias matching) and the
  same relation-alias mapping, with an intermediate-hop alias fallback — i.e. "the same
  entity/alias resolution".
- **Execution**: per hop, take the union of object sets over the flat store, then collect node
  labels; no synonym-dimension union-find and no anchor conditioning.
- **Control**: the same 1,000-question tune-pool frozen plans, the same scorer (answer-set EM,
  gold ∈ labels — termed **containment** in `../flateq_ablation.md` and the README), zero LLM.
- **Excluded**: the compare operator (order semantics), so the comparison and bridge_comparison
  types are N/A for this arm.

## Results (meet-type subset, n=562)

| Type | n | Production meet (L) | Triples + same alias resolution (K) | Δ |
|---|---|---|---|---|
| compositional | 425 | 0.8118 | 0.8165 | −0.5pp |
| inference | 137 | 0.9124 | 0.9197 | −0.7pp |
| **Total** | **562** | **0.8363** | **0.8416** | **−0.53pp** |

Discordant pairs: L correct/K wrong **0**, K correct/L wrong **3**; 95% CI for Δ
[−1.14, +0.07] (includes 0).

## Multi-value structure (context, not an Arm K result)

- In the same 2Wiki lattice instance store, **25,758 of 80,655** `(subject, dimension)`
  pairs (**31.94%**) carry ≥2 values (maximum 31).
- This is a property of the stored facts, not a result of Arm K. Arm K excludes
  `compare` (so `comparison` / `bridge_comparison` are N/A), and its full-pool
  difference is driven by that exclusion; complete-set semantics is not measured by
  Arm K.

## Conclusions and wording

1. **Matching explains the entire gap**: once alias/entity resolution is supplied, the −7.3pp
   disappears. Hence "a lattice beats a flat equality join by 7.3pp" can only be stated as the
   value of **native matching semantics**, not as an advantage of the **storage layer**.
2. **The remaining representational value** is complete-set semantics and conflict exposure
   (kjhW Q2; 100/100 vs 28/100 in `attachments/conflict_probe_100.md`; as-of 50/50 in
   `attachments/conflict_currency_probe.md`), which a triple store would have to implement
   separately — that is the precise meaning of "representation-native".
3. The gain on comparison-type questions comes from **order semantics** (the compare operator)
   and is unrelated to meet; this arm excludes compare, so it does not enter that comparison and
   must not be read as "no gain on comparison questions".
4. The 3 cases where K is correct and L is wrong show that this arm is not a "weaker baseline";
   they reflect differences in alias-resolution implementation and are honestly counted in the
   discordant pairs.

## Artifacts

Per-question rows are in `kg_perq.jsonl`; aggregates are in `kg_summary.json`; the main
flat-equality ablation (Arm F) is described in `../flateq_ablation.md`. Execution is
deterministic with zero LLM calls.
