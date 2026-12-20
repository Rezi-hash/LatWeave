# E8: Generation-side multi-candidate stress test (gSL5 W1)

Setup: stratified 300-question sample from the 2Wiki held-out split (seed 88).
Retrieval fixed to the strongest local configuration: MiniLM top-30 recall →
bge-reranker-base cross-encoder → top-5. Scorer identical to the paper's.

| Arm | Caliber | Result |
|---|---|---|
| Single greedy decode (T=0) | strict single-answer EM | 0.423 |
| 5 samples (T=0.7), any-of-5 | generous hit rate (not strict EM) | 0.460 |
| 5 samples, self-consistency vote | strict EM of the voted answer | 0.407 |
| One-pass list generation (≤5 candidates) | any-of-list | 0.453 (avg 1.17 candidates) |
| Oracle set-union of the 5 samples | upper bound, not deployable | 0.460 |
| LatWeave (same 300 questions) | committed single answer, protocol EM | 0.830 (249/300) |
| LatWeave (same 300 questions) | committed single answer, official SQuAD EM | 0.7567 (227/300) |
| LatWeave (same 300 questions) | answer-set EM, paper Table 1 gold-in-set caliber (`aset_em_paper`) | 0.873 (262/300) |
| LatWeave (same 300 questions) | cached run `em` column (differs on 1/300 question from `aset_em_paper`) | 0.870 (261/300) |

Here strict single-answer EM = protocol EM on the committed answer string (paper Table 1 strict-row scorer).

Reference arm (standard MiniLM top-5 retrieval, without the BGE reranker; this is the
same reference arm reused as the RAG control in `e3_consistency.md`): single 0.310 →
any-of-5 0.350; voting 0.300 (the reranked top-5 rows in the table above are a stronger
retrieval pool than this reference arm). Latency: ≈7.5s per question for 5-sample
decoding (5 LLM calls) vs 1.42s mean for LatWeave's zero-LLM executor replay with frozen
plans (`lat_ms` in the sample300 file; median 0.358s, 3 rows take 79–97s — note this
compares executor replay against LLM decoding and excludes online LLM planning for
LatWeave, so responses explicitly call it `cached-plan replay`).

Caliber note: all columns are in
`per_question_outputs/perq_2wiki_holdout_sample300.jsonl` on the same 300 questions:
`protocol_em` = committed single answer, protocol scorer (0.830 = 249/300; full held-out
0.827); `official_em` = committed single answer, official SQuAD scorer (0.7567 = 227/300;
full held-out 0.7536, Table 5 prints 0.754); `aset_em_paper` = paper Table 1 gold-in-set
answer-set caliber (0.873 = 262/300 here; full held-out 0.866 = 1,090/1,258). The cached
`em`/`f1` fields from the run output give `em` mean 0.870 (261/300; full held-out 0.8649),
differing from `aset_em_paper` on exactly 1 of these 300 questions (and 2 of 1,258 overall).
Responses quoting 0.870 quote the cached `em` field; neither is a different retrieval pool.

Diversity note: on 255/300 questions the five samples are byte-identical
(mean 1.20 distinct), so any-of numbers are a jitter union — conservative,
not generous. Beam search is covered separately in X1/X1b.
