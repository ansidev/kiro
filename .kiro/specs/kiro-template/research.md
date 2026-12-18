# Research & Design Decisions: kiro-template

## Summary
- **Feature**: `kiro-template`
- **Discovery Scope**: Simple Addition (new skill in a markdown-only skill repository)
- **Key Findings**:
  - The 16 template files exist only as untracked files in the main checkout under
    `.kiro/settings/templates/`; they are absent from the `KIRO-1` worktree and were never
    committed (`git log --all -- .kiro` is empty).
  - No spec or steering artifacts exist in this repository; templates are the only
    structured documents it ships besides `SKILL.md` files.
  - Every skill in the repository is markdown-only, self-contained, and references its
    bundled assets by path relative to its own directory (for example
    `skills/kiro-impl/templates/*.md`).

## Research Log

### Template inventory
- **Context**: Requirement 1 needs an exact count and layout to preserve.
- **Sources Consulted**: filesystem listing of
  `~/projects/personal/agent-skills/kiro/.kiro/settings/templates/`; `git ls-files`,
  `git log --all -- .kiro`.
- **Findings**:
  - 16 files total: `specs/` 6 (`design.md`, `init.json`, `requirements-init.md`,
    `requirements.md`, `research.md`, `tasks.md`), `steering/` 3 (`product.md`,
    `structure.md`, `tech.md`), `steering-custom/` 7 (`api-standards.md`,
    `authentication.md`, `database.md`, `deployment.md`, `error-handling.md`,
    `security.md`, `testing.md`).
  - `.kiro/` is untracked in `main` (`?? .kiro/`), not ignored.
- **Implications**: Implementation copies the files from the main checkout into the issue
  worktree; the main checkout's untracked `.kiro/` is left untouched per issue-owner
  decision. Requirement 1.3 is therefore verified against the issue branch/worktree.

### Skill conventions in this repository
- **Context**: New skill must match repository conventions (AGENTS.md).
- **Sources Consulted**: `AGENTS.md`, `README.md`, existing `skills/*/SKILL.md`.
- **Findings**:
  - Frontmatter uses only `name` and `description` (plus optional
    `metadata.shared-rules`).
  - `name` must equal the skill directory name.
  - Bundled assets live beside `SKILL.md` and are referenced by explicit relative path.
  - No build, lint, or test tooling; correctness is valid frontmatter, consistent
    cross-references, and internally consistent instructions.
- **Implications**: The resolver is an instruction contract in `SKILL.md`, not a script.

## Architecture Pattern Evaluation

| Option | Description | Strengths | Risks / Limitations | Notes |
|--------|-------------|-----------|---------------------|-------|
| Markdown-only skill | `SKILL.md` carries the resolution contract; templates live in `templates/` | Matches repo conventions, zero runtime deps, auditable | Relies on agent following rules exactly | Selected |
| Bundled resolver script | Shell script performs resolution and prints path | Deterministic | Adds repo's first executable artifact; out of repo convention | Rejected |
| Per-project copy | Keep templates in consuming projects | No repo change | Preserves the coupling the issue removes | Rejected |

## Design Decisions

### Decision: Templates owned by the skill directory
- **Context**: Requirement 1 moves template ownership into `skills/kiro-template/`.
- **Alternatives Considered**:
  1. Keep templates under `.kiro/settings/templates/` and point at them — rejected, keeps
     the repo-root coupling.
  2. Move under `skills/kiro-template/templates/` — selected.
- **Selected Approach**: Preserve `specs/`, `steering/`, `steering-custom/` relative
  layout under the skill's `templates/` root so existing relative names stay valid.
- **Rationale**: Skill bundles install as a single directory; self-contained skills are
  the documented install model.
- **Trade-offs**: Consumers must invoke the skill instead of reading a fixed project path.
- **Follow-up**: None.

### Decision: Resolution contract expressed as instructions
- **Context**: Requirements 2-4 define lookup, output, and error behavior.
- **Alternatives Considered**:
  1. Bundle a script — rejected (convention, no runtime tooling in repo).
  2. Instruction contract in `SKILL.md` — selected.
- **Selected Approach**: `SKILL.md` defines argument parsing, root derivation from the
  skill's own absolute directory, containment check, existence/regular-file check, and
  output/error contracts.
- **Rationale**: Repository ships only markdown; the skill is the interface.
- **Trade-offs**: Determinism depends on the agent executing the documented checks in
  order.
- **Follow-up**: Verification must execute the documented flow on real paths.

## Risks & Mitigations
- Source templates untracked in main checkout — implementation copies them into the
  worktree and commits them there; main checkout left untouched.
- Requirement 1.3 cannot be satisfied in the main checkout working tree — verified against
  the issue branch; noted for reviewers.
- Agent might print extra commentary around the path — `SKILL.md` states the single-line
  output contract and an explicit "no commentary" rule.

## References
- `AGENTS.md` — repository layout and editing conventions.
- `README.md` — skill catalog and installation model.
- `skills/kiro-impl/SKILL.md` — precedent for skill-bundled `templates/` assets.
