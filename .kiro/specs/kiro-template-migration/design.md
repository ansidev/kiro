# Design Document: kiro-template-migration

## Overview
**Purpose**: Remove the last per-project template instructions from Kiro skills so every
spec and steering skill resolves templates through the `kiro-template` skill, and bring
the repository's spec location and human documentation in line with the `.kiro/` layout.

**Users**: Agents executing `kiro-spec-*`, `kiro-steering*` skills; maintainers of this
skill repository and readers of `AGENTS.md` / `README.md`.

**Impact**: Edits 8 `SKILL.md` files (`skills/kiro-template/SKILL.md` plus the 7
template-reading skills), relocates the existing `kiro-template` spec from `docs/specs/`
to `.kiro/specs/`, and rewrites the layout sections of `AGENTS.md` and `README.md`. No
template content, resolver contract, or tooling changes.

### Goals
- Every template-reading skill resolves templates through `kiro-template` by relative
  path (1.1-1.6).
- Template-missing guidance matches resolver failures and keeps the inline fallback
  (2.1-2.3).
- `kiro-template` itself stops naming the obsolete per-project path (3.1-3.3).
- All spec artifacts live under `.kiro/specs/` (4.1-4.4).
- `AGENTS.md` and `README.md` describe the `.kiro/` layout and the resolver (5.1-5.4).
- Unrelated artifacts stay untouched (6.1-6.4).

### Non-Goals
- Migrating older `kiro-template` spec wording about `.kiro/settings/templates/`.
- Changing the `kiro-template` resolution, output, or error contract.
- Editing the 16 template files or `skills/kiro-impl/templates/*.md`.
- Adding build, lint, or test tooling or any executable artifact.

## Boundary Commitments

### This Spec Owns
- Template-resolution and template-error wording inside the 7 template-reading
  `SKILL.md` files.
- The three stale wording sites in `skills/kiro-template/SKILL.md` (description,
  resolution-root fallback note, obsolete Out-of-Boundary bullet).
- Location of spec artifacts: `.kiro/specs/kiro-template/` and
  `.kiro/specs/kiro-template-migration/`.
- The layout/template-source text in `AGENTS.md` and `README.md`.

### Out of Boundary
- Any change to template file content, count, or layout under
  `skills/kiro-template/templates/**`.
- Any change to the `kiro-template` resolution rules, output format, or error strings.
- `skills/kiro-impl/templates/*.md` (skill-local prompt templates).
- Skill-local `rules/*.md` reference style and skill frontmatter key sets.
- Introducing scripts, CI, linters, or tests.

### Allowed Dependencies
- The `kiro-template` skill contract as the single template resolver; callers depend on
  its relative-path vocabulary (`specs/...`, `steering/...`, `steering-custom/...`).
- Existing repository conventions in `AGENTS.md` (self-contained skills, frontmatter key
  set, markdown-only repo).
- Git for the spec relocation (`git mv`).

### Revalidation Triggers
- Renaming, adding, or removing a template under `skills/kiro-template/templates/**`.
- Changing the `kiro-template` invocation syntax, output format, or error strings.
- Changing the artifact root convention again (for example another `docs/` ↔ `.kiro/`
  move).
- Changing the frontmatter key set allowed in skills.

## Architecture

### Existing Architecture Analysis
This repository is a set of markdown skill bundles under `skills/<name>/SKILL.md`.
Skills are loaded standalone and reference repository-owned assets by explicit path.
`kiro-template` owns the 16 templates and the path-resolution contract; consumer skills
carry prose instructions that invoke it. There is no runtime, build, or test tooling.

### Architecture Pattern & Boundary Map
Pattern: **instruction-level dependency on a resolver skill**. Consumer skills hold prose
that delegates template lookup to `kiro-template`; they own no template path logic and no
template content.

```mermaid
graph LR
    ConsumerSkills[ConsumerSkills] -->|invoke with relative path| TemplateSkill[KiroTemplateSkill]
    TemplateSkill -->|returns absolute path| ConsumerSkills
    TemplateSkill --> TemplateTree[TemplateTree]
    Docs[AgentsMdReadme] -.->|describe layout| ConsumerSkills
    Specs[KiroSpecsTree] --- Docs
```

**Architecture Integration**:
- Selected pattern: resolver delegation expressed in skill prose (no new component).
- Boundaries: consumer skills own *when* a template is needed; `kiro-template` owns
  *where* it is and how a request resolves.
