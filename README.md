# Math Skills Marketplace

English | [日本語](README.ja.md)

A GitHub-backed Codex plugin marketplace maintained by Yoshito Ishiki.
The marketplace identifier is `yoshito-ishiki-math`.

## Install

With a Codex CLI that supports `codex plugin`, run:

```sh
codex plugin marketplace add yoshito-ishiki-math/math-skills-marketplace
codex plugin add math-paper-skills@yoshito-ishiki-math
```

Start a new chat after installation. In the desktop app, refresh or restart if
the newly added marketplace has not appeared, then select **Yoshito Ishiki Math**
in the plugin directory and install **Math Paper Skills**.

Check the installation with:

```sh
codex plugin marketplace list
codex plugin list --marketplace yoshito-ishiki-math --json
```

## Included plugin

`math-paper-skills` version **0.4.0** installs seven skills together.

| Skill | Purpose |
| --- | --- |
| `write-research-paper` | Owner-directed mathematics manuscript writing and revision |
| `check-research-paper-compliance` | Check writing rules after drafting and verify repairs at affected passages |
| `read-research-paper` | Explicitly delegated independent exposition review of a frozen manuscript |
| `latex-paragraph-ids` | Kicho-managed paragraph-ID editing and release conventions |
| `audit-mathematical-proof` | Reconstruct a proof and locate gaps or unresolved dependencies |
| `audit-math-translation` | Compare Japanese and English editions and trace accepted revisions |
| `audit-math-citations` | Verify the source, hypotheses and application at each citation |

The writing checklist has 23 shared rules and one language-specific rule. A standalone audit leaves the manuscript untouched.

The writer includes conditional guides for
[manuscript provenance](plugins/math-paper-skills/skills/write-research-paper/references/manuscript-provenance.md),
[mathematical figures](plugins/math-paper-skills/skills/write-research-paper/references/mathematical-figures.md), and
[local conventions](plugins/math-paper-skills/skills/write-research-paper/references/manuscript-local-conventions.md).
The local-conventions guide uses general examples; individual manuscript
identities, notation inventories, and owner decisions stay in private records.

The checker and reader use sibling-relative links to the writer's shared guidance.
The package preserves that layout. Exposition review does not certify proof
validity. Optional corpus tools need owner-designated input; the package does
not contain private manuscripts or a private corpus. Python 3.10 or later is
recommended for the bundled corpus helpers. Paragraph-ID workflows require
[Kicho](https://github.com/yoshito-ishiki-math/kicho) with its `paraids` command:
check `kicho help paraids`, then use `kicho paraids install --root <paper>`.
Kicho supplies the paragraph-ID package, tools, and submission cleanup; the
skill records editing conventions. See
[Kicho's paragraph-ID guide](https://github.com/yoshito-ishiki-math/kicho/blob/main/docs/paragraphids.md).

## Update

```sh
codex plugin marketplace upgrade yoshito-ishiki-math
codex plugin add math-paper-skills@yoshito-ishiki-math
```

Published marketplace releases are snapshots: they do not automatically follow
changes in the source skills repository. Check the version and provenance before
updating a reproducible manuscript workflow.

## Source and license

The bundled files come from
[yoshito-ishiki-math/math-paper-skills](https://github.com/yoshito-ishiki-math/math-paper-skills)
at commit `108d65c38cf683d64c8ae74b0abf21a7c62f9d75`.
That repository is a public derivative of
[Haruhisa Enomoto's math-paper-skills](https://github.com/haruhisa-enomoto/math-paper-skills).
Its original MIT license, attribution, and public-release notes are retained.

[UPSTREAM.json](UPSTREAM.json) records the source revision, original Git blob
identities, and SHA-256 hashes. All 51 imported files are preserved byte for byte.
The plugin manifest and icon are additions. Marketplace packaging is licensed
under the root [MIT license](LICENSE); imported files retain their
[source license](plugins/math-paper-skills/LICENSE).

This is a repository marketplace. It has not been submitted to OpenAI's public
plugin directory. See the official
[packaging guide](https://developers.openai.com/plugins/build/plugins) and
[public submission guide](https://developers.openai.com/plugins/deploy/submission).

## Validate a checkout

```sh
python3 tools/validate.py
python3 -m unittest discover -s plugins/math-paper-skills/tests -v
```

Validation covers package metadata, paths, skill references, imported file
integrity, and the source repository's synthetic helper tests. It does not
verify mathematics or certify all LaTeX classes and layouts.
