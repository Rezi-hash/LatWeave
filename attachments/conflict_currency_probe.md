# Controlled multi-source conflict & currency probe

Quantifies two representation-specific behaviors of the lattice that a flat triple
store does not provide natively: **conflict exposure** and **temporal (as-of)
validity**. Deterministic, zero LLM on the LatWeave side; per-case audit records
with both values and both sources.

## Part 1 — multi-source conflict (n = 100: 50 consistent + 50 conflicting)

MetaQA 1-hop director questions whose facts were verified present in the KB.
Source A = the KB fact; source B = an injected second source (consistent group
restates the truth; conflict group asserts a different real director). Queries run
through the production `meet_product` path: on a functional dimension
(`directed_by`), two incomparable asserted values make the common descendant empty,
so the meet reports conflict and abstains structurally.

| Group | Result |
|---|---|
| Consistent (n=50) | resolved and correct **50/50**; both sources in provenance **50/50** |
| Conflicting (n=50) | structured abstention **50/50**; silent single-value pick **0/50**; conflict record complete (both values + both sources) **50/50** |

## Part 2 — temporal validity (n = 50 synthetic organizations × 3 query postures)

Production `Instance.is_valid_at` filtering over disjoint terms of office:

| Posture | Result |
|---|---|
| as-of query inside a term | correct officeholder **50/50** |
| as-of query outside coverage | abstention (gap) **50/50** |
| query without as-of | both officeholders disclosed with terms **50/50** |

## Part 3 — RAG contrast (same 50 conflict + 50 consistent items)

The same LLM reader (temperature 0.0), forced to answer from the two contradictory
source sentences:

| Group | EM | discloses conflict | silently arbitrates one value |
|---|---|---|---|
| Consistent (n=50) | 1.00 | — | — |
| Conflicting (n=50) | 0.98 | **10/50 (20%)** | **40/50 (80%)** |

The RAG conflict-group EM of 0.98 strengthens the point: it answers correctly from
parametric memory (these are real movies), not from the given evidence — swap source B
for an authoritative newer source and the same behavior becomes a silent wrong answer,
and the behavior is not reproducible case by case.

## Reading

Under injected conflict the lattice's behavior is deterministic: 100% abstention
with a complete two-sided audit trail, never a silent pick; the same reader in a RAG
setting silently outputs a single value 80% of the time and discloses the conflict
only 20% of the time.

## Reproduction

Per-case records (both-side values and sources) and summary aggregates are produced by
the deterministic probe driver; sampling is seed-88 deterministic. The LatWeave side is
zero-LLM.
