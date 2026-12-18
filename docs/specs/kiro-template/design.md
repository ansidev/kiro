# Design Document: kiro-template

## Overview
**Purpose**: Give Kiro skills a single owner for spec/steering templates and a
deterministic way to turn a relative template name into the absolute path of the real
file, so agents stop depending on a per-project `docs/settings/templates/` copy.

**Users**: Agents invoking `/kiro-template` before reading a template; skill maintainers
of this repository.

**Impact**: Moves the 16 template files from `.kiro/settings/templates/` into
`skills/kiro-template/templates/` and adds `skills/kiro-template/SKILL.md`.

### Goals
- One authoritative template location inside the skill that owns it (1.1-1.4).
- A documented invocation, resolution contract, output contract, and error contract (2.1-2.5, 3.1-3.4, 4.1-4.6).
- No new runtime dependencies or executable artifacts.

### Non-Goals
- Migrating existing skills off `docs/settings/templates/...`.
- Copying templates into consuming projects.
- Editing template content or adding template files.
- Updating `AGENTS.md` / `README.md`.

## Boundary Commitments

### This Spec Owns
- `skills/kiro-template/SKILL.md`: invocation syntax, resolution rules, output contract,
  error contract.
- `skills/kiro-template/templates/**`: the 16 template files and their relative layout.

### Out of Boundary
- Any other `skills/*/SKILL.md` or `rules/*.md` file (their `docs/settings/templates/...`
  references stay untouched).
- Consuming-project artifact paths (`docs/specs/`, `docs/steering/`).
- Repository-level documentation files.

### Allowed Dependencies
- Filesystem reads of the skill's own directory subtree only.
- Repository conventions from `AGENTS.md` (frontmatter keys, self-contained skills).
- No external services, libraries, or runtime executables.

### Revalidation Triggers
- Template set changes (files added, renamed, or removed under `templates/`).
- Invocation syntax or output/error contract changes.
- Moving the skill directory or renaming the skill.

## Architecture

### Existing Architecture Analysis
Skills are markdown directories under `skills/<name>/` installed as a unit. Bundled
assets are addressed relative to the skill directory (precedent:
`skills/kiro-impl/templates/*.md`). The repository has no runtime, build, or test tooling.

### Architecture Pattern & Boundary Map
Single component: the `kiro-template` skill bundle (definition + template tree).
No diagram needed — one component, no interactions beyond a caller reading a path.

**Architecture Integration**:
- Selected pattern: self-contained skill bundle with an instruction-level resolver.
- Boundaries: `SKILL.md` owns behavior; `templates/` owns data.
- Existing patterns preserved: markdown-only, `name` == directory name, bundled assets.
- Steering compliance: no steering documents exist; repo conventions in `AGENTS.md`
  govern.

### Technology Stack

| Layer | Choice / Version | Role in Feature | Notes |
|-------|------------------|-----------------|-------|
| Skill definition | Markdown + YAML frontmatter | Invocation, resolution, output, errors | No script or runtime |
| Data / Storage | Plain files under `templates/` | Template content | 16 files, unchanged content |

## File Structure Plan

### Directory Structure
```
skills/kiro-template/
├── SKILL.md                    # Skill definition and resolution contract
└── templates/                  # Template root; all relative requests resolve here
    ├── specs/                  # design.md, init.json, requirements-init.md,
    │                           # requirements.md, research.md, tasks.md (6 files)
    ├── steering/               # product.md, structure.md, tech.md (3 files)
    └── steering-custom/        # api-standards.md, authentication.md, database.md,
                                # deployment.md, error-handling.md, security.md,
                                # testing.md (7 files)
```

### Modified Files
- `.kiro/settings/templates/**` — source of the 16 files; content copied verbatim into
  `skills/kiro-template/templates/**`. The worktree has no `.kiro/` directory, so the
  branch ends with no such folder (1.3); the main checkout's untracked copy is left
  untouched per issue-owner decision.

## System Flows

