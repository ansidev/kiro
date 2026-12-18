# kiro agent skills

Kiro-style **spec-driven development (SDD)** skills for AI coding agents: structured
discovery → approved specs (requirements / design / tasks) → TDD implementation →
validation, with persistent project "steering" knowledge.

These skills are **generated and modified from
[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** — adapted for a broader
agent-skill workflow (discovery entry point, parallel batch spec creation, evidence-based
completion verification, etc.).

This repository is created to use the skills for unsupported coding agents.

## What's here

This repository contains only skill definitions (markdown). The skills operate on the
**consuming project** — they create and manage artifacts there:

```text
<target-project>/
├── .kiro/
│   ├── specs/<feature>/          # spec.json, requirements.md, design.md, tasks.md, brief.md
│   └── steering/                 # product.md, tech.md, structure.md, roadmap.md
└── ...                           # your actual code
```

Spec and steering templates are not copied into the project. They are owned by the
`kiro-template` skill in this repo, and every skill resolves a relative template path
through `/kiro-template -t <relative-path>` before reading it.

## Skill catalog

### Workflow core

| Skill | Purpose |
|---|---|
| `kiro-discovery` | Entry point. Decides the path (new spec / update existing / batch / no spec) via structured dialogue; writes `brief.md` |
| `kiro-spec-init` | Initialize a spec: generate feature name, create `spec.json` + `requirements.md` |
| `kiro-spec-requirements` | Generate EARS-format requirements (`-y` to auto-approve) |
| `kiro-spec-design` | Technical design, with discovery mode (light/full) and a design review gate |
| `kiro-spec-tasks` | Implementation tasks with dependency (`_Depends:_`), boundary (`_Boundary:_`), and parallelization analysis |
| `kiro-impl` | TDD implementation, one sub-task per sub-agent iteration (`--review required\|inline\|off`) |
| `kiro-spec-quick` | Fast path: all four spec phases in one run |
| `kiro-spec-batch` | Create specs for every roadmap feature in parallel, by dependency wave |
| `kiro-spec-status` | Show spec progress and suggest the next phase command |
| `kiro-steering` / `kiro-steering-custom` | Create and maintain `.kiro/steering/` project knowledge |
| `kiro-template` | Resolve a spec/steering template name to its absolute path (`/kiro-template -t <relative-path>`) |

### Validation & review

| Skill | Purpose |
|---|---|
| `kiro-validate-gap` | Gap analysis between requirements and the existing codebase |
| `kiro-validate-design` | Interactive design quality review |
| `kiro-review` | Review a task implementation against specs, boundaries, and evidence |
| `kiro-debug` | Root-cause-first investigation when implementation is blocked or verification fails |
| `kiro-validate-impl` | Feature-level GO/NO-GO gate: cross-task consistency, full test suite, spec coverage |
| `kiro-verify-completion` | Verify completion/success claims with fresh evidence before accepting them |

## Typical workflow

```text
/kiro-discovery                      # decide the path, write brief.md
/kiro-spec-init <feature>            # or /kiro-spec-quick / /kiro-spec-batch
/kiro-spec-requirements <feature>
/kiro-spec-design <feature>
/kiro-spec-tasks <feature>
/kiro-impl <feature>                 # TDD, task-by-task; add task numbers for manual mode
/kiro-validate-impl <feature>        # GO/NO-GO gate
/kiro-template -t <relative-path>    # resolve a spec/steering template (used by the skills above)
```

Each spec phase is approval-gated in `spec.json`; rerunning skills is safe — completed
tasks are already checked off in `tasks.md` and committed.

## Installation

Skills are plain directories with a `SKILL.md`. Install them into your agent's skill
directory (for example `.agents/skills/`, or the skills directory of your harness) by
copying the `skills/<name>/` folders you need. Each skill is self-contained: its
`rules/` and `templates/` are referenced by relative path within the skill. Spec and
steering templates live in `skills/kiro-template/templates/`; install `kiro-template`
alongside the skills that read them.

## Development

Not planned.

## Credits

- [gotalab/cc-sdd](https://github.com/gotalab/cc-sdd).
