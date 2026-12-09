# Rules to check before drafting and at handoff

Apply each rule where its conditions hold. Preserve the scope and basis of exceptions. Consult the [writing guide](paper-writing.md) and relevant references for details.

- **scope.local** Identify the revision, authorized scope, local STYLE, overlays, applicable guidance and owner decisions. Preserve mathematical scope and correctness.
- **structure.results** Give each numbered result one independently citable conclusion and connect each additional hypothesis to that conclusion. If later arguments use a construction, include its input and formula in the statement. See [One conclusion per numbered result](paper-writing.md#one-conclusion-per-numbered-result).
- **structure.order** When reorganizing the paper, locate the proofs of the main results. Check section openings, purpose of preparatory lemmas and first uses.
- **structure.terms** Put each term in `\emph{...}` where it is defined, both in numbered definitions and in running prose. See [Formal definitions and constructions](paper-writing.md#formal-definitions-and-constructions).
- **proof.form** Identify the target in an explicit proof environment. Move auxiliary results needing internal section headings into lemmas and check the document’s heading conventions.
- **proof.steps** When a proof takes an intersection, restricts or composes maps, or passes to a limit, write the operation in notation where it occurs. Name its inputs and result, then explain what justifies the step and what follows. See [Writing the operation in symbols](paper-writing.md#writing-the-operation-in-symbols). Check goals, quantifiers, dependence of choices and conclusions against [approved omissions](owner-proof-decisions.md).
- **style.voice** Check transitions, terminology and prose against the [designated profile](author-style.md) and any [authorized examples](corpus-method.md). Without a profile apply the portable writing guide.
- **style.assumptions** Make the boundary between hypotheses and conclusions explicit. Identify the negated assumption in a contradiction proof. Apply vocabulary restrictions only when adopted.
- **notation.metric** Specify the metric when introducing a metric space. For families and subsequences see [local conventions](manuscript-local-conventions.md#metric-spaces-families-and-points).
- **notation.closure** Distinguish closure from other overlines and follow the adopted operator convention.
- **notation.indices** State and keep the chosen indexing convention. For zero-based sequences use `\Z_{\ge 0}` when supported. Check initial terms and finite or positive-only ranges.
- **notation.scale** When choosing a scale tending to zero, check its domain and estimates. With zero-based indices consider `2^{-n}` in place of `1/n` where valid. Recheck recurrences and sums before any change.
- **notation.consistency** Check both directions of the symbol-to-object correspondence. Trace repeated notation to the project’s macro definitions and uses.
- **sources.citations** When shortening a proof, check earlier lemmas and designated sources for a direct result. Cite it at the statement, retain the argument needed to apply it and verify the edition, locator and hypotheses. See [Citing prior work](paper-writing.md#citing-prior-work).
- **layout.tex** Check affected labels, links, figures, bibliography, engine, build diagnostics and output against the [profile](author-style.md) and paper settings.
- **regression.uses** Reconcile findings against the final text. Recheck affected uses of hypotheses, definitions, labels and symbols through appendices and any in-scope companion text.