- Existing patterns preserved: self-contained SKILL.md, relative-path references to
  skill-local files (`rules/...`), markdown-only repo.
- Steering compliance: no steering documents exist; `AGENTS.md` conventions apply.

### Technology Stack

| Layer | Choice / Version | Role in Feature | Notes |
|-------|------------------|-----------------|-------|
| Skill definitions | Markdown + YAML frontmatter | Instruction edits in 8 SKILL.md files | No code, no runtime |
| Repository docs | Markdown | Layout and resolver documentation | `AGENTS.md`, `README.md` |
| Spec artifacts | Markdown + JSON | Relocated and newly created specs | `.kiro/specs/**` |
| VCS | Git | Tracked relocation of the existing spec | `git mv` preserves history |

## File Structure Plan

### Directory Structure
```
.kiro/
└── specs/
    ├── kiro-template/            # Relocated existing spec (content unchanged)
    │   ├── spec.json
    │   ├── brief.md
    │   ├── requirements.md
    │   ├── design.md
    │   ├── research.md
    │   └── tasks.md
    └── kiro-template-migration/  # This spec
        ├── spec.json
        ├── brief.md
        ├── requirements.md
        ├── design.md
        ├── research.md
        └── tasks.md
skills/
├── kiro-template/SKILL.md        # Reword stale per-project template mentions
├── kiro-spec-init/SKILL.md       # Resolve specs/init.json, specs/requirements-init.md
├── kiro-spec-requirements/SKILL.md  # Resolve specs/requirements.md
├── kiro-spec-design/SKILL.md     # Resolve specs/design.md, specs/research.md
├── kiro-spec-tasks/SKILL.md      # Resolve specs/tasks.md
├── kiro-spec-quick/SKILL.md      # Resolve specs/init.json, specs/requirements-init.md
├── kiro-steering/SKILL.md        # Resolve steering/product.md, tech.md, structure.md
└── kiro-steering-custom/SKILL.md # Resolve steering-custom/{name}.md
```

### Modified Files
- `skills/kiro-spec-init/SKILL.md` — replace the two template reads (init.json,
  requirements-init.md) with `kiro-template` resolution; rewrite the "Template Missing"
  fallback entry.
- `skills/kiro-spec-requirements/SKILL.md` — replace the requirements.md template read with
  `kiro-template` resolution; reword the "Template Missing" fallback entry.
- `skills/kiro-spec-design/SKILL.md` — replace both template reads (design.md in Step 1 and
  Step 4, research.md) with `kiro-template` resolution; update the closing note and the
  "Template Missing" error block.
- `skills/kiro-spec-tasks/SKILL.md` — replace the tasks.md template read with
  `kiro-template` resolution; rewrite the "Template/Rules Missing" error block.
- `skills/kiro-spec-quick/SKILL.md` — replace the template read list with `kiro-template`
  resolution; rewrite the "Template Missing" error scenario.
- `skills/kiro-steering/SKILL.md` — replace the steering template load step with
  `kiro-template` resolution for `steering/product.md`, `steering/tech.md`,
  `steering/structure.md`.
- `skills/kiro-steering-custom/SKILL.md` — replace the available-template check and the
  `{name}.md` load with `kiro-template` resolution; keep the 7 available template names
  listed with their `steering-custom/` relative paths.
- `skills/kiro-template/SKILL.md` — reword the description and the resolution-root
  fallback sentence to drop the obsolete per-project path; delete the obsolete
  Out-of-Boundary bullet about rewriting other skills' references. Resolution rules,
  output contract, and error contract stay byte-for-byte unchanged.
- `docs/specs/kiro-template/**` → `.kiro/specs/kiro-template/**` — tracked `git mv`; then
  remove the empty `docs/specs/` tree.
- `AGENTS.md` — describe `.kiro/specs/` and `.kiro/steering/` as target-project artifacts
  and name `kiro-template` as the template source.
- `README.md` — show the consuming-project layout with `.kiro/` paths and mention the
  `kiro-template` skill in the skill catalog/layout text.

## Components and Interfaces

