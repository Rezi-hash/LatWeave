# X4: 95% CIs for the same-protocol arm comparison (kjhW/81vi W1/Q1)

Definitions. Small-sample proportions: Wilson 95% CI and exact Clopper-Pearson
95% CI. Paired differences: Δ = (b − c) / N, where b = LatWeave-only (LatWeave
correct, comparison wrong) and c = comparison-only; CI is the Wald 95% CI based
on discordant pairs; p is the two-sided exact McNemar p-value. The underlying
numerical values are in `ci.json`.

## Small-sample proportions (LatWeave-only subsets)

| Subset | k/n | point | Wilson 95% CI | Clopper-Pearson 95% CI |
|---|---|---|---|---|
| inference LatWeave-only = kinship/in-law chain | 23/23 | 1.000 | 0.857–1.000 | 0.852–1.000 |
| bridge LatWeave-only = boolean same-country | 16/21 | 0.762 | 0.549–0.894 | 0.528–0.918 |

## Three-language union vs LatWeave (full n = 1,258)

| Caliber / type | n | b | c | Δ | 95% CI | p (exact McNemar) |
|---|---|---|---|---|---|---|
| protocol / inference | 155 | 23 | 5 | +11.6pp | [5.2, 18.1] | 0.0009 |
| protocol / bridge_comparison | 275 | 21 | 5 | +5.8pp | [2.3, 9.4] | 0.0025 |
| protocol / compositional | 524 | 39 | 35 | +0.8pp | [−2.5, 4.0] | 0.73 |
| protocol / comparison | 304 | 13 | 22 | −3.0pp | [−6.8, 0.8] | 0.18 |
| protocol / ALL | 1,258 | 96 | 67 | +2.3pp | [0.3, 4.3] | 0.028 |
| official / inference | 155 | 20 | 6 | +9.0pp | [2.7, 15.3] | 0.0094 |
| official / bridge_comparison | 275 | 21 | 5 | +5.8pp | [2.3, 9.4] | 0.0025 |
| official / compositional | 524 | 43 | 47 | −0.8pp | [−4.3, 2.8] | 0.75 |
| official / comparison | 304 | 13 | 22 | −3.0pp | [−6.8, 0.8] | 0.18 |
| official / ALL | 1,258 | 97 | 80 | +1.4pp | [−0.7, 3.4] | 0.23 |

Reading: the necessity claim is task-local and the CIs show its shape —
inference and bridge CIs exclude 0 in both calibers; compositional and comparison
CIs include 0 (comparison point estimate is negative); the overall protocol CI
excludes 0 (+2.3pp, p = 0.028) while the official CI includes 0 (+1.4pp, p = 0.23). Note Δ is rounded to 1 decimal from exact (b−c)/N: official ALL is 17/1,258 = +1.351pp → +1.4pp.

## n = 400 subset (three arms × three prompts)

| Configuration | Caliber | b | c | Δ | 95% CI | p |
|---|---|---|---|---|---|---|
| Deployable union (SQL v3, Program v1, SPARQL v1) | protocol | 38 | 18 | +5.0pp | [1.4, 8.6] | 0.010 |
| Deployable union | official | 37 | 22 | +3.8pp | [0.0, 7.5] | 0.067 |
| v1-only union (no prompt selection) | protocol | 39 | 17 | +5.5pp | [1.9, 9.1] | 0.0046 |
| v1-only union | official | 40 | 21 | +4.8pp | [1.0, 8.6] | 0.020 |
| 7-configuration per-question oracle (SQL v1–v3, program v1–v3, SPARQL v1; upper bound) | protocol | 28 | 19 | +2.3pp | [−1.1, 5.6] | 0.24 |
| 7-configuration per-question oracle (SQL v1–v3, program v1–v3, SPARQL v1; upper bound) | official | 27 | 23 | +1.0pp | [−2.5, 4.5] | 0.67 |

Notes: the Wald paired CI is approximate when the number of discordant pairs is
small; the 23/23 and 16/21 rows also give the exact Clopper-Pearson interval.
Prompts were chosen on the same n = 400 subset (no separate dev split); the
v1-only union is the unselected conservative reference. The union and oracle rows
are per-question any-arm-correct upper bounds, not deployable systems.
