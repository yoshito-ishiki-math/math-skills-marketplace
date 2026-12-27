---
name: audit-mathematical-proof
description: Check the mathematical validity of a proof in English or Japanese. Use for requests to reconstruct an argument, find a logical gap or verify hypotheses and dependencies. Treat copyediting, translation fidelity and formalization separately.
---

# Audit a mathematical proof

Fix the exact statement and the results available to prove it. For a check alone, leave the manuscript, records and existing verdicts untouched. Reserve independent review for explicit delegation.

## Determine the scope

- Identify the version and locations of the statement and proof. Read definitions and standing assumptions at the start of the section. For an isolated excerpt give conditional conclusions when missing context matters. For a whole paper list all target claims and identify anything unread.
- In a math research harness follow `AGENTS.md` and `docs/PROOF-AUDIT.md` where present. For a readiness decision consult the review records protocol. Preserve the status of each dependency.
- Use the writing checker for exposition, `audit-math-citations` for source applications and `audit-math-translation` for fidelity when available. Share the underlying evidence and keep the judgments separate.

## Reconstruct the proof

1. Recover domains, quantifier order, allowed dependencies, hypotheses and conclusions. Decide which witnesses must work simultaneously. Work backward from each conclusion and then check each inference in proof order.
2. At each essential step name the objects available, the operation performed and the hypotheses or lemma that justify it. Trace dependencies for circularity. Flag missing evidence for editions or assumptions of cited results. State where the proof relies on an unproved lemma, a finite experiment or an analogy.
3. Check well-definedness and codomains, independence of representatives, the topology and estimates for limits, and attainment when an infimum becomes a minimum. Test empty or degenerate cases, endpoints, initial terms and infinite sums where relevant.
4. Reconstruct omitted steps. Give the justification or locate the first unsupported inference and the later claims that use it. A failed proof leaves the claim open unless other evidence resolves it. A counterexample must satisfy every assumption and violate the conclusion.
5. Repair only on request. Preserve the original finding and recheck the statement, proof and downstream uses. Explicitly identify any stronger hypotheses or weaker conclusions.

For example, positive radii chosen separately at each point may have infimum zero. The choices `1/(n+1)` for nonnegative integers illustrate the failed inference. Check whether the actual hypotheses allow another choice that works uniformly.

## Report

Lead with consequential problems. For each claim give the version, location, verdict, decisive argument, remaining dependencies and impact. Explain the key step even when the proof works. Mark incomplete coverage as unassessed.

| Verdict | Evidence |
|---|---|
| `pass` | Every conclusion follows under the stated assumptions. |
| `pass with editorial changes` | The missing reasoning can be supplied and the exposition needs revision. |
| `gap identified` | A specific inference lacks support. |
| `dependency unresolved` | A required external result or lemma remains unverified. |
| `statement needs revision` | The assumptions or conclusion proved differ from the statement. |
| `refuted` | A verified counterexample satisfies every assumption. |

Use the host's vocabulary for existing records. Preserve previous review hashes. Author confirmation, novelty, formal verification and a successful build require separate evidence.
