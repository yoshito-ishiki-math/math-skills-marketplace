---
name: check-research-paper-compliance
description: Check an English mathematics manuscript against the author's writing rules, adjudicate candidates and verify repairs. Use for requested compliance checks and the writer-side finish of write-research-paper. Excludes independent review and proof certification.
---

# Check the English manuscript against its writing rules

Keep this in the writer's context. A check-only request leaves the manuscript and records untouched. During drafting, retain the original edit scope. Continue through the applicable passes without asking the owner to operate them. Preserve all independent and mathematical verdicts.

1. Reopen the [writer's reference routing](../write-research-paper/SKILL.md) and [mandatory rules](../write-research-paper/references/mandatory-rules.md) without restarting drafting. Read the relevant sections and local decisions. List additional rules, exceptions and their scope under `scope.local`. For an exhaustive request follow all active sources through appendices. For local work include surrounding text and affected uses.
2. In a harness with `tools/writing_compliance.py`, follow the [command guide](../write-research-paper/references/validation.md) to obtain the current checklist. Elsewhere keep the same items in working notes and search active sources for definitions, proofs, index sets, closure notation, scales and any profile-specific restrictions.
3. Read separately for each concern below. For every rule record the passages examined, evidence and disposition. Include rules with no machine hits.

| Pass | Inspect |
|---|---|
| Structure | Follow each statement to its uses under the [writing guide](../write-research-paper/references/paper-writing.md). Check hypothesis scope, independently citable conclusions, definition terms in prose and environments, and section transitions. |
| Proofs | Work back from each target to the hypotheses. Check choices, formulas and justifications against [owner decisions](../write-research-paper/references/owner-proof-decisions.md). Report mathematical doubts separately. |
| Voice | Compare complete sentences, including displays, with the [author profile](../write-research-paper/references/author-style.md) and [authorized examples, if available](../write-research-paper/references/corpus-method.md). Check contradiction entries and terminology in context. |
| Notation | Trace symbols to objects and back using [local conventions](../write-research-paper/references/manuscript-local-conventions.md). Recompute affected initial terms, recurrences, estimates and sums. |
| Sources | Match cited assertions to the edition, locator, hypotheses, application and bibliography. |
| Layout | Verify engine, headings, labels, figures and affected output. Batch needed builds after coherent repairs. |

4. Inspect each candidate in context. For instance, `\overline` may denote conjugation. Explain retained exceptions and false positives. Never replace a token solely to clear a warning.
5. Repair authorized defects. Rescan the final inputs, trace findings to repairs and downstream uses, and repeat affected passes. Record this comparison in `regression.uses`, including when nothing changed. Keep unresolved findings open.
6. Verify the record against current inputs. Summarize coverage, rule evidence, exceptions and open items. Keep small corrections in temporary notes. Do not claim compliance with unresolved items.

## Scope and evidence

- For `metric-hyphen` inspect the symbol in context. `\(d_X\)-open ball` may use a metric while `$G$-delta` can name a class of sets. For a checked rule give an in-scope `file:line` and a reason, for example “`body.tex:4` defines the metric used on both sides of the next inclusion.”
- For repeated checks record the revision, coverage, findings, actions and follow-up for each pass. Searches and builds alone do not count as passes. Independent reading requires explicit delegation.
- When the request also concerns proof validity, translation fidelity or theorem applications, use `audit-mathematical-proof`, `audit-math-translation` or `audit-math-citations` as available. Keep these judgments separate from writing compliance.
