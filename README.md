# build-person

[![skills.sh](https://skills.sh/b/kousun12/build-person)](https://skills.sh/kousun12/build-person)

An agent skill for synthesizing a dated, evidence-calibrated, explicitly partial and revisable whole-person working model from a user-authorized corpus.

The corpus can include notes, journals, messages, email, interviews, transcripts, documents, repositories, plans, creative work, media, or activity records. The skill looks beyond biography and résumé facts to recurring values, sensibilities, decision patterns, communication style, tensions, blind spots, and tacit patterns—while keeping source limitations and uncertainty visible.

## Install

```bash
npx skills add kousun12/build-person
```

List the available skill without installing it:

```bash
npx skills add kousun12/build-person --list
```

## Use

Invoke the installed skill with a corpus you are authorized to use:

```text
Use $build-person-bootstrap to synthesize a dated, evidence-calibrated,
partial and revisable whole-person working model from this corpus: <paths>.
```

By default, the skill produces one standalone Markdown document and returns its full path.

## What it emphasizes

- repeated behavior and costly choices over polished self-description;
- correct attribution across speakers, collaborators, institutions, and AI-generated material;
- confidence and scope for each consequential inference;
- contradictions, change over time, and alternative explanations;
- whole-person ambition without pretending the available corpus is complete;
- a practical operating manual and bounded reasoning-proxy charter;
- privacy, non-impersonation, and the living person's authority over the model.

The output is a purpose-shaped interpretation of bounded evidence—not a definitive identity record, diagnosis, or substitute for the person's present words and choices.

## Repository structure

- [`skills/build-person-bootstrap/SKILL.md`](skills/build-person-bootstrap/SKILL.md) — core workflow and quality bar
- [`skills/build-person-bootstrap/references/evidence-method.md`](skills/build-person-bootstrap/references/evidence-method.md) — source weighting and inference calibration
- [`skills/build-person-bootstrap/references/output-blueprint.md`](skills/build-person-bootstrap/references/output-blueprint.md) — document structure and proxy boundaries

## License

MIT
