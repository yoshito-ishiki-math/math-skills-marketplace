# Mathematics paper skills

English | [日本語](README.ja.md)

This is a public derivative of [Haruhisa Enomoto's math-paper-skills](https://github.com/haruhisa-enomoto/math-paper-skills).
The original MIT license and attribution are retained. The added workflows are
portable extracts; private research records, identifying author-profile details, source corpora,
and private development history are not included. See [PUBLIC-RELEASE.md](PUBLIC-RELEASE.md).

This package includes seven skills for mathematics papers.

- `write-research-paper` drafts and revises a live LaTeX manuscript, supervises
  independent review, adjudicates findings, and carries accepted edits through
  regression and host-project validation.
- [`check-research-paper-compliance`](skills/check-research-paper-compliance/SKILL.md) checks each rule and traces repairs to affected uses in the writer’s context.
- `read-research-paper` performs an isolated continuous first reading,
  skeptical editorial review, or bounded delta regression of a frozen
  manuscript without editing it.
- `latex-paragraph-ids` supports paragraph identifiers in Kicho projects.
- [`audit-mathematical-proof`](skills/audit-mathematical-proof/SKILL.md) — Reconstruct a proof and locate unsupported inferences and dependencies.
- [`audit-math-translation`](skills/audit-math-translation/SKILL.md) — Compare Japanese and English editions in both directions, including accepted revisions.
- [`audit-math-citations`](skills/audit-math-citations/SKILL.md) — Check each use against the cited edition, theorem, assumptions and application.

The writer owns the shared mathematical-paper exposition standard. The reader
loads that standard through a sibling-relative link while remaining isolated
from the writer workflow and project state. Install the three writing and review skills together and
keep their directory layout unchanged.

Version **0.4.0** adds three specialized audits and a 24-rule checklist.
For example, ask “Use `$audit-math-citations` to check how Lemma 2 uses the cited theorem. Show where each assumption holds.” The audits leave the manuscript untouched unless you request edits. A combined request gets separate findings for each question.

Version **0.3.0** separates drafting from [rule-by-rule checks](skills/write-research-paper/references/mandatory-rules.md). Use `$check-research-paper-compliance` for a read-only check. The optional author profile remains opt-in.

Version **0.2.0** includes [six worked revisions](skills/write-research-paper/references/worked-revisions.md), a [guide to parameter-dependent constructions](skills/write-research-paper/references/parameter-dependent-constructions.md), and [selective redline acceptance and bilingual synchronization](skills/write-research-paper/references/workflow.md#bilingual-revisions-and-kicho-redlines). The [optional vocabulary builder](skills/write-research-paper/references/corpus-method.md) accepts either explicitly supplied files or a designated private profile.

## Install through the Codex marketplace

The [Yoshito Ishiki Math marketplace](https://github.com/yoshito-ishiki-math/math-skills-marketplace)
installs all seven skills together as
the **Math Paper Skills** plugin. With a Codex CLI that supports `codex plugin`, run:

```sh
codex plugin marketplace add yoshito-ishiki-math/math-skills-marketplace
codex plugin add math-paper-skills@yoshito-ishiki-math
```

Start a new chat after installation. Once the marketplace is registered, a
supported app can also install the plugin from **Yoshito Ishiki Math** in its
plugin directory. See the [marketplace guide](https://github.com/yoshito-ishiki-math/math-skills-marketplace#install)
for details. Paragraph-ID workflows use the external Kicho tools described below.

## Manual installation for supported agents

Clone this repository once at a stable path. Then link the three writing and review skill directories
into each agent's user skill directory. Codex and other hosts using the common
agent-skills location read `~/.agents/skills`:

```sh
mkdir -p "$HOME/.agents/skills"
ln -sfn /absolute/path/to/math-paper-skills/skills/write-research-paper \
  "$HOME/.agents/skills/write-research-paper"
ln -sfn /absolute/path/to/math-paper-skills/skills/check-research-paper-compliance \
  "$HOME/.agents/skills/check-research-paper-compliance"
ln -sfn /absolute/path/to/math-paper-skills/skills/read-research-paper \
  "$HOME/.agents/skills/read-research-paper"
```

Claude Code reads `~/.claude/skills`:

```sh
mkdir -p "$HOME/.claude/skills"
ln -sfn /absolute/path/to/math-paper-skills/skills/write-research-paper \
  "$HOME/.claude/skills/write-research-paper"
ln -sfn /absolute/path/to/math-paper-skills/skills/check-research-paper-compliance \
  "$HOME/.claude/skills/check-research-paper-compliance"
ln -sfn /absolute/path/to/math-paper-skills/skills/read-research-paper \
  "$HOME/.claude/skills/read-research-paper"
```

Both hosts follow symlinked skill directories. A single checkout therefore
remains the source used by every workspace and agent. For another host that
supports `SKILL.md` packages but uses a different discovery directory, create
the same three directory symlinks there; do not copy or fork the skill bodies.
Keep the three packages together because the reader loads the writer's portable
paper-writing guide by a sibling-relative link.

Invocation syntax is host-specific. In Codex, use `$write-research-paper` or
`$read-research-paper`; in Claude Code, use `/write-research-paper` or
`/read-research-paper`. A host may also select them from their descriptions.
Start a new session or use the host's skill-refresh mechanism if an update does
not appear immediately.

## Optional audits

For a manual installation, link the desired `audit-` directories under `skills/`
using the same method as above. Choose one copy for each skill name if another
package already supplies it. The [citation inventory](skills/audit-math-citations/scripts/citation_inventory.py)
and [edition comparison](skills/audit-math-translation/scripts/compare_editions.py)
use the Python 3.10+ standard library. Check each reported candidate in the
source. Equal counts alone cannot establish a correct translation or citation.

Run `python3 -B -m unittest discover -s tests` from this checkout for synthetic
examples covering both tools, the checklist, skill links and the corpus tools.

## Optional paragraph IDs and private corpus tools

This distribution also includes `skills/latex-paragraph-ids`. Link that directory
alongside the writing and review skills when using paragraph IDs. It records editing and
submission conventions and routes to [Kicho](https://github.com/yoshito-ishiki-math/kicho),
which owns the LaTeX package, ID tools, and submission cleanup. No package or
runtime helper is bundled in this skill. Use `kicho help paraids` and
`kicho paraids install --root <paper>` with a Kicho checkout that provides the
command. Existing manuscript IDs and local package copies remain unchanged
until an explicit edit or upgrade.

The writer includes optional corpus tools with explicit private input paths.
See its `references/corpus-method.md`. No private profile, corpus data, or
source quotations are installed. Configure author preferences in the host
project's private profile rather than editing this public package.

## Optional author-style example

[Example author-style profile](examples/author-style.md) contains concrete
preferences for prose, proof exposition, notation, citations, hyperlinks, and
TeX source layout, adapted from a working profile with identifying details
removed. It is illustrative and is **not applied automatically**. Copy and adapt
the desired rules into your private shared profile, then designate that profile
in your host project. The skill's neutral configuration guide remains the default.

## Update

### Marketplace installation

```sh
codex plugin marketplace upgrade yoshito-ishiki-math
codex plugin add math-paper-skills@yoshito-ishiki-math
```

Marketplace versions are snapshots of a published source commit. They do not
automatically follow changes in this repository. Start a new chat after updating.

### Manual installation

Pull this repository at its canonical checkout. All user-level symlinks then
resolve to the updated files. Tag a known-good revision before manuscript work
that needs a reproducible skill version.

## Host-project boundary

These skills contain the portable exposition, workflow, review, and template
resources. A host project may add local authorship rules, manuscript state,
compilation gates, vocabulary diagnostics, and publication conventions through
its own instructions or paper-writing overlay.

For [the public research harness](https://github.com/yoshito-ishiki-math/math-research-harness-public), see its [writer check instructions](https://github.com/yoshito-ishiki-math/math-research-harness-public/blob/main/docs/WRITING-COMPLIANCE.md). You can also use the checklist without the harness.

The writer loads these guides when the requested work needs them:

| Guide | When it applies |
| --- | --- |
| [Manuscript provenance](skills/write-research-paper/references/manuscript-provenance.md) | Imported results, claim maps, source identity, or protected revisions |
| [Mathematical figures](skills/write-research-paper/references/mathematical-figures.md) | Authorized diagram edits and checks of the affected artifact |
| [Local conventions](skills/write-research-paper/references/manuscript-local-conventions.md) | Resolving a manuscript-specific choice against shared defaults |

The local-conventions guide contains general reconciliation rules. Actual
manuscript identities, local notation inventories, and individual proof
decisions stay in the host's private records. These guides do not initiate
independent review, proof audits, migrations, or publication.

## Layout

```text
skills/
├── audit-mathematical-proof/
├── audit-math-translation/
├── audit-math-citations/
├── check-research-paper-compliance/
│   ├── SKILL.md
│   └── agents/
├── latex-paragraph-ids/
├── read-research-paper/
│   ├── SKILL.md
│   ├── agents/
│   └── references/
└── write-research-paper/
    ├── SKILL.md
    ├── agents/
    ├── assets/
    └── references/
```

## License

MIT. See [LICENSE](LICENSE).