| Component | Domain/Layer | Intent | Req Coverage | Key Dependencies (P0/P1) | Contracts |
|-----------|--------------|--------|--------------|--------------------------|-----------|
| TemplateResolutionGuidance | Skill content | Tells each consumer skill how to resolve its templates | 1.1, 1.2, 1.3, 1.4, 1.5, 1.6 | KiroTemplateContract (P0) | ResolutionGuidance |
| TemplateErrorGuidance | Skill content | Aligns template-missing text with resolver errors and fallback | 2.1, 2.2, 2.3 | TemplateResolutionGuidance (P0) | ErrorGuidance |
| TemplateSkillWording | Skill content | Removes obsolete per-project path wording from `kiro-template` | 3.1, 3.2, 3.3 | KiroTemplateContract (P1) | — |
| SpecArtifactLocation | Repository layout | Puts all spec artifacts under `.kiro/specs/` | 4.1, 4.2, 4.3, 4.4 | Git (P0) | — |
| LayoutDocumentation | Repository docs | Documents `.kiro/` layout and template source | 5.1, 5.2, 5.3, 5.4 | SpecArtifactLocation (P1) | — |
| PreservedBoundaries | Skill content | Keeps prompt templates, template files, frontmatter, tooling untouched | 6.1, 6.2, 6.3, 6.4 | — | — |

### TemplateResolutionGuidance

| Field | Detail |
|-------|--------|
| Intent | State, per consumer skill, which template to resolve and how to read it |
| Requirements | 1.1, 1.2, 1.3, 1.4, 1.5, 1.6 |

**Responsibilities & Constraints**
- Every former template path becomes: name `kiro-template`, give the relative template
  path, read the absolute path it returns.
- No instruction may read a template from the consuming project's settings folder.
- Each skill stays self-contained: the resolution instruction lives inline in that skill,
  with no cross-skill rule file.

**Dependencies**
- Inbound: none
- Outbound: KiroTemplateContract — relative paths and path return format (P0)
- External: none

**Contracts**: Service [ ] / API [ ] / Event [ ] / Batch [ ] / State [ ]

##### ResolutionGuidance (canonical pattern)
- Pattern: "Resolve `<relative-path>` with the `kiro-template` skill, then read the
  absolute path it returns."
