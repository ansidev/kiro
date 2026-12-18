# Requirements Document

## Introduction
`kiro-template` is a skill that owns the spec/steering template files of this skill
repository and resolves a requested relative template path into the absolute real
filesystem path of the existing template file, so an agent can read the template content
without depending on a per-project `docs/settings/templates/` copy.

## Boundary Context
- **In scope**: the kiro-template skill definition, storage of the 16 template files
  inside that skill, the path lookup contract, and the error behavior for missing,
  unknown, malformed, or unsafe requests.
- **Out of scope**: migrating other Kiro skills off `docs/settings/templates/...`,
  copying templates into consuming projects, adding a bundled resolver script or CLI,
  editing template content, and updating repository-level documentation (AGENTS.md,
  README.md).
- **Adjacent expectations**: other Kiro skills keep their current template references in
  this feature; no behavior of spec or steering phases changes.

## Requirements

### Requirement 1: Template Ownership and Layout
**Objective:** As a skill maintainer, I want the template files to live inside the
kiro-template skill, so that template lookup no longer depends on a per-project
`docs/settings/templates/` folder.

#### Acceptance Criteria
1. The kiro-template skill shall contain all 16 template files under its own
   `templates/` directory.
2. The repository shall preserve the original relative layout of the templates,
   including `specs/...`, `steering/...`, and `steering-custom/...` paths.
3. The repository shall not retain a `.kiro/settings/templates/` directory once the
   feature is complete.
4. The repository shall keep the content of every moved template file identical to its
   original content.

### Requirement 2: Skill Definition and Invocation
**Objective:** As an agent, I want a kiro-template skill that documents how to request a
template, so that I can ask for a template by its relative name without guessing.

#### Acceptance Criteria
1. The kiro-template skill definition shall declare the skill name `kiro-template`.
2. The skill description shall name the trigger surface for resolving template paths and
   the invocation form `/kiro-template -t/--template <relative-path>`.
3. The skill documentation shall document the invocation syntax with both the `-t` and
   `--template` flags.
4. The skill documentation shall document the resolution rules, the output format, and
   the error behavior.
5. When the skill is invoked with a relative template path, the skill shall interpret
   that path relative to its own `templates/` directory.

### Requirement 3: Path Resolution and Output
**Objective:** As an agent, I want the resolved absolute path as the only output, so that
I can read the template file directly in the next step.

#### Acceptance Criteria
1. When `/kiro-template -t <relative-path>` names an existing template file, the
   kiro-template skill shall output the absolute real filesystem path of that file and
   nothing else.
2. When the `--template` flag is used instead of `-t`, the kiro-template skill shall
   produce the same resolution and output behavior.
3. When the requested template exists, the resolved path shall identify an existing file
   whose content matches the original template content.
4. The kiro-template skill shall return a single-line path output with no added
   commentary, labels, or formatting.

### Requirement 4: Error Handling and Path Safety
**Objective:** As a skill maintainer, I want unsafe or unknown template requests to fail
clearly, so that callers never act on a fabricated or out-of-root path.

#### Acceptance Criteria
1. If the requested relative path does not match an existing template file, then the
   kiro-template skill shall report an error naming the requested path and shall not
   output any filesystem path.
2. If the requested relative path does not match an existing template file, then the
   kiro-template skill shall list the available templates that the caller can request.
3. If the requested relative path resolves outside the skill's `templates/` directory,
   then the kiro-template skill shall reject the request with an error and shall not
   output any filesystem path.
4. If the requested relative path is an absolute path, then the kiro-template skill shall
   reject the request with an error and shall not output any filesystem path.
5. If the invocation omits the template path or omits the `-t`/`--template` flag, then the
   kiro-template skill shall report a usage error naming the invocation form and shall not
   output any filesystem path.
6. The kiro-template skill shall never fabricate, normalize, or guess a filesystem path
   for a template that does not exist.
