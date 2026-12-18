# Requirements Document

## Introduction
Kiro's spec and steering skills must obtain document templates from the `kiro-template`
skill instead of a per-project settings folder that no longer exists. This change
migrates the 7 template-reading skills to instruct agents to resolve templates through
`kiro-template`, aligns the template-missing guidance with resolver errors, cleans up
the remaining stale per-project template wording in `kiro-template` itself, relocates
the existing `kiro-template` spec to `.kiro/specs/`, and brings `AGENTS.md` and
`README.md` in line with the `.kiro/` artifact layout.

## Boundary Context
- **In scope**: template-resolution instructions and template-missing guidance in the 7
  template-reading skills; the stale per-project template wording inside the
  `kiro-template` skill; relocation of the existing `kiro-template` spec artifacts to
  `.kiro/specs/`; layout documentation in `AGENTS.md` and `README.md`.
- **Out of scope**: the sub-agent prompt templates under `skills/kiro-impl/templates/`;
  the content, layout, or count of the 16 templates owned by `kiro-template`; the
  `kiro-template` resolution, output, and error contracts; skill-local `rules/*.md` and
  `templates/*.md` referenced by relative path; any build, lint, or test tooling.
- **Adjacent expectations**: the `kiro-template` skill remains the single authority for
  turning a relative template path into an absolute file path; consuming projects only
  host `.kiro/specs/` and `.kiro/steering/` artifacts.

## Requirements

### Requirement 1: Template resolution through kiro-template
**Objective:** As an agent running a Kiro spec or steering skill, I want each template
reference to name the template to resolve through `kiro-template`, so that I read the
real template file instead of a per-project copy that does not exist.

#### Acceptance Criteria
1. The Kiro skills shall contain no instruction that reads a spec or steering template
   from a per-project settings templates folder.
2. When a migrated skill needs a spec or steering template, the skill shall instruct the
   agent to resolve that template's relative path through the `kiro-template` skill
   before reading it.
3. The template-reading skills (`kiro-spec-init`, `kiro-spec-requirements`,
   `kiro-spec-design`, `kiro-spec-tasks`, `kiro-spec-quick`, `kiro-steering`,
   `kiro-steering-custom`) shall each name the `kiro-template` skill and every relative
   template path they need.
4. The relative template paths named by each migrated skill shall match the template
   layout owned by `kiro-template` (`specs/...`, `steering/...`, `steering-custom/...`).
5. Each migrated skill shall instruct the agent to read the absolute path returned by
   `kiro-template` instead of constructing a template path itself.
6. Each migrated skill shall remain self-contained, keeping its existing section
   conventions and needing no shared cross-skill rule for template resolution.

### Requirement 2: Template error handling and fallback
**Objective:** As an agent running a migrated skill, I want template-missing guidance
that matches the resolver, so I know how to react when a template cannot be resolved.

#### Acceptance Criteria
1. Each migrated skill's template-missing guidance shall describe a `kiro-template`
   resolution failure instead of a missing project settings folder.
2. If `kiro-template` reports an error for a template, then the migrated skill shall
   keep its existing inline fallback structure with a warning instead of hard-stopping.
3. The migrated skills shall not direct the agent to inspect a project-level settings
   templates folder or repository setup as the template source.

### Requirement 3: kiro-template skill wording cleanup
**Objective:** As a maintainer, I want the `kiro-template` skill to stop advertising the
obsolete per-project template path, so the repository tells a single consistent story.

#### Acceptance Criteria
1. The `kiro-template` skill shall contain no reference to the obsolete per-project
   settings templates path.
2. The `kiro-template` skill shall no longer state that rewriting other Kiro skills'
   template references is outside its boundary.
3. The `kiro-template` skill shall keep its resolution rules, output contract, and error
   contract unchanged.

### Requirement 4: Spec artifact relocation
**Objective:** As a maintainer, I want all specs to live under the `.kiro/specs/` path
the skills now use, so repository contents match the documented workflow.

#### Acceptance Criteria
1. The existing `kiro-template` spec shall live at `.kiro/specs/kiro-template/` with its
   `spec.json`, `brief.md`, `requirements.md`, `design.md`, `research.md`, and `tasks.md`
   all present.
2. When the relocation completes, the repository shall contain no spec artifacts under
   `docs/specs/`.
3. The relocated `kiro-template` spec files shall keep their content unchanged.
4. The `kiro-template-migration` spec shall live at
   `.kiro/specs/kiro-template-migration/`.

### Requirement 5: Repository documentation reflects the `.kiro/` layout
**Objective:** As a maintainer or consuming-project user, I want `AGENTS.md` and
`README.md` to describe where artifacts and templates actually live.

#### Acceptance Criteria
1. `AGENTS.md` shall describe target-project specs and steering artifacts under the
   `.kiro/` path and shall not name `docs/specs/`, `docs/steering/`, or
   `docs/settings/templates/`.
2. `AGENTS.md` shall describe templates as owned by the `kiro-template` skill rather
   than expected inside the consuming project.
3. `README.md` shall show the consuming-project layout using `.kiro/` paths and shall
   not name `docs/specs/`, `docs/steering/`, or `docs/settings/templates/`.
4. `README.md` shall name the `kiro-template` skill as the template source.

### Requirement 6: Preserved boundaries
**Objective:** As a maintainer, I want this migration to leave unrelated artifacts
untouched, so review stays scoped to the template-resolution change.

#### Acceptance Criteria
1. The sub-agent prompt templates under `skills/kiro-impl/templates/` shall remain
   unchanged.
2. The 16 template files owned by `kiro-template` shall remain unchanged in content and
   location.
3. Each migrated `SKILL.md` shall keep valid frontmatter using only the keys it already
   uses.
4. The migration shall not introduce any build, lint, or test tooling into the
   repository.