- Relative paths used (must exist in the resolver's 16-template list):

| Skill | Relative template paths |
|-------|-------------------------|
| `kiro-spec-init` | `specs/init.json`, `specs/requirements-init.md` |
| `kiro-spec-requirements` | `specs/requirements.md` |
| `kiro-spec-design` | `specs/design.md`, `specs/research.md` |
| `kiro-spec-tasks` | `specs/tasks.md` |
| `kiro-spec-quick` | `specs/init.json`, `specs/requirements-init.md` |
| `kiro-steering` | `steering/product.md`, `steering/tech.md`, `steering/structure.md` |
| `kiro-steering-custom` | `steering-custom/<name>.md` for the 7 listed names |

- Preconditions: the consumer skill reached a step that needs a template.
- Postconditions: the agent knows the resolver skill, the relative path, and that the
  returned path is what gets read.
- Invariants: no consumer skill constructs template paths itself.

**Implementation Notes**
- Integration: edits are inline in each SKILL.md at the existing template reference site,
  preserving surrounding section style.
- Validation: grep each skill for `kiro-template` and for its relative path(s); grep all
  skills for `settings/templates` and expect none.
- Risks: naming a path that does not exist in `kiro-template/templates/` — cross-check the
  table above against the resolver's available-template list.

### TemplateErrorGuidance

| Field | Detail |
|-------|--------|
| Intent | Keep error guidance consistent with the resolver while preserving fallback |
| Requirements | 2.1, 2.2, 2.3 |

**Responsibilities & Constraints**
- Template-missing text names a `kiro-template` resolution failure, not a project folder
  or repository setup.
- Fallback behavior stays: inline basic structure with a warning (owner decision).
- Applies to `kiro-spec-init`, `kiro-spec-requirements`, `kiro-spec-design`,
  `kiro-spec-tasks`, `kiro-spec-quick`.

**Dependencies**
- Inbound: TemplateResolutionGuidance — references the resolver (P0)
- Outbound: none
- External: none

**Contracts**: Service [ ] / API [ ] / Event [ ] / Batch [ ] / State [ ]

##### ErrorGuidance
- Trigger: `kiro-template` returns an `ERROR:` line (usage, absolute path, escaping path,
  or unknown template).
- Response: warn, then continue with the skill's inline basic/document structure.
- Forbidden phrasing: any instruction to inspect a project settings templates folder or
  "check repository setup" for templates.

**Implementation Notes**
- Integration: edits land in each skill's `Safety & Fallback` section.
- Validation: grep migrated skills for `settings/` and `repository setup`; expect none in
  template context.
- Risks: weakening the warning — keep the warning word explicitly.

### TemplateSkillWording

| Field | Detail |
|-------|--------|
| Intent | Remove obsolete per-project template wording from `kiro-template` itself |
| Requirements | 3.1, 3.2, 3.3 |

**Responsibilities & Constraints**
- Reword the description and the resolution-root fallback sentence without naming the
  obsolete path.
- Delete the Out-of-Boundary bullet stating that rewriting other skills' references is
  out of scope.
- Leave resolution rules, output contract, and error contract text unchanged.

**Dependencies**
- Inbound: none
- Outbound: none
- External: none

**Contracts**: Service [ ] / API [ ] / Event [ ] / Batch [ ] / State [ ]

**Implementation Notes**
- Integration: three localized edits in `skills/kiro-template/SKILL.md`.
- Validation: grep the file for `settings/templates`; confirm the resolution, output, and
  error sections are unchanged by diff.
- Risks: editing the description could break frontmatter YAML — keep it a single
  double-quoted-free plain scalar matching the current style.

### SpecArtifactLocation

| Field | Detail |
|-------|--------|
| Intent | Have every spec artifact under `.kiro/specs/` |
| Requirements | 4.1, 4.2, 4.3, 4.4 |

**Responsibilities & Constraints**
- Relocate `docs/specs/kiro-template/` to `.kiro/specs/kiro-template/` with content
  unchanged.
- Leave no spec artifacts under `docs/specs/`.
- Keep this spec at `.kiro/specs/kiro-template-migration/`.

**Dependencies**
- Inbound: none
- Outbound: Git — tracked file move (P0)
- External: none

**Contracts**: Service [ ] / API [ ] / Event [ ] / Batch [ ] / State [ ]

**Implementation Notes**
- Integration: `git mv docs/specs/kiro-template .kiro/specs/kiro-template`, then remove
  the emptied `docs/specs/` directory.
- Validation: `git status` shows renames; `ls docs/specs` fails; every file exists under
  `.kiro/specs/kiro-template/`.
- Risks: the worktree `.kiro/` is untracked until staged — ensure both spec directories
  are added.

### LayoutDocumentation

| Field | Detail |
|-------|--------|
| Intent | Document `.kiro/` artifact layout and `kiro-template` as template source |
| Requirements | 5.1, 5.2, 5.3, 5.4 |

**Responsibilities & Constraints**
- Replace `docs/specs/`, `docs/steering/`, `docs/settings/templates/` references with
  `.kiro/` equivalents and a `kiro-template` pointer.
- Keep each doc's existing structure, headings, and tone.

**Dependencies**
- Inbound: SpecArtifactLocation — the documented paths must exist (P1)
- Outbound: none
- External: none

**Contracts**: Service [ ] / API [ ] / Event [ ] / Batch [ ] / State [ ]

**Implementation Notes**
- Integration: update the "Target-Project Artifacts" section in `AGENTS.md` and the
  project-layout block plus skill catalog in `README.md`.
- Validation: grep both files for `docs/specs`, `docs/steering`,
  `docs/settings/templates`; expect none.
- Risks: leaving one stale path in a neighboring sentence — do a full-file grep.

### PreservedBoundaries

| Field | Detail |
|-------|--------|
| Intent | Guarantee the migration leaves out-of-scope artifacts untouched |
| Requirements | 6.1, 6.2, 6.3, 6.4 |

**Responsibilities & Constraints**
- `skills/kiro-impl/templates/*.md` and the 16 `kiro-template/templates/**` files stay
  byte-identical.
- Frontmatter key sets in edited skills stay as they were.
- No new files added for tooling.

**Dependencies**
- Inbound: none
- Outbound: none
- External: none

**Contracts**: Service [ ] / API [ ] / Event [ ] / Batch [ ] / State [ ]

**Implementation Notes**
- Integration: constraint on all edits.
- Validation: `git diff --stat` must not include those template paths; frontmatter diff
  review; `git status` shows no tool config files.
- Risks: opportunistic cleanup during edits — avoid touching unrelated lines.

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 1.1 | No project settings-folder template reads | TemplateResolutionGuidance | ResolutionGuidance | — |
| 1.2 | Skills instruct resolving via kiro-template | TemplateResolutionGuidance | ResolutionGuidance | — |
| 1.3 | 7 skills name resolver + relative paths | TemplateResolutionGuidance | ResolutionGuidance | — |
| 1.4 | Relative paths match template layout | TemplateResolutionGuidance | ResolutionGuidance | — |
| 1.5 | Read returned absolute path | TemplateResolutionGuidance | ResolutionGuidance | — |
| 1.6 | Skills stay self-contained | TemplateResolutionGuidance | ResolutionGuidance | — |
| 2.1 | Error text describes resolver failure | TemplateErrorGuidance | ErrorGuidance | — |
| 2.2 | Inline fallback with warning retained | TemplateErrorGuidance | ErrorGuidance | — |
| 2.3 | No project settings/repository-setup guidance | TemplateErrorGuidance | ErrorGuidance | — |
| 3.1 | kiro-template has no obsolete path mention | TemplateSkillWording | — | — |
| 3.2 | Obsolete out-of-boundary bullet removed | TemplateSkillWording | — | — |
| 3.3 | Resolver contracts unchanged | TemplateSkillWording | — | — |
| 4.1 | kiro-template spec under .kiro/specs | SpecArtifactLocation | — | — |
| 4.2 | No spec artifacts under docs/specs | SpecArtifactLocation | — | — |
| 4.3 | Relocated spec content unchanged | SpecArtifactLocation | — | — |
| 4.4 | This spec lives under .kiro/specs | SpecArtifactLocation | — | — |
| 5.1 | AGENTS.md uses .kiro paths only | LayoutDocumentation | — | — |
| 5.2 | AGENTS.md names kiro-template as source | LayoutDocumentation | — | — |
| 5.3 | README.md uses .kiro paths only | LayoutDocumentation | — | — |
| 5.4 | README.md names kiro-template | LayoutDocumentation | — | — |
| 6.1 | kiro-impl prompt templates untouched | PreservedBoundaries | — | — |
| 6.2 | 16 template files untouched | PreservedBoundaries | — | — |
| 6.3 | Frontmatter keys unchanged and valid | PreservedBoundaries | — | — |
| 6.4 | No tooling introduced | PreservedBoundaries | — | — |

## Error Handling

### Error Strategy
Consumer skills do not handle template resolution themselves; they hand the relative path
to `kiro-template` and react to its `ERROR:` line by warning and falling back to their
inline structure.

### Error Categories and Responses
- **Usage / input / safety errors from resolver** (absolute path, escaping path, missing
  argument): treated like any resolver failure — warn, use inline fallback (2.2).
- **Unknown template error** (2.1): warn, use inline fallback; the skill's named relative
  path is the value the agent passed.
- **Divergence guard** (2.3): any remaining instruction pointing at a project settings
  folder or "check repository setup" is a defect caught by review.

### Monitoring
Not applicable; the repository has no runtime. Verification is grep and diff evidence.

## Testing Strategy
No automated tooling exists; verification is manual evidence collection.

### Unit Checks (grep / structure)
1. `grep -rn "settings/templates" skills/` returns no matches (1.1, 3.1).
2. Each of the 7 skills matches `kiro-template` and its configured relative paths
   (1.2, 1.3, 1.4, 1.5).
3. `skills/kiro-template/SKILL.md` no longer contains the obsolete Out-of-Boundary bullet
   (3.2), while its resolution/output/error sections diff clean (3.3).
4. Migrated skills contain neither a project settings-folder reference nor
   "repository setup" template guidance (2.3).
5. Each skill's frontmatter parses as YAML with exactly its previous key set (6.3).

### Integration Checks (layout / Git)
1. `.kiro/specs/kiro-template/` contains all six files; `docs/specs/` no longer exists
   (4.1, 4.2).
2. `git diff --stat` for the relocation shows renames with no content changes (4.3).
3. `.kiro/specs/kiro-template-migration/` contains its spec files (4.4).
4. `grep -rn "docs/specs\|docs/steering\|docs/settings/templates" AGENTS.md README.md`
   returns no matches, and both name `kiro-template` (5.1-5.4).
5. `git diff --stat` excludes `skills/kiro-impl/templates/` and
   `skills/kiro-template/templates/` (6.1, 6.2), and no tool config files appear (6.4).
