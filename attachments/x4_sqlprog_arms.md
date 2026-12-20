# X4: Text-to-SQL, Program-Aided and Text-to-SPARQL Arms on the 2Wiki Held-Out Split (kjhW/81vi W1/Q1)

Controlled same-facts comparison requested by the reviewers: conventional query
interfaces over exactly the same extracted facts, under the same gateway model
(temperature 0.0, seed 88) and the same scorer, against LatWeave's frozen plans
+ meet executor on the same questions (n = 1,258 held-out questions; zero LLM
calls on the LatWeave side at execution time).

- **Arm A (Text-to-SQL)**: the LLM sees the schema of a SQLite database loaded with
  the identical extracted facts (same extraction, same alias-resolution keys, same
  typed date/number columns) and writes one query per question;
  the engine executes it.
- **Arm B (Program-aided)**: the LLM writes a short Python program with a helper
  `get(subject, dim)` against the same fact store; the program is interpreted.
- **Arm C (Text-to-SPARQL)**: the same two-table store projected column by column
  into RDF (1,986,632 quads): raw value `<urn:d:DIM>`, normalized value
  `<urn:dn:DIM>`, object IRI `<urn:do:DIM>`, typed date/number
  `<urn:dd:DIM>` / `<urn:dv:DIM>`; the LLM writes one SPARQL SELECT, executed by
  pyoxigraph in a separate process with a 15 s hard timeout.
- **Scoring**: official SQuAD-style EM and the paper's protocol caliber (P1–P5 + A).
  Empty results and execution failures count as wrong (strict, same as baselines).

## Results (n = 1,258)

| Arm | official EM | protocol EM | protocol F1 | execution |
|---|---|---|---|---|
| LatWeave (frozen plans + meet, zero-LLM) | **0.7536** | **0.8267** | — | deterministic (95 abstentions) |
| A: Text-to-SQL | 0.4197 | 0.6137 | 0.6420 | 1,016 ok / 213 empty / 29 abort |
| B: Program-aided | 0.6606 | 0.7067 | 0.7112 | 1,252 ok / 8 errors |
| C: Text-to-SPARQL | 0.2520 | 0.3005 | 0.3413 | 531 ok / 726 empty / 1 syntax error |
| A ∪ B (per-question oracle union) | 0.7210 | 0.7909 | — | upper bound |
| A ∪ B ∪ C (per-question oracle union) | 0.7401 | 0.8037 | — | upper bound |

Table values are shown to 4 decimals. In particular, SPARQL `protocol_em` is exactly 378/1,258 = 0.3004769 (0.30048), i.e. **0.300 at 3 decimals** (used in the responses and README) and 0.3005 at 4 decimals (summary JSON stores the pre-rounded 0.3005). LatWeave protocol EM 0.8267 = 0.827 at 3 decimals. Oracle unions are non-deployable upper bounds.

## Reading

The arms' deficit is task-local, not uniform. On the 738 date-related questions of all
types (protocol EM), the arms nearly match LatWeave: LatWeave 0.881 vs pairwise SQL∪program
union 0.865 and three-language oracle union 0.873 (on the paper's narrower 194 scalar-date
comparison subset — publication_date 105, birth_date 73, death_date 16 — LatWeave protocol EM
is 192/194 = 0.990, paper §7.4): scalar comparison is not where a lattice is needed. The gap
is where LLM-written queries systematically fail: inference (protocol EM: LatWeave 0.768 vs
three-language oracle union 0.652; SQL returns an empty result on 48/155, SPARQL on 81/155;
all 23 LatWeave-only items against the three-language union are kinship chains, Wilson 95% CI
0.86–1.0) and bridge comparisons (protocol EM: LatWeave 0.975 vs three-language oracle union
0.916; 16/21 LatWeave-only against that union are boolean same-country, CI 0.55–0.89). Failure modes are
complementary — SQL collapses to 0.071 on inference, the program arm is weakest
on compositional (0.626) and strongest on bridge chains (0.869) — yet the oracle
union over three query languages still trails LatWeave by 1.4 pp official / 2.3
pp protocol (paired 95% CI [−0.7, 3.4] / [0.3, 4.3]; exact McNemar p = 0.229 /
0.028). The union is a per-question any-arm-correct upper bound, not a deployable
system; the full CI table is in `metrics/x4_sqlprog/ci.md` (see below).

We state the significance honestly: against each single arm McNemar is decisive
(p < 10⁻¹² in both calibers), against the three-language oracle union it is
p = 0.229 (official) and p = 0.028 (protocol). Strengthening the arms with two
extra prompts per arm (n = 400 stratified) does not change the ordering: a tuned
deployable configuration (best single prompt per arm) leaves LatWeave +3.8 pp
official / +5.0 pp protocol ahead (p = 0.067 / 0.011), and a non-deployable
per-question oracle over 7 configurations (SQL v1–v3, program v1–v3, SPARQL v1) is statistically
indistinguishable from LatWeave (+1.0 pp / +2.3 pp, p = 0.672 / 0.243), while
LatWeave remains a single deployable system and the oracle is not deployable.
Details in `metrics/x4c_prompt_variants.md`.

The complementary meet→flat matching ablation on the same plans is in
`metrics/flateq_ablation.md`; together the two controls separate "matching
semantics" (native to the meet) from "interface choice" (SQL / programs / SPARQL).

Per-question rows: `metrics/x4_sqlprog/perq.jsonl` (question id, type, gold,
predicted answers, EM under both calibers, status, latency). Aggregates:
`metrics/x4_sqlprog/summary.json`. SPARQL arm: `metrics/x4_sparql_arm/`.
Prompt-variant experiment: `metrics/x4c_prompt_variants/` and
`metrics/x4c_prompt_variants.md`.