Resolution flow is a straight-line validation chain; no diagram required. Steps in order:
derive skill root → validate flag and argument presence → reject absolute path → reject
escaping real path → require existing regular file → print path, or print the matching
error with no path.

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 1.1 | 16 templates under the skill | TemplateTree | — | — |
| 1.2 | Relative layout preserved | TemplateTree | — | — |
| 1.3 | No `.kiro/settings/templates/` | TemplateTree | — | — |
| 1.4 | Template content unchanged | TemplateTree | — | — |
| 2.1 | Skill name `kiro-template` | SkillDefinition | Frontmatter | — |
| 2.2 | Description names trigger + invocation | SkillDefinition | Frontmatter | — |
| 2.3 | Docs `-t` and `--template` | SkillDefinition | InvocationContract | — |
| 2.4 | Docs rules, output, errors | SkillDefinition | InvocationContract, ErrorContract | — |
| 2.5 | Paths relative to `templates/` | PathResolver | ResolveContract | Resolution |
| 3.1 | Absolute path only | PathResolver | ResolveContract | Resolution |
| 3.2 | `--template` identical | PathResolver | InvocationContract | Resolution |
| 3.3 | Path is existing file, content matches | PathResolver, TemplateTree | ResolveContract | Resolution |
| 3.4 | Single-line output, no commentary | PathResolver | ResolveContract | Resolution |
| 4.1 | Unknown path error names path, no path output | PathResolver, ErrorContract | ErrorContract | Resolution |
| 4.2 | Available templates listed on unknown path | ErrorContract | ErrorContract | Resolution |
| 4.3 | Escaping real path rejected | PathResolver | ResolveContract | Resolution |
| 4.4 | Absolute path rejected | PathResolver | ResolveContract | Resolution |
| 4.5 | Missing flag/path usage error | InvocationContract, ErrorContract | InvocationContract | Resolution |
| 4.6 | Never fabricate a path | PathResolver, ErrorContract | ResolveContract | Resolution |

## Components and Interfaces

| Component | Domain/Layer | Intent | Req Coverage | Key Dependencies (P0/P1) | Contracts |
|-----------|--------------|--------|--------------|--------------------------|-----------|
| SkillDefinition | Content | Defines frontmatter and the documented contract | 2.1, 2.2, 2.3, 2.4 | TemplateTree (P1) | Frontmatter, InvocationContract |
| PathResolver | Behavior | Resolves and validates a relative template path | 2.5, 3.1, 3.2, 3.3, 3.4, 4.1, 4.3, 4.4, 4.6 | TemplateTree (P0) | ResolveContract |
| ErrorContract | Behavior | Defines error text requirements | 4.1, 4.2, 4.5, 4.6 | PathResolver (P0) | ErrorContract |
| TemplateTree | Data | Holds the 16 template files unchanged | 1.1, 1.2, 1.3, 1.4, 3.3 | — | — |

### Skill Bundle

#### SkillDefinition (`skills/kiro-template/SKILL.md`)

| Field | Detail |
|-------|--------|
| Intent | Declare the skill and document invocation, resolution, output, and errors |
| Requirements | 2.1, 2.2, 2.3, 2.4 |

**Responsibilities & Constraints**
- Frontmatter: `name: kiro-template`; `description` names the trigger surface
  (resolving a spec/steering template path) and the invocation form
  `/kiro-template -t/--template <relative-path>`.
- Body must be self-contained: no references to other skills' files.
- Body documents: argument grammar, root derivation, validation order, output format,
  error format, and the canonical template list.

**Dependencies**
- Inbound: none
- Outbound: TemplateTree — resolution root (P1)
- External: none

**Contracts**: Service [ ] / API [ ] / Event [ ] / Batch [ ] / State [ ]

##### Invocation Contract
- Grammar: `/kiro-template -t <relative-path>` or `/kiro-template --template <relative-path>`.
- Argument: one relative path interpreted against `templates/`; `specs/design.md` and
  `./specs/design.md` are equivalent requests.
- Rejection: missing flag, missing path, absolute path, or escaping path.
- Root derivation: the absolute real path of the directory containing the skill's own
  `SKILL.md`, joined with `templates/`.

**Implementation Notes**
- Integration: markdown only; frontmatter keys limited to `name` and `description`.
- Validation: `name` equals directory name `kiro-template`.
- Risks: an agent may over-explain output; the output contract forbids commentary.

#### PathResolver (documented in `SKILL.md`)

| Field | Detail |
|-------|--------|
| Intent | Turn a relative template request into the validated absolute path |
| Requirements | 2.5, 3.1, 3.2, 3.3, 3.4, 4.1, 4.3, 4.4, 4.6 |

**Responsibilities & Constraints**
- Owns the ordered validation chain; owns no template content.
- Single responsibility: resolve-or-fail with no side effects.

**Dependencies**
- Inbound: caller (agent) — supplies the relative path (P0)
- Outbound: TemplateTree — existence/regular-file check and real path resolution (P0)
- External: filesystem realpath and file-existence checks only (P0)

**Contracts**: Service [ ] / API [ ] / Event [ ] / Batch [ ] / State [ ]

##### Service Interface
```
resolve(relativePath: string) -> Result<AbsolutePath, ResolveError>
```
- Preconditions: `relativePath` came from the `-t`/`--template` argument.
- Postconditions: on success exactly one absolute path line is returned; on failure no
  path is returned.
