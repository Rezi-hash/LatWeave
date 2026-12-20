# Baseline prompt sources (gSL5 Q1)

Baseline prompts are **cited from their original papers/repositories and not re-released here**;
verbatim text is available from the official releases:

- **HippoRAG 2** (official reproduction, 2Wiki reader): IRCoT-style one-shot reader templates in
  the official repository, `src/hipporag/prompts/templates/` (`ircot_2wikimultihopqa.py` and the
  other datasets' templates). Our official-reproduction runs use these templates unmodified.
- **IRCoT**: `github.com/dinobby/IRCot` (official prompts per dataset).
- **HopRAG**: `github.com/chengzhipanpan/HopRAG`.
- **GraphRAG**: `github.com/microsoft/graphrag`.
- **NV-Embed-v2**: embedding model (retrieval-only; no reader prompt).

Our own pipeline's prompt **design** is described structurally in `prompt_design.md`
(roles, sections, few-shot structure, output schema, decoding). Verbatim production prompts —
which the 2Wiki experiments share — are not released, as they contain non-public
operational details of the deployed pipeline.

In-house same-protocol RAG baselines (Naive/Dense RAG, FLARE-style) follow the paper's
protocol: zero-shot reader, question + retrieved passages in, one answer string out
(the single-string protocol discussed in gSL5 W1).

## Which prompts were actually used in our experiments

- **LatWeave (all datasets)**: our own planner + lattice-extraction prompts (production;
  design in `prompt_design.md`, verbatim and few-shot count not released except MetaQA 9-shot stated in paper §5.2). All lattices in the paper are built
  with these same prompts.
- **HippoRAG 2 (official reproduction)**: its own official prompts, unmodified — the public
  templates in `src/hipporag/prompts/templates/` of the official repository.
- **In-house same-protocol RAG baselines (Naive/Dense RAG, FLARE-style)**: no LLM extraction;
  a zero-shot reader consumes question + retrieved passages and commits one answer string
  (the protocol gSL5 W1 analyzes).
- **Published reference rows (GraphRAG, NV-Embed-v2, IRCoT, HopRAG, HippoRAG 2 published)**:
  **not executed by us** — reported from the papers; their prompts are in the original
  releases, cited above.
