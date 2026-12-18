# AGENTS.md

## Repository Purpose

Agent skills for Kiro-style **spec-driven development** (SDD): discovery → spec
(requirements/design/tasks) → TDD implementation → validation. These skills are
**generated and modified from [gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** —
keep that attribution in mind when comparing against upstream or re-syncing.

This repo contains only skill definitions (markdown). There is no build, lint, or
test tooling; correctness means valid frontmatter, consistent cross-references,
and internally consistent instructions.

## Layout

- `skills/<skill-name>/SKILL.md` — the skill. YAML frontmatter requires `name` (must
  equal the directory name) and `description` (the trigger surface — keep it specific
  about *when* to use the skill). Some skills add `metadata.shared-rules` listing
  their `rules/` files.
- `skills/<skill-name>/rules/*.md` — shared rule/gate documents the SKILL.md instructs
  the agent to "read from this skill's directory". If you rename or move one, update
  every reference (in SKILL.md and `metadata.shared-rules`) — they are path-based.
- `skills/kiro-impl/templates/*.md` — sub-agent prompt templates (implementer /
  reviewer / debugger).
- `skills/kiro-template/templates/**` — the 16 spec and steering templates this repo
  owns (`specs/`, `steering/`, `steering-custom/`). Other skills never copy them into a
  consuming project: they resolve a relative path through `/kiro-template -t <path>`.
- Note: `kiro-steering/rules/steering-principles.md` and
  `kiro-steering-custom/rules/steering-principles.md` are duplicated copies — keep
  them in sync when editing either.

## Skill Workflow (how the skills chain)

- **Entry**: `kiro-discovery` decides the path (new spec, update existing, batch, or
  no spec) and writes `.kiro/specs/<feature>/brief.md` in the target project.
- **Spec phases**: `kiro-spec-init` → `kiro-spec-requirements` → `kiro-spec-design` →
  `kiro-spec-tasks`. Each phase is gated by approval recorded in `spec.json`
  (`phase` + `approvals` fields). `kiro-spec-quick` compresses the 4 phases into one
  run; `kiro-spec-batch` runs the full pipeline per roadmap feature with parallel
  sub-agents (`.kiro/steering/roadmap.md` defines dependency order).
- **Implementation**: `kiro-impl` (TDD, one sub-task X.Y per sub-agent iteration, per-task
  review; review mode `required|inline|off`). Failures route to `kiro-debug`.
- **Validation**: `kiro-review` (per task), `kiro-validate-design`, `kiro-validate-gap`,
  `kiro-validate-impl` (cross-task integration), `kiro-verify-completion`
  (evidence-before-claiming-done). `kiro-spec-status` reports progress.
- **Steering**: `kiro-steering` / `kiro-steering-custom` manage persistent project
  knowledge in `.kiro/steering/` (product.md, tech.md, structure.md, roadmap.md).
- **Templates**: `kiro-template` owns the 16 spec and steering templates; every skill
  resolves a relative template path through `/kiro-template -t <path>` instead of
  copying them into the consuming project.

## Target-Project Artifacts (not this repo)

Skills operate on the *consuming* project and expect these paths there:

- `.kiro/specs/<feature>/` — `spec.json`, `requirements.md`, `design.md`, `tasks.md`,
  `brief.md`
- `.kiro/steering/` — `product.md`, `tech.md`, `structure.md`, `roadmap.md`

Spec and steering templates are owned by this repo's `kiro-template` skill, not by the
consuming project: skills resolve a template relative path through
`/kiro-template -t <relative-path>` and read the absolute path it returns. If a template
cannot be resolved, the skill warns and continues with its inline fallback structure.

Do not change these paths in skills without updating every skill that references them.

## Conventions & Gotchas

- Task files use X.Y numbering (1.1, 2.3); major numbers are grouping headers, not
  execution units. Dependencies use `_Depends:_`, scope `_Boundary:_`, and
  `_Blocked:_` annotations — grep for them when editing task-related logic.
- SKILL.md bodies use `<instructions>` / `<background_information>` XML-style section
  tags in many skills; match the surrounding style rather than switching formats.
- Keep each SKILL.md self-contained: it is loaded without the other skills, so any
  needed rule must live in its own `rules/` or be referenced by explicit path.
- Editing conventions: plain markdown, valid YAML frontmatter, no frontmatter keys
  beyond those already used (`name`, `description`, `metadata.shared-rules`) unless
  the consuming harness supports them.
