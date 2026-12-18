# Brief: kiro-template

## Problem
Kiro skills instruct the agent to read spec/steering templates from
`<target-project>/docs/settings/templates/...`. Those files actually belong to this
skill repository (currently 16 files staged under `.kiro/settings/templates/`), so every
consuming project needs a copy at a magic path and the flow fails when the folder is
absent. Agents also have no single authoritative way to turn a template name into a real
file path, which invites hallucinated paths.

## Current State
- 16 template files exist only as untracked files in the main checkout under
  `.kiro/settings/templates/` (`specs/` 6 files, `steering/` 3, `steering-custom/` 7).
- No `skills/kiro-template/` skill exists; `/kiro-template` is undefined.
- Skills reference `docs/settings/templates/...` and fail when that per-project folder
  is missing.
- The KIRO-1 worktree does not contain `.kiro/` at all.

## Desired Outcome
A new `kiro-template` skill owns the template files and exposes a deterministic lookup:
`/kiro-template -t <relative-path>` prints the absolute real filesystem path of an
existing template and nothing else. Unknown, missing, or traversal paths produce a clear
error with no path.

## Approach
Pure-markdown skill (chosen): `skills/kiro-template/SKILL.md` carries the resolution
rules, and the 16 template files live under `skills/kiro-template/templates/` with their
relative layout preserved (`specs/...`, `steering/...`, `steering-custom/...`). The agent
derives the skill's own absolute directory, joins the requested relative path, checks
containment and existence, and prints only the resolved path. This matches the
repository convention that skills are markdown-only and keeps the lookup auditable
without adding the repo's first executable artifact.

Viability: no third-party dependencies, licenses, or runtime components are involved.
Source files were verified to exist (16 files) and are plain markdown/JSON, so the move
is a file copy within the same repository.

## Scope
- **In**:
  - Move the 16 template files into `skills/kiro-template/templates/`, preserving
    relative paths, and remove the old `.kiro/settings/templates/` folder.
  - Create `skills/kiro-template/SKILL.md` with valid frontmatter (`name: kiro-template`,
    `description` naming the trigger surface and the `/kiro-template -t/--template` form).
  - Document invocation, resolution rules, output contract, and error behaviour.
- **Out**:
  - Migrating existing skills (`kiro-spec-*`, `kiro-steering*`) off
    `docs/settings/templates/...` — explicitly deferred by the issue owner.
  - Updating `AGENTS.md` / `README.md` catalog or layout descriptions.
  - Adding any bundled resolver script or CLI.

## Boundary Candidates
- Template storage layout (`skills/kiro-template/templates/**`).
- Path resolution contract (skill-directory derivation, containment, existence, output).

## Out of Boundary
- Copying templates into consuming projects.
- Any change to how spec or steering phases consume template content.
- Adding new template files or editing existing template content.

## Upstream / Downstream
- **Upstream**: existing 16 template files in `.kiro/settings/templates/`.
- **Downstream**: follow-up work that rewrites `kiro-spec-*` and `kiro-steering*` skills
  to call `/kiro-template` instead of reading `docs/settings/templates/...`.

## Existing Spec Touchpoints
- **Extends**: none (no specs exist in this repo).
- **Adjacent**: `kiro-spec-init`, `kiro-spec-requirements`, `kiro-spec-design`,
  `kiro-spec-tasks`, `kiro-spec-quick`, `kiro-steering`, `kiro-steering-custom` — they
  stay untouched in this issue.

## Constraints
- Repository is markdown-only: no build, lint, or test tooling; correctness means valid
  frontmatter, consistent cross-references, and internally consistent instructions.
- Templates are untracked in the main checkout and absent from the worktree; they must
  be copied into the worktree during implementation, and the main checkout's untracked
  `.kiro/` folder must be left alone.
- SKILL.md must be self-contained (loaded without other skills).
- Frontmatter keys limited to `name` and `description` (plus `metadata.shared-rules` if
  rules are added; none are planned).
