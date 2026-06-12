# jsonschema-consistency

[![skills.sh](https://skills.sh/b/guidogl/jsonschema-consistency)](https://skills.sh/guidogl/jsonschema-consistency)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE.txt)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Specification-blue)](https://agentskills.io)
[![jsonschema](https://img.shields.io/badge/jsonschema-4.x-3776AB?logo=python&logoColor=white)](https://python-jsonschema.readthedocs.io)

An agent skill that makes generated jsonschema code consistent: one canonical, modern idiom set
instead of a mix of legacy and current APIs.

## What it does

The jsonschema package is stable, but generated code validates with the wrong draft, assumes `format` is enforced (it's opt-in), reports only the first error, and uses the deprecated RefResolver. This skill pins the canonical idioms — `validator_for`/explicit validator classes, FORMAT_CHECKER, sorted `iter_errors`, the referencing Registry — and catalogs the schema-authoring mistakes that pass silently.

## Install

**skills.sh**

```bash
npx skills add guidogl/jsonschema-consistency
```

**Claude Code plugin marketplace**

```
/plugin marketplace add guidogl/jsonschema-consistency
```

## Contents

- `SKILL.md` — the skill instructions: canonical idioms, pitfalls, version notes, workflow.
- `references/jsonschema-patterns.md` — deep reference: legacy→modern migration map and
  expanded per-topic patterns, gotchas, and code examples.

## License

Apache-2.0 — see [`LICENSE.txt`](./LICENSE.txt).
