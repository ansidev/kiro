# Research & Design Decisions

## Summary
- **Feature**: `kiro-template-migration`
- **Discovery Scope**: Extension (existing skills + existing spec relocation; light discovery)
- **Key Findings**:
  - The repository is markdown-only: no runtime, build, lint, or test tooling; correctness
    is structural (frontmatter, cross-references, internal consistency).
  - 18 `.kiro/settings/templates/...` references remain in 7 skills, and 5 error-handling
    spots assume the templates live inside the consuming project.
  - `skills/kiro-template/SKILL.md` itself still names `docs/settings/templates` in 3
    places, one of which (L122) declares this very migration out of boundary.
  - Commit `5fe748a` moved skill artifact paths to `.kiro/`, leaving the existing
    `kiro-template` spec behind at `docs/specs/kiro-template/`.
  - `AGENTS.md` and `README.md` still document the `docs/` layout.

## Research Log

### Template reference inventory
- **Context**: Determine every place a skill instructs reading a template from the
  consuming project.
- **Sources Consulted**: `grep -rn "settings/templates" skills/`, plus a broader grep for
  `template` and `settings/` in `skills/`, `AGENTS.md`, `README.md`.
- **Findings**:
  - `.kiro/settings/templates/...`: `kiro-spec-init` L19-20, L48; `kiro-spec-requirements`
    L34; `kiro-spec-design` L32, L34, L108, L168, L185; `kiro-spec-tasks` L42;
    `kiro-spec-quick` L75-76, L234; `kiro-steering` L37; `kiro-steering-custom` L27, L37,
    L62.
  - `kiro-spec-tasks` L186 names `.kiro/settings/` (not `templates`) in its
    "Template/Rules Missing" error block.
  - `kiro-spec-requirements` L124 and `kiro-spec-design` L187 keep an inline fallback.
  - `skills/kiro-impl/templates/*.md` are skill-local prompt templates referenced relative
    to the skill directory; they are not settings templates.
- **Implications**: The migration is a bounded edit across 7 consumer skills plus the
  `kiro-template` skill's own wording. No template path needs new template files.

### kiro-template resolver contract
- **Context**: Confirm the interface the migrated skills must call.
- **Sources Consulted**: `skills/kiro-template/SKILL.md`,
  `.kiro/specs/kiro-template-migration/brief.md`.
- **Findings**:
  - Invocation: `/kiro-template -t <relative-path>` (or `--template`).
  - Success output: exactly one line, the absolute real path of an existing regular file.
  - Failure output: one `ERROR: ...` line and no path; unknown templates list all 16
    available relative paths.
  - Paths are relative to `templates/`: `specs/...`, `steering/...`,
    `steering-custom/...`.
- **Implications**: Migrated skills only need to name the resolver and the relative path;
  they must not construct paths or describe a project folder.

### Artifact path convention
- **Context**: Where specs and steering artifacts now live.
- **Sources Consulted**: commit `5fe748a`, `skills/kiro-discovery/SKILL.md`,
  `skills/kiro-spec-init/SKILL.md`.
- **Findings**:
  - Skills now read/write `.kiro/specs/<feature>/` and `.kiro/steering/`.
  - The existing `kiro-template` spec remains tracked at `docs/specs/kiro-template/`.
  - The worktree's `.kiro/` is untracked; `.gitignore` only ignores `.DS_Store`.
- **Implications**: Relocating the existing spec means moving tracked files with
  `git mv` and removing the leftover `docs/specs/` tree; the new spec's own files must be
  committed with the branch.

### Repository documentation inventory
- **Context**: Human-facing docs that still describe the old layout.
- **Sources Consulted**: `AGENTS.md` L45-55, `README.md` L20-28.
- **Findings**: Both describe `docs/specs/`, `docs/steering/`, and
  `docs/settings/templates/specs/` as the consuming-project layout and say nothing about
  `kiro-template`.
- **Implications**: Both files need the `.kiro/` layout and a template-source pointer.

