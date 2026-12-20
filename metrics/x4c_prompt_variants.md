# X4c: K = 3 prompt variants per arm, and the strongest-of-K ceiling (2Wiki, n = 400 stratified)

Purpose: answer "was the baseline written weak / was the prompt tuned?" without
resting on a single prompt choice. Four arms, same execution engines, same
scorers (official SQuAD + protocol), temperature 0, seed 88, empties wrong, no
abstention.

- **Question set**: 400 questions, 100 per 2Wiki type (compositional, comparison,
  bridge_comparison, inference). The type mix differs from the full 1,258-table
  (25% vs 41.7% compositional), so numbers here are internally comparable only.
- **v1** frozen X4 prompt (reused verbatim, no re-sampling).
- **v2** two rounds: the model lists dimension keywords, the system resolves them
  against the same dimension list (343/400 resolved) and injects up to 24 names.
- **v3** one round: hop-by-hop decomposition, the three real pitfalls of this
  store, few-shot example from a fictional company domain.
- **LatWeave** on the same 400 questions: 0.8525 protocol / 0.7925 official,
  21 abstentions (5.25%).

## Single prompts (official / protocol EM)

| Arm | v1 | v2 | v3 |
|---|---|---|---|
| Text-to-SQL | 0.445 / 0.570 | 0.1675 / 0.2775 | 0.5175 / 0.5725 |
| Program-aided | 0.670 / 0.705 | 0.3425 / 0.3625 | 0.550 / 0.565 |

No prompt is best for both arms and both calibers; v2 (dimension injection) hurts
both arms. We therefore report two ceilings instead of claiming a best prompt.

## Configurations against LatWeave (n = 400)

| Configuration | official | protocol | p vs LatWeave (off / prot) |
|---|---|---|---|
| Deployable, best single prompt per arm, union of 3 languages | 0.755 | 0.8025 | 0.067 / 0.011 |
| Strongest-of-K per arm (SQL) | 0.585 | 0.7575 | 6e-19 / 1e-06 |
| Strongest-of-K per arm (programs) | 0.7275 | 0.765 | 2e-03 / 3e-05 |
| Strongest-of-K, union of 3 languages | 0.7825 | 0.830 | 0.672 / 0.243 |

For the deployable row, one fixed prompt per language is chosen by protocol EM on this subset
(SQL v3, program v1, SPARQL v1; SQL v3 is also best on official EM, so the choice is caliber-robust):
protocol 321/400 = 0.8025 vs LatWeave 341/400 = 0.8525 (LW-only / arm-only discordant pairs 38 vs 18,
exact McNemar p = 0.010455, i.e. 0.0105 at 4 decimals and 0.011 at 3); official 302/400 = 0.755 vs
LatWeave 317/400 = 0.7925 (37 vs 22, p = 0.067445, i.e. 0.067). The two-language deployable union
without SPARQL v1 is 0.7775 protocol (311/400) and 0.730 official (292/400).

LatWeave is never behind, but against the strongest-of-K union (a per-question
oracle over 7 configurations — SQL v1–v3, program v1–v3, and SPARQL v1, since
SPARQL has only v1 — not deployable) the gap is 1.0 pp official / 2.3 pp protocol
and not significant. The rebuttal states this size explicitly.

Note on `fused.json`: its `union` field (protocol 0.82; 32 vs 19, p=0.0919) is the
two-language SQL∪program oracle (6 configurations); the three-language oracle
(7 configurations) is protocol 0.830 / official 0.7825 (28 vs 19, p=0.243 protocol;
27 vs 23, p=0.672 official), which is the row above.

Rows: `x4c_prompt_variants/perq.jsonl` holds the new v2 and v3 per-question columns (raw
query/program, answer, both calibers, status, latency); aggregates and the strongest-of-K / union
summaries are in `x4c_prompt_variants/summary.json` and `x4c_prompt_variants/fused.json` (the latter
stores LatWeave's same-400 aggregate: 341/400 protocol = 0.8525 and 317/400 official = 0.7925 under
`latweave_same_subset`). The reused v1 SQL/program per-question rows and v1 SPARQL rows are in
`metrics/x4_sqlprog/perq.jsonl` and `metrics/x4_sparql_arm/perq.jsonl`; join on `qid` (all 400 subset
qids appear in both 1,258-row files). Per-question LatWeave flags on these 400 rows are not shipped
separately; every exact McNemar p-value above can be verified directly from its reported discordant
pair counts (b, c) via two-sided exact binomial probabilities.
