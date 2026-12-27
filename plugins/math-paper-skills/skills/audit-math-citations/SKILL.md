---
name: audit-math-citations
description: Audit mathematical citations and theorem applications in papers, lecture notes or articles. Use to match sources, check hypotheses and verify particular uses. Treat literature discovery, bibliography formatting and whole-proof review separately.
---

# Audit mathematical citations

## Establish coverage

Fix the manuscript version, body, appendices, bibliography and requested scope. For a check alone preserve the text, PDFs, shared libraries and records. A complete audit includes repeated uses, attributions in prose, notes, titles, tables and figures. For a single application follow its essential dependencies.

For TeX, run the [citation inventory](scripts/citation_inventory.py) from this skill directory with the active files listed explicitly.

```sh
python3 -B scripts/citation_inventory.py --bib references.bib main.tex section.tex
```

Repeat `--bib` for additional bibliographies. Read each occurrence and its optional arguments separately. Treat locations and keys as leads. The script does not follow includes. Check custom commands, conditionals, complex multicites, aliases, inheritance and comments against sources and output. A `nocite` entry alone provides no evidence of use.

## Check four questions at each use

| Question | Evidence |
|---|---|
| Which work? | Match manuscript location and key to authors, title, year, edition and identifier. Reconcile preprint and published numbering. |
| What does the source say? | Read the actual theorem, formula or proof. Record its number, section or printed page, conclusion and quantifiers. Distinguish printed pages from PDF indices. Read the image where OCR is uncertain. |
| Do the hypotheses hold? | Match objects, maps and constants to the manuscript and locate support for each assumption. Check standing hypotheses, separation axioms, empty cases, finiteness, relative topologies, normalizations and endpoints. |
| Does the conclusion apply? | Derive the needed consequence. Check direction, extra steps, attribution, and the distinction between theorem and corollary. Preserve the necessary argument when shortening a proof. |

Mark each answer verified, mismatched, unresolved or inapplicable with a reason. Background citations may have no hypotheses to check. If the original is unavailable, identify precisely what the metadata or secondary source supports. Look for edition changes before diagnosing a numbering error.

## Sources and findings

- Prefer the project catalogue and available originals. Consult publisher or author copies as needed. Respect access and storage instructions. Keep private paths out of public text. In a research harness use `docs/LITERATURE.md` and `templates/SOURCE-CHECK.md` where available.
- Report important issues first, with locations, source, the four decisions and impact. Distinguish missing originals, edition conflicts and unsupported hypotheses. For full coverage report occurrences, distinct works and unresolved uses.
- For authorized repairs apply the writing conventions and recheck other uses, bibliography numbering and links. Use `audit-mathematical-proof` for proof validity when requested. Preserve research, independent-review and owner-confirmation statuses.
