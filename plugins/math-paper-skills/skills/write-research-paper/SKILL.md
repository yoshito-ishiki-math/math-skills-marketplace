---
name: write-research-paper
description: Draft or revise an owner-directed mathematics manuscript, including direct exposition review and repair. Use for manuscript writing or revision, not standalone proof audits or literature research. Independent review requires explicit delegation.
---

# Write a research paper

Complete the authorized manuscript work while preserving the owner's mathematical
scope, authorial voice, and explicit decisions. Ordinary work stays with one
writer. Review evidence, edit authority, mathematical correctness, and build
health remain separate.

Start a rule-only check with `check-research-paper-compliance`. For proof
validity, translation fidelity or source use, use `audit-mathematical-proof`,
`audit-math-translation` or `audit-math-citations` when available. Share
locations across combined requests and report each judgment separately.

## Separate drafting from compliance

1. Open [mandatory rules](references/mandatory-rules.md) first. Use the routing below to read the current sources. List the applicable rules, paper-specific decisions and target passages in working notes.
2. Establish the mathematical scope and dependencies, then draft within the authorization. The draft still needs checking.
3. After drafting, reopen this entrypoint, mandatory rules and applicable reference sections. As the same writer, run [check-research-paper-compliance](../check-research-paper-compliance/SKILL.md). Inspect structure, proofs, voice, notation, citations and typesetting separately. Complete repairs and regression in the same request. For a precise local correction, limit checks to applicable rules and affected passages.
4. In a compatible harness use the [check commands](references/validation.md). Account for coverage, evidence, exceptions and outstanding issues. A check-only request permits diagnosis alone.

## Establish scope and load the relevant guidance

Identify the manuscript, current revision, requested deliverable, edit authority,
and existing work to preserve from the conversation and local records. A review
request alone does not authorize manuscript edits. Resolve routine choices from
context; ask only when a missing owner decision materially affects the work.
Continue independent in-scope work while that decision is pending.

- Read the host instructions and the paper's current records and local overlay.
- For an exact correction read the applicable rules, surrounding text and affected uses.
- For a partial revision follow the checklist to the relevant sections of the
  [author profile](references/author-style.md) and
  [paper-writing guide](references/paper-writing.md). Trace changes in
  hypotheses, symbols or numbering to their uses.
- For a new manuscript or a full rewrite read both guides in full. Widen
  coverage when applicability is unclear. Honor explicit reading requirements
  and reuse unchanged material during drafting.
- When a passage is unclear, identify the object or inference a reader cannot
  recover. Consult the [six worked revisions](references/worked-revisions.md)
  to decide when to show a calculation, specify an application of a source,
  change the notation or figure, or update a companion manuscript.
- When a proof requires a common choice on a neighborhood, uses a common ambient
  space, or asserts continuity or semicontinuity on varying fibers, consult
  [Constructions on varying spaces](references/parameter-dependent-constructions.md).
  The same guide treats statements obscured by choices of representatives.
- Use [workflow](references/workflow.md) for scope, revision, adjudication, and
  finish decisions. For selective acceptance, an audit with pending marks, or
  synchronization from an adopted text, see [Bilingual revisions and Kicho redlines](references/workflow.md#bilingual-revisions-and-kicho-redlines).
  Read the sections for the current route; independent-review
  sections apply only to explicit delegation.
- For optional source-based wording evidence, use [corpus retrieval](references/corpus-method.md)
  only with an owner-designated private corpus. No corpus or personal wording
  choices are bundled. Historical usage does not override current directions.

- Before changing or reviewing proof detail, locate the paper's durable owner
  decisions and apply [the proof-detail policy](references/owner-proof-decisions.md).
  Preserve approved omissions and short arguments within their recorded scope.
  These records belong in private working files, never manuscript prose or
  submission artifacts, and do not certify mathematical correctness.
- For manuscripts using research claim catalogs, imported projects, source
  registers, or protected passages, read [manuscript provenance](references/manuscript-provenance.md).
  Use only the parts needed by the host and requested edit.
- For mathematical illustrations, diagrams, or changes to their placement,
  read [mathematical figures](references/mathematical-figures.md).
- When learning writing conventions from an earlier chat, match the author’s
  correction to the wording or notation adopted in the manuscript. Use
  [local conventions](references/manuscript-local-conventions.md) to determine
  where the decision applies.

For a requested challenging exposition audit, or a concrete quantifier or
logical-dependency ambiguity in an authorized review, use
[challenging audit](references/challenging-exposition-audit.md). It prioritizes
mathematical interfaces over word substitutions and preserves approved brevity.

Use the existing writing state. For a complex task lacking one,
[writing-state.md](assets/writing-state.md) is an optional starting point;
do not create duplicate or empty records for a small edit.

For paragraph-ID setup or edits addressed by an existing paragraph ID, use
Kicho's `paraids` command and the conventions in
[latex-paragraph-ids](../latex-paragraph-ids/SKILL.md). Kicho owns the package
and helper; do not install them from skill assets or maintain a second copy of
the implementation here. Preserve existing IDs during revisions and do not
introduce tags into unrelated manuscript work. For submission or publication,
use Kicho's release preparation to comment out the package, IDs, red notes,
and settings in the release copy. Inspect the package-free compiled release,
its body layout, and the absence of editorial marks.

## Choose the route

**Lightweight, default.** Read enough manuscript context for the requested scope,
draft or revise, review the affected exposition, repair accepted issues, and
finish with proportional validation. A request to check every numbered result
or every citation covers all such instances in the active manuscript and its
appendices, including those outside the example that prompted the request.
For a section-specific edit, keep to the named section. Report the review as
writer-side or single-context.

**Heavyweight, explicitly delegated.** Use the independent-review section of
[workflow](references/workflow.md) and the selected protocol in
[read-research-paper](../read-research-paper/SKILL.md). Choose continuous,
editorial, or delta review to answer the owner's question. One authorization
covers one run unless comparison or iteration was explicitly requested.
Difficulty, failure, or submission proximity does not authorize another agent.
The mode-specific direction and launcher templates define frozen inputs,
isolation, and the permitted neutral proof-detail contract. The writer reads
the complete returned report and uses [revision-batch.md](assets/revision-batch.md)
to account for its findings without changing its literal verdict.

## Finish the requested work

Carry the authorized work through necessary repairs and the host's applicable
checks. Use [validation and finish](references/workflow.md#validate-and-finish-either-mode)
for coverage and completion criteria, and [running checks](references/validation.md)
for the project's available checks. Keep evidence for the separate reading passes.
Batch builds across them.

Report the delivered scope, actual validation and its limits, any remaining
owner dependency, and the relevant working-tree state. Preserve evidence
statuses and current owner locks. Create only checkpoints required by the host
or requested by the owner. Submission packaging and publication require their
own authorization.
