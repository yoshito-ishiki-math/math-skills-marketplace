# Mathematical figures and artifact checks

Use this guide for an authorized figure or diagram edit and for concrete
visual questions caused by that edit. A figure explains the construction; it
does not supply an unstated hypothesis or establish a theorem.

## State what the drawing represents

When asked to draw a space, let the reader locate a point in it and trace the
relation used in the text. In the [tree and boundary example](worked-revisions.md#draw-the-tree-and-its-boundary),
the reader can follow the finite prefixes of one branch and identify its
boundary point. When the author supplies a sketch, also compare the order and
placement of panels in the rendered figure.

Identify the corresponding passage, objects, and mathematical role before
drawing. Prefer editable vector source, such as TikZ or SVG, when appropriate
for a mathematical schematic. Keep the source with the manuscript under its
existing convention and retain a passage-to-figure mapping when several
figures or imported constructions need tracking. A separate source table is
useful for that case, not mandatory for every diagram.

Label every relevant map with its source, target, and meaning. Check that
commutativity, factorization, or an asserted inclusion agrees with the text.
If an illustration is schematic, explain the specific convention needed to
avoid a false inference. A rectangle used to arrange factors must not imply
that a zero-dimensional factor is an interval or that the product carries
extra Euclidean geometry.

Distinguish a cover by closures from actual containment, a finite sample from
an infinite family or sum, and completeness of a function space from a property
of its metric image. Show choices, dependencies, and logical order as stated
in the proof. A plausible drawing cannot repair a missing mathematical step.

For a family of measures supported on different fibers of a projection $p$, label the base point and its fiber. Indicate the reference measure when vertical height represents a density.

In paired diagrams, keep common axes, labels and projections aligned. Explain what additional data the second panel introduces. For a one-point fiber the only probability measure on that fiber is its unit point mass.

Draw choices in the order in which the proof makes them. Distinguish a fixed limiting object from its approximations. An arrow labelled as an isometry needs a domain, a codomain and the corresponding metrics.

## Respect the requested edit boundary

When only illustrations are authorized, preserve theorem statements, proofs,
and evidence statuses. Compare protected source hashes and content diffs rather
than inferring preservation from an unchanged-looking PDF. Follow
[protected-revision checks](manuscript-provenance.md) for the actual locks.

Deleting several figures changes the printed numbers of those that follow. Identify the figures by caption and label in the revision the author used, then update references in the text and any figure list. If the proof still uses an equation illustrated by a deleted figure, direct the reader to the equation.

If a theorem environment changes type during an authorized structural edit,
retain its stable labels and paragraph identity, preserve numbering where
required, and check generated reference names in both TeX and the PDF.
Do not confuse an environment rename with a new theorem identity.

## Inspect the affected artifact

Compile with the project's supported workflow. Inspect the affected pages for
readable labels, clipping, arrow endpoints, collisions, and placement relative
to the explanation. If a float moves across a section boundary, check the new
context as well. Preserve an owner-fixed figure location.

Use PDF text comparison, replacement-character checks, or page-bound checks
when they help diagnose the change. A text comparison does not inspect arrow
geometry or figure layout. Render only relevant pages when a visual check is
needed; do not turn every prose edit into a full image audit.

For a tagged manuscript whose ID display changes, check that the body area and
the affected figure layout remain as intended. Preserve the publication
convention for removing display tags without changing the body or paragraph
boundaries. Do not add page breaks or spacing merely to polish pagination;
repair a concrete readability, clipping, or misplaced-figure problem within
the existing typesetting conventions.