- Invariants: returned path is absolute, real (symlinks resolved), inside the skill's
  `templates/` root, and identifies an existing regular file.
- Validation order: (1) argument present and not empty; (2) path is relative (does not
  start with `/`); (3) `realpath(join(root, relativePath))` stays inside `root`;
  (4) the target exists and is a regular file.
- Output: one line, the absolute path, no label, punctuation, or commentary.

**Implementation Notes**
- Integration: expressed as instructions in `SKILL.md`.
- Validation: each step failure maps to exactly one error contract below.
- Risks: symlink or `..` traversal — mitigated by realpath containment check before
  existence reporting.

#### ErrorContract (documented in `SKILL.md`)

| Field | Detail |
|-------|--------|
| Intent | Specify error messages so failures are unambiguous and never emit a path |
| Requirements | 4.1, 4.2, 4.5, 4.6 |

**Responsibilities & Constraints**
- Every error states what was wrong and never includes a filesystem path as a result.
- Unknown-template errors name the requested relative path and list all 16 available
  templates, one per line.

**Dependencies**
- Inbound: PathResolver — failure reasons (P0)
- Outbound: TemplateTree — canonical list of available template relative paths (P1)
- External: none

**Contracts**: Service [ ] / API [ ] / Event [ ] / Batch [ ] / State [ ]

##### Error Contract
| Condition | Error content | Path emitted |
|-----------|---------------|--------------|
| Missing flag or empty path | `ERROR: missing template path. Usage: /kiro-template -t <relative-path> (or --template)` | none |
| Absolute path given | `ERROR: template path must be relative: <requested>` | none |
| Path escapes `templates/` | `ERROR: template path escapes templates root: <requested>` | none |
| Target missing, directory, or unknown | `ERROR: unknown template: <requested>` followed by `Available templates:` and the 16 relative paths | none |

**Implementation Notes**
- Integration: error text is specified in `SKILL.md`; wording is fixed so callers can rely
  on the `ERROR:` prefix.
- Validation: verify the unknown-template error names the requested path and lists all 16
  entries.
- Risks: none material.

#### TemplateTree (`skills/kiro-template/templates/**`)

| Field | Detail |
|-------|--------|
| Intent | Own the 16 template files unchanged |
| Requirements | 1.1, 1.2, 1.3, 1.4, 3.3 |

**Responsibilities & Constraints**
- Authoritative copy of the templates; no edits to file content.
- Relative layout equals the original `.kiro/settings/templates/` layout.

**Dependencies**
- Inbound: PathResolver, ErrorContract — read-only access (P0)
- Outbound: none
- External: none

**Implementation Notes**
- Integration: file copy from the main checkout source during implementation.
- Validation: 16 files present; content byte-identical to source; no `.kiro/` folder in
  the branch.
- Risks: untracked source files — copy explicitly, do not rely on git.

## Error Handling

### Error Strategy
Fail fast with a fixed `ERROR:` line; never emit a path on failure; always list available
templates on unknown requests so the caller can self-correct.

### Error Categories and Responses
- **Usage errors** (4.5): missing flag or empty value → single usage line.
- **Input errors** (4.4): absolute path → rejection line naming the request.
- **Safety errors** (4.3): traversal or symlink escape → rejection line naming the request.
- **Not found errors** (4.1, 4.2): unknown or non-file target → error line plus the full
  list of 16 available templates.

### Monitoring
Not applicable; the skill is a stateless markdown contract.

## Testing Strategy
Repository has no test tooling; verification is manual evidence collection.

### Unit Tests (manual checks)
1. Invoke `/kiro-template -t specs/design.md`; confirm one line, absolute path, file
   exists (3.1, 3.4).
2. Invoke with `--template steering/tech.md`; confirm identical behavior (3.2).
3. Invoke with `specs/does-not-exist.md`; confirm `ERROR:` names the path, no path
   emitted, 16 templates listed (4.1, 4.2, 4.6).
4. Invoke with `../SKILL.md` and with `/etc/passwd`; confirm both are rejected with no
   path (4.3, 4.4).
5. Invoke with no flag or no path; confirm usage error (4.5).

### Integration Tests (manual checks)
1. Compare each of the 16 files under `skills/kiro-template/templates/` with the original
   `.kiro/settings/templates/` source using a content diff (1.1, 1.2, 1.4, 3.3).
2. Confirm the branch contains no `.kiro/settings/templates/` path (1.3).
3. Confirm `skills/kiro-template/SKILL.md` frontmatter has `name: kiro-template` and a
   description naming the invocation form (2.1, 2.2).
