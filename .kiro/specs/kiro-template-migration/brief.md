# Brief: kiro-template-migration

## Problem
Every Kiro skill that reads a spec or steering template still tells the agent to open a
per-project copy under `<target-project>/.kiro/settings/templates/...` (previously
`docs/settings/templates/...`). Those templates now live inside this repository at
`skills/kiro-template/templates/**` and are exposed only through the `kiro-template`
skill, so the per-project path is a lie: consuming projects have no such folder and the
instructions fail or invite invented paths. Consuming projects also still keep spec and
steering artifacts in a `docs/` tree that the skills no longer reference.

## Current State
- `skills/kiro-template/SKILL.md` exists and owns 16 templates under
  `skills/kiro-template/templates/**` (`specs/` 6, `steering/` 3, `steering-custom/` 7).
  Invocation contract: `/kiro-template -t <relative-path>` prints one absolute real path
  on success, or an `ERROR: ...` line with no path on failure.
- Commit `5fe748a` migrated skills from `docs/...` to `.kiro/...` artifact paths. Specs,
  steering, and settings templates are now named under `.kiro/`.
- 18 `.kiro/settings/templates/...` references remain across 7 skills:
  `kiro-spec-init` (L19, L20, L48), `kiro-spec-requirements` (L34),
  `kiro-spec-design` (L32, L34, L108, L168, L185), `kiro-spec-tasks` (L42),
  `kiro-spec-quick` (L75, L76, L234), `kiro-steering` (L37),
  `kiro-steering-custom` (L27, L37, L62).
- Stale error-handling text also assumes the templates live in the project:
  `kiro-spec-tasks` L186 ("Template or rules files missing in `.kiro/settings/`"),
  `kiro-spec-init` L48, `kiro-spec-quick` L234, `kiro-spec-design` L185,
  `kiro-spec-requirements` L124 ("use inline fallback structure with warning").
- `skills/kiro-template/SKILL.md` itself still mentions `docs/settings/templates` at
  L3 (description), L39 (fallback prohibition), and L122 (Out-of-Boundary bullet
  "Do not rewrite other Kiro skills' `docs/settings/templates/...` references"), which
  is exactly the work this spec does.
- Existing spec artifacts live at `docs/specs/kiro-template/` (tracked), while skills now
  read and write specs under `.kiro/specs/`.
- `AGENTS.md` (L45-55) and `README.md` (L20-28) still document `docs/specs/`,
  `docs/steering/`, and `docs/settings/templates/specs/` as the target-project layout.

## Desired Outcome
No Kiro skill instructs reading a template from the consuming project. Each affected
skill resolves templates through `kiro-template` with the correct relative template path
and reads the returned absolute path. The grep checks per skill pass, the existing spec
lives under `.kiro/specs/`, and the repository docs describe the `.kiro/` layout plus the
`kiro-template` resolver.

## Approach
Per-site rewrite (chosen). In each affected `SKILL.md`, replace the literal template
path with an instruction to resolve it through `kiro-template` (for example: resolve
`specs/design.md` with `/kiro-template -t specs/design.md`, then read the absolute path
it prints) and keep the existing section conventions and self-contained wording. Rewrite
each skill's template-missing error text so it reflects a resolver error rather than a
missing project folder. Because the issue requires each SKILL.md to stay self-contained,
no shared cross-skill rule file is introduced; the instruction is written inline per
site, matching the surrounding style.

Rejected alternatives:
- Extend the existing `kiro-template` spec instead of a new spec — rejected: that spec is
  approved and `ready_for_implementation`, and its own "Out" list explicitly deferred this
  migration.
- One shared `rules/template-resolution.md` duplicated into each skill — rejected: skills
  already keep their own `rules/` directory, so it would still be one file per skill,
  adding indirection without removing duplication.

Viability: markdown-only change with no third-party dependencies, licenses, or runtime
components. `kiro-template/SKILL.md` defines the resolver contract the rewritten
instructions call.

## Scope
- **In**:
  - Replace every `.kiro/settings/templates/...` reference in `kiro-spec-init`,
    `kiro-spec-requirements`, `kiro-spec-design`, `kiro-spec-tasks`,
    `kiro-spec-quick`, `kiro-steering`, `kiro-steering-custom` with a `kiro-template`
    instruction naming the correct relative path (`specs/...`, `steering/...`,
    `steering-custom/...`).
  - Rewrite error-handling text that assumes the templates live in the target project
    (`kiro-spec-init` L48, `kiro-spec-quick` L234, `kiro-spec-design` L185,
    `kiro-spec-tasks` L186, `kiro-spec-requirements` L124).
  - Reword `skills/kiro-template/SKILL.md` L3 and L39 to drop `docs/settings/templates`,
    and remove the now-obsolete Out-of-Boundary bullet at L122.
  - Migrate the existing spec from `docs/specs/kiro-template/` to
    `.kiro/specs/kiro-template/` and remove the leftover `docs/specs` tree.
  - Update `AGENTS.md` and `README.md` so the documented layout uses `.kiro/` and
    mentions `kiro-template` as the template source.
- **Out**:
  - `skills/kiro-impl/templates/*.md` (sub-agent prompt templates; they are not
    `settings/templates` content and stay untouched).
  - Changing template file content, adding or removing templates, or changing the
    `kiro-template` output/error contract.
  - Template and rules files referenced by relative path inside a skill's own directory
    (`rules/*.md`, `templates/*.md`).
  - Any build, lint, or test tooling for this repository.

## Boundary Candidates
- Template resolution instructions inside the 7 consumer skills.
- Template-missing error and fallback wording inside those same skills.
- Repository layout documentation and existing spec relocation.

## Out of Boundary
- Copying templates into consuming projects or adding a bundled resolver script.
- Editing approved requirements/design/tasks content of the `kiro-template` spec beyond
  relocating it.
- Renaming or restructuring skills, or migrating `docs` references unrelated to specs,
  steering, settings templates, or the two repository docs named above.

## Upstream / Downstream
- **Upstream**: `kiro-template` skill (contract and templates), commit `5fe748a`
  artifact-path migration.
- **Downstream**: any future skill that reads a spec/steering template must call
  `kiro-template`; consuming projects no longer need a settings/templates copy.

## Existing Spec Touchpoints
- **Extends**: none. The `kiro-template` spec stays functionally unchanged; it is only
  relocated to `.kiro/specs/kiro-template/`.
- **Adjacent**: `docs/specs/kiro-template/requirements.md` (its "Out of scope" line names
  exactly this migration), `kiro-impl` prompt templates (left untouched).

## Constraints
- Repository is markdown-only: no build, lint, or test tooling; correctness means valid
  frontmatter, consistent cross-references, and internally consistent instructions.
- Each `SKILL.md` must remain self-contained; inline `kiro-template` usage per site.
- Frontmatter keys limited to existing ones (`name`, `description`,
  `metadata.shared-rules`); kiro-template's description edit must stay valid YAML.
- On a `kiro-template` error, migrated skills keep their existing inline-fallback-with-
  warning behavior rather than hard-stopping.
- The main checkout's untracked `.kiro/` folder is not modified; all work happens in the
  KIRO-2 worktree.
- Acceptance greps: `grep -rn "docs/settings/templates" skills/` and
  `grep -rn "settings/templates" skills/` (excluding the relocation target) return no
  template-path instructions; each migrated skill names `kiro-template` with its relative
  template path.
