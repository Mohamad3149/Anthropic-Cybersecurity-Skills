# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a **content repository**, not an application. It is the largest open-source library of
cybersecurity "skills" for AI agents — 817+ structured Markdown playbooks under `skills/`, each
following the [agentskills.io](https://agentskills.io) open standard. There is no build step, no
runtime, and no application to run. The "code" is the skills themselves plus a small amount of
Python/CI tooling that validates and indexes them.

An agent consuming this repo scans skill frontmatter cheaply (~30 tokens each), then loads the full
`SKILL.md` for the few relevant skills (progressive disclosure). Every skill is cross-mapped to six
security frameworks: MITRE ATT&CK (v19.1), NIST CSF 2.0, MITRE ATLAS (v5.4), MITRE D3FEND (v1.3),
NIST AI RMF 1.0, and the MITRE Fight Fraud Framework (F3 v1.1).

> All skills are for **authorized, lawful security work only** (pentesting, research, defense,
> education). Offensive/dual-use skills carry a legal notice; preserve it when editing.

## Repository layout

- `skills/<skill-name>/` — one directory per skill. `<skill-name>` is kebab-case and must match the
  `name:` field in its `SKILL.md`. Each contains:
  - `SKILL.md` — required. YAML frontmatter + Markdown body (the playbook).
  - `references/` — optional: `standards.md` (framework/CVE/NIST mappings), `workflows.md`,
    `api-reference.md` (deep technical detail).
  - `scripts/` — optional working helper scripts.
  - `assets/` — optional filled-in templates/checklists (e.g. `template.md`).
- `index.json` — auto-generated flat catalog of all skills (do not hand-edit; see below).
- `tools/validate-skill.py` — the single source of truth for frontmatter validation.
- `mappings/` — framework coverage docs (MITRE ATT&CK, NIST CSF, OWASP).
- `docs/` — additional docs (e.g. `mitre-f3-mapping.md` explains the F3 frontmatter schema).
- `.claude-plugin/` — `plugin.json` and `marketplace.json` (this repo ships as a Claude Code plugin).
- `.github/workflows/` — CI: validation, index regen, marketplace version sync.

## Common commands

There are no build/lint/test commands in the usual sense. The relevant tooling is:

```bash
# Validate a single skill (run from repo root)
python3 tools/validate-skill.py skills/<skill-name>/

# Validate every skill (what CI runs)
python3 tools/validate-skill.py --all
```

`index.json` and the skill-count badges/descriptions in `README.md`, `marketplace.json`, and
`plugin.json` are **regenerated automatically by CI** (`.github/workflows/update-index.yml`) on push
to `main`. Do not edit `index.json` by hand or manually bump skill counts — let CI sync them, or your
change will be overwritten. If you need to preview the count locally, count directories under
`skills/` that contain a `SKILL.md` and are not `.bak`.

## SKILL.md conventions

Required frontmatter fields (enforced by `tools/validate-skill.py`):
`name`, `description`, `domain`, `subdomain`, `tags`, `version`, `author`, `license`.

Validation rules that will fail CI:
- `name` must be kebab-case (`^[a-z0-9]+(-[a-z0-9]+)*$`), ≤ 64 chars, and unique across all skills.
- `description` must be a string (not a list), ≥ 50 chars, and keyword-rich for agent discovery.
- `domain` must be exactly `cybersecurity`.
- `subdomain` must be one of the allowed values (see the `_SUBDOMAIN_ALIASES` map in
  `tools/validate-skill.py`). Aliases are accepted but the **canonical** form (first entry in each
  group) is preferred and emits a warning otherwise.
- `tags` must have at least 2 entries.

Optional framework-mapping frontmatter blocks: `mitre_attack`, `atlas_techniques`,
`d3fend_techniques`, `nist_ai_rmf`, `nist_csf`, `mitre_f3`. These are lists/objects; note the
validator only treats **column-0** keys as top-level fields, so nested mapping objects (with their
own `name:`/`id:`) won't clobber the skill's real `name`.

Markdown body — follow the section structure used across existing skills (see
`CONTRIBUTING.md` and any current `SKILL.md`): a legal notice for offensive/dual-use skills, then
`## Overview`, `## When to Use`, `## Prerequisites`, `## Workflow` (numbered steps with real,
runnable commands and decision points), `## Verification`, plus `## Key Concepts`,
`## Tools & Systems`, `## Common Scenarios`, `## Output Format` as appropriate. Skills encode real
practitioner workflows with concrete tool names and commands — not generated summaries.

## Adding or editing skills

1. Create `skills/<skill-name>/SKILL.md` with valid frontmatter (kebab-case name matching the dir).
2. Write an actionable, command-level workflow; add `references/`, `scripts/`, `assets/` as needed.
3. Run `python3 tools/validate-skill.py skills/<skill-name>/` until it passes.
4. Do **not** touch `index.json` or skill-count numbers — CI handles those.
5. Keep the legal/authorized-use notice on any offensive or dual-use skill.

The validator, the two inline scripts in `validate-skills.yml`, and `update-index.yml` all
independently parse frontmatter; keep frontmatter well-formed (standard YAML, top-level keys at
column 0) so all of them agree.

## Working in this repo

Given the scale (817+ skill dirs, 2500+ Markdown files), prefer `Glob`/`Grep` scoped to `skills/`
over broad reads. When making bulk edits across many skills, validate with `--all` before committing,
since CI runs the same check on any change under `skills/**`.
