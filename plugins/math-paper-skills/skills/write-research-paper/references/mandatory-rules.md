# Rules to check before drafting and at handoff

Apply each rule where its conditions hold. Preserve the scope and basis of exceptions. Consult the [writing guide](paper-writing.md) and relevant references for details.

- **scope.local** Identify the revision, authorized scope, local STYLE, overlays, applicable guidance and owner decisions. Preserve mathematical scope and correctness.
- **structure.results** Give each numbered result one independently citable conclusion and connect each additional hypothesis to that conclusion. If later arguments use a construction, include its input and formula in the statement. See [One conclusion per numbered result](paper-writing.md#one-conclusion-per-numbered-result).
- **structure.numbering** Check definitions, results, examples and equations in reading order within each numbering scheme. Keep existing `\label` keys through insertions and check the printed numbers and cross-references.
- **structure.conditions** Separate common hypotheses, individual conditions and conclusions. Match each condition code, label and reference to the intended clause.
- **structure.order** When reorganizing the paper, locate the proofs of the main results. Check section openings, purpose of preparatory lemmas and first uses.
- **structure.terms** Put each term in `\emph{...}` where it is defined, both in numbered definitions and in running prose. See [Formal definitions and constructions](paper-writing.md#formal-definitions-and-constructions).
- **proof.form** Identify the target in an explicit proof environment. Move auxiliary results needing internal section headings into lemmas and check the document’s heading conventions.
- **proof.steps** When a proof takes an intersection, restricts or composes maps, or passes to a limit, write the operation in notation where it occurs. Name its inputs and result, then explain what justifies the step and what follows. See [Writing the operation in symbols](paper-writing.md#writing-the-operation-in-symbols). Check goals, quantifiers, dependence of choices and conclusions against [approved omissions](owner-proof-decisions.md).
- **proof.referents** Identify the objects, parameters, scope, direction and justification of each inference. Read across displays to check which object has the asserted property.
- **proof.probability** Identify the probability space and the measurable map defining each random variable. Give its law as a pushforward measure and justify any independence used.
- **proof.optimization** Distinguish variables, constraints, optimal values, attainment and the role of multipliers. Check whether optimizing a sum requires simultaneous optimizers of the terms.
- **style.voice** Check transitions, terminology and prose against the [designated profile](author-style.md) and any [authorized examples](corpus-method.md). Without a profile apply the portable writing guide.
- **style.assumptions** Make the boundary between hypotheses and conclusions explicit. Identify the negated assumption in a contradiction proof. Apply vocabulary restrictions only when adopted.
- **notation.metric** Specify the metric when introducing a metric space. For families and subsequences see [local conventions](manuscript-local-conventions.md#metric-spaces-families-and-points). Read symbol–word compounds in context. When the metric needs clarification, write “an open ball for `$d$`”.
- **notation.closure** Distinguish closure from other overlines and follow the adopted operator convention.
- **notation.indices** State and keep the chosen indexing convention. For zero-based sequences use `\Z_{\ge 0}` when supported. Check initial terms and finite or positive-only ranges.
- **notation.scale** When choosing a scale tending to zero, check its domain and estimates. With zero-based indices consider `2^{-n}` in place of `1/n` where valid. Recheck recurrences and sums before any change.
- **notation.hierarchy** Trace points, sets, maps and families through their construction. Check typefaces and exceptions against the adopted notation.
- **notation.consistency** Check both directions of the symbol-to-object correspondence. Trace repeated notation to the project’s macro definitions and uses.
- **sources.citations** When shortening a proof, check earlier lemmas and designated sources for a direct result. Cite it at the statement, retain the argument needed to apply it and verify the edition, locator and hypotheses. See [Citing prior work](paper-writing.md#citing-prior-work).
- **sources.statements** Trace each external result from its use to the theorem in the cited edition. Check the bibliographic match, statement, hypotheses and application separately.
- **layout.tex** Check affected labels, links, figures, bibliography, engine, build diagnostics and output against the [profile](author-style.md) and paper settings.
- **regression.uses** Reconcile findings against the final text. Recheck affected uses of hypotheses, definitions, labels and symbols through appendices and any in-scope companion text.
- **regression.translation** For paired editions, align passages in both directions. Check omissions, additions, quantifiers, attribution and accepted changes. Separate translation errors from concerns about the original mathematics.
