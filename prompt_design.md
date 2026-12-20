# Prompt Design (structural description)

The verbatim prompt texts are part of a deployed production pipeline and cannot be
shared. This document describes their structure precisely enough to understand the
design and to reimplement an equivalent configuration.

## 1. Planner prompt (question → query plan)

- **Role**: a planning assistant that parses a question into a structured plan.
- **Sections** (in order):
  1. Role definition (one sentence).
  2. Available operator inventory with one-line semantics: `meet` (multi-hop chain
     from a seed entity), `compare` (ordered comparison over multiple entities),
     `boolean` (yes/no over multiple entities), `pick` (select from an explicit
     candidate list).
  3. Output schema constraint: the plan MUST be a single JSON object with fields
     `qtype`, `seed`, `chain` (ordered relation list), `entities` (for
     compare/boolean/pick), `pick` (criterion), `bool`.
  4. Few-shot examples: worked question→plan pairs covering each operator
     (count withheld with the verbatim text; the plans in `plans/` are real outputs
     of this prompt).
- **Decoding at production**: temperature 0.0, fixed seed; parse failures are logged
  and surfaced, never silently retried into a different plan.
- **Operator-to-executor correspondence**: the four plan `qtype` values (`meet`,
  `compare`, `boolean`, `pick`) map to lattice meet chains, ordered/boolean comparisons
  and candidate selection; abstention is an execution-layer outcome of these operators
  (unresolved seed, empty meet result, or unresolved/conflicting comparison operand),
  not a separate LLM guessing step (consistent with §3 below).

## 2. Lattice-construction (extraction) prompt

- **Role**: an information-extraction assistant over a single source passage.
- **Task**: emit every factual instance as a JSON object with a `subject` dimension
  and one relation dimension, each carrying `source_text` (the verbatim span) and a
  trust label.
- **Design invariants**:
  - every emitted value must carry its source span (provenance is mandatory, not optional);
  - conflicting values are kept as separate instances (they are not resolved away —
    conflict exposure is a designed behavior, see §8.2 of the paper);
  - extraction is conservative: low-confidence candidates are marked, not dropped silently.

## 3. Answer-formulation / abstention behavior

- The answer stage consumes executor output only; it never sees the raw corpus.
- Abstention is produced by the execution layer (unresolved meet / empty result set),
  not by instructing the LLM to guess or refuse; there is no "say you don't know"
  instruction anywhere in the answer path.