## Architecture Pattern Evaluation

| Option | Description | Strengths | Risks / Limitations | Notes |
|--------|-------------|-----------|---------------------|-------|
| Per-site inline instruction | Rewrite each reference in place with a kiro-template call | Keeps every SKILL.md self-contained; matches existing style; no new files | Repetition across 7 skills | Chosen (approved in discovery) |
| Shared cross-skill rule file | Extract one template-resolution rule and reference it | Single wording source | Skills are loaded standalone; each skill already owns its own `rules/` dir, so the file is duplicated anyway | Rejected |
| Extend `kiro-template` spec | Add migration requirements to the existing spec | Single spec | That spec is approved and `ready_for_implementation`; it explicitly deferred this migration | Rejected |

## Design Decisions

### Decision: Rewrite template references per site, not via a shared rule
- **Context**: 7 skills must resolve templates through `kiro-template` while staying
  self-contained.
- **Alternatives Considered**:
  1. Per-site inline instruction
  2. Shared `rules/template-resolution.md` duplicated per skill
- **Selected Approach**: Each skill's own wording names `kiro-template`, the relative
  template path(s), and instructs reading the returned absolute path.
- **Rationale**: Matches the repository convention that a SKILL.md is loaded without
  other skills, avoids a new indirection file per skill, and keeps diffs reviewable.
- **Trade-offs**: Wording is repeated across skills and must stay consistent by
  convention.
- **Follow-up**: Verify every migrated skill names the resolver and its relative paths.

### Decision: Keep inline fallback on resolver error
- **Context**: Driven by owner decision during discovery (`keep_fallback`).
- **Alternatives Considered**:
  1. Stop with the resolver error
  2. Keep the existing inline fallback structure with a warning
- **Selected Approach**: Reword the error blocks to describe a `kiro-template` resolution
  failure and retain the inline fallback with a warning.
- **Rationale**: Preserves existing graceful degradation for consuming projects while
  removing guidance that points at a project settings folder.
- **Trade-offs**: A skill can still proceed with an improvised structure; the warning
  keeps that visible.
- **Follow-up**: Confirm no migrated skill still refers to project settings folders or
  "check repository setup".

### Decision: Relocate the existing spec with Git history
- **Context**: The existing `kiro-template` spec is tracked under `docs/specs/`, while
  skills now read specs from `.kiro/specs/`.
- **Alternatives Considered**:
  1. `git mv` the directory into `.kiro/specs/kiro-template/`
  2. Copy and delete in two commits
- **Selected Approach**: Single `git mv` relocation, content unchanged, then remove the
  empty `docs/specs/` tree; the new `kiro-template-migration` spec lives alongside it.
- **Rationale**: Keeps file history, satisfies the `.kiro/` convention, leaves no
  duplicate spec copies.
- **Trade-offs**: The `kiro-template` spec's own text still references the old
  `.kiro/settings/templates/` layout as historical context; content stays unchanged per
  requirement 4.3.
- **Follow-up**: Confirm no spec artifacts remain under `docs/specs/`.

## Risks & Mitigations
- Risk: A migrated skill names a relative path that does not exist in
  `skills/kiro-template/templates/` — mitigate by cross-checking against the resolver's
  16-template list during review.
- Risk: Wording drift between the 7 skills — mitigate by applying one canonical
  instruction pattern and verifying with grep.
- Risk: Relocation accidentally alters spec content — mitigate by diffing the moved files
  against their previous revision.
- Risk: `AGENTS.md`/`README.md` partially updated (one layout path or one doc missed) —
  mitigate with a final grep for `docs/specs`, `docs/steering`,
  `docs/settings/templates`.

## References
- `skills/kiro-template/SKILL.md` — resolver contract and canonical template list.
- `AGENTS.md` — repository conventions (frontmatter keys, self-contained skills).
- Commit `5fe748a` — artifact path migration from `docs/` to `.kiro/`.
