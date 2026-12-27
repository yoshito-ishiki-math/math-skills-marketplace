---
name: audit-math-translation
description: Compare Japanese and English mathematical editions in both directions. Use to find omissions, additions, changes in meaning or missing approved revisions. For a new translation or transcription use the relevant writing workflow.
---

# Compare mathematical editions

1. Identify the designated source and target, versions, scope and decisions on revisions. If the source is unspecified, describe differences in both directions without assuming the newest version is authoritative. A check alone leaves manuscripts, PDFs, redlines and records unchanged.
2. Map passages in both directions by headings, statements and labels. Record locations in both versions and any revision IDs. Allow splits, merges, moves and intentional edition-specific text. List unmatched material on each side. For complete coverage include titles, abstracts, proofs, words in displays, footnotes, diagrams and arrows, tables, appendices, acknowledgements, funding, credits and references.
3. Compare domains, codomains, hypotheses and conclusions, quantifiers and dependencies, negation, implications, equality cases, endpoints, initial terms, notation, reasoning and references. The same formula can conceal a change from a neighborhood for each point to one common neighborhood. Check what supports a shortened proof. Inspect how each citation is used.
4. Distinguish original, revised, blended and pending text in redlines. Trace each accepted change to its target and examine changes outside the marked passages. Separate mathematical concerns about the original from errors in translation.
5. Report important differences first with paired locations, the two readings, their consequences and suggested repairs. State coverage and uncertainties. For authorized synchronization, edit only the designated side under its language rules and recheck the alignment and affected uses.

## Compare auxiliary files

Prefer any existing concordance. After checking that both builds match the current sources, run the [comparison script](scripts/compare_editions.py) from the skill directory.

```sh
python3 -B scripts/compare_editions.py --source ja/build/main.aux --target en/build/main.aux
```

Repeat each flag for split files in reading order. The script does not execute input commands. Check the order manually when a child file interrupts a parent. Inspect missing and duplicate labels, changes in number, type and order, and citation counts. Page movement alone is ignored.

For an approved Kicho manifest and a headered table with adoption IDs in column one, add `--approved manifest.json --concordance changes.tsv`. Check splits and merges for repeated IDs. Output is JSON. Use `--list` to include page and label details. Exit status 0 indicates extraction finished and 2 indicates an input error. Resolve warnings, missing files and custom notation in the actual documents. Counts alone cannot establish fidelity.
