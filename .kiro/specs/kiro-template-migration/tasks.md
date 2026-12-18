# Implementation Plan

- [x] 1. Relocate the existing kiro-template spec into `.kiro/specs/`
  - Move the tracked spec directory `docs/specs/kiro-template/` to `.kiro/specs/kiro-template/` with history preserved (`git mv`)
  - Remove the emptied `docs/specs/` directory so no spec artifacts remain under `docs/`
  - Keep the six moved spec files byte-identical to their previous revision
  - Done when `ls docs/specs` fails, `.kiro/specs/kiro-template/` contains `spec.json`, `brief.md`, `requirements.md`, `design.md`, `research.md`, and `tasks.md`, and `git status` reports the move as renames with no content diff
  - _Boundary: SpecArtifactLocation_
  - _Requirements: 4.1, 4.2, 4.3_

- [x] 2. Core: migrate template-reading skills to the `kiro-template` resolver
- [x] 2.1 (P) Migrate `kiro-spec-init` to resolve its two templates through `kiro-template`
  - Replace both template reads (spec metadata seed and requirements seed) with an instruction to resolve `specs/init.json` and `specs/requirements-init.md` through the `kiro-template` skill and read the returned absolute paths
  - Rewrite the template-missing entry so a resolver failure warns and continues with the inline fallback structure instead of reporting an error and telling the user to check repository setup
  - Touches only `skills/kiro-spec-init/SKILL.md`; no shared file with sibling tasks
  - Done when the skill names `kiro-template` with both relative paths, contains no project settings-folder template path, and its template-missing text warns with a fallback and names no repository-setup step
  - _Boundary: TemplateResolutionGuidance, TemplateErrorGuidance — skills/kiro-spec-init/SKILL.md_
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 2.1, 2.2, 2.3_

- [x] 2.2 (P) Migrate `kiro-spec-requirements` to resolve its template through `kiro-template`
  - Replace the requirements document template read with an instruction to resolve `specs/requirements.md` through the `kiro-template` skill and read the returned absolute path
  - Reword the template-missing fallback entry so it describes a resolver failure while keeping the inline fallback with warning
  - Touches only `skills/kiro-spec-requirements/SKILL.md`; no shared file with sibling tasks
  - Done when the skill names `kiro-template` with `specs/requirements.md`, contains no project settings-folder template path, and keeps the warn-plus-fallback guidance
  - _Boundary: TemplateResolutionGuidance, TemplateErrorGuidance — skills/kiro-spec-requirements/SKILL.md_
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 2.1, 2.2, 2.3_

- [x] 2.3 (P) Migrate `kiro-spec-design` to resolve its templates through `kiro-template`
  - Replace both document-structure and discovery-log template reads (context load and draft generation) with instructions to resolve `specs/design.md` and `specs/research.md` through the `kiro-template` skill and read the returned absolute paths
  - Update the closing note that names the design template and reword the template-missing error block so it describes a resolver failure while keeping the inline fallback with warning
  - Touches only `skills/kiro-spec-design/SKILL.md`; no shared file with sibling tasks
  - Done when the skill names `kiro-template` with both relative paths at every template site, contains no project settings-folder template path, and keeps the warn-plus-fallback guidance
  - _Boundary: TemplateResolutionGuidance, TemplateErrorGuidance — skills/kiro-spec-design/SKILL.md_
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 2.1, 2.2, 2.3_

- [x] 2.4 (P) Migrate `kiro-spec-tasks` to resolve its template through `kiro-template`
  - Replace the tasks template read with an instruction to resolve `specs/tasks.md` through the `kiro-template` skill and read the returned absolute path
  - Rewrite the Template/Rules Missing block so it describes a resolver failure, keeps the inline fallback with warning, and drops the settings-folder and repository-setup wording
  - Touches only `skills/kiro-spec-tasks/SKILL.md`; no shared file with sibling tasks
  - Done when the skill names `kiro-template` with `specs/tasks.md`, contains no project settings-folder template path, and keeps the warn-plus-fallback guidance
  - _Boundary: TemplateResolutionGuidance, TemplateErrorGuidance — skills/kiro-spec-tasks/SKILL.md_
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 2.1, 2.2, 2.3_

- [x] 2.5 (P) Migrate `kiro-spec-quick` to resolve its templates through `kiro-template`
  - Replace the template read list with instructions to resolve `specs/init.json` and `specs/requirements-init.md` through the `kiro-template` skill and read the returned absolute paths
  - Rewrite the Template Missing error scenario so it describes a resolver failure while keeping the inline fallback with warning
  - Touches only `skills/kiro-spec-quick/SKILL.md`; no shared file with sibling tasks
  - Done when the skill names `kiro-template` with both relative paths, contains no project settings-folder template path, and keeps the warn-plus-fallback guidance
  - _Boundary: TemplateResolutionGuidance, TemplateErrorGuidance — skills/kiro-spec-quick/SKILL.md_
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 2.1, 2.2, 2.3_

- [x] 2.6 (P) Migrate `kiro-steering` to resolve its steering templates through `kiro-template`
  - Replace the steering template load step with instructions to resolve `steering/product.md`, `steering/tech.md`, and `steering/structure.md` through the `kiro-template` skill and read the returned absolute paths
  - Touches only `skills/kiro-steering/SKILL.md`; no shared file with sibling tasks
  - Done when the skill names `kiro-template` with all three `steering/` relative paths and contains no project settings-folder template path
  - _Boundary: TemplateResolutionGuidance — skills/kiro-steering/SKILL.md_
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6_

- [x] 2.7 (P) Migrate `kiro-steering-custom` to resolve custom steering templates through `kiro-template`
  - Replace the folder check and conditional template load with instructions to resolve `steering-custom/<name>.md` through the `kiro-template` skill and read the returned absolute path
  - Keep the list of seven available custom steering templates, naming each by its `steering-custom/` relative path
  - Touches only `skills/kiro-steering-custom/SKILL.md`; no shared file with sibling tasks
  - Done when the skill names `kiro-template` for `steering-custom/<name>.md`, lists all seven names with their relative paths, and contains no project settings-folder template path
  - _Boundary: TemplateResolutionGuidance — skills/kiro-steering-custom/SKILL.md_
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6_

- [x] 3. (P) Clean stale per-project template wording from the `kiro-template` skill
  - Reword the frontmatter description and the resolution-root fallback sentence so neither names the obsolete per-project settings templates path
  - Delete the Out-of-Boundary bullet that declares rewriting other skills' template references out of scope
  - Leave the resolution rules, output contract, and error contract sections byte-identical
  - Done when the file contains no obsolete per-project path, the bullet is gone, the contract sections show no diff, and frontmatter still parses with the same key set
  - _Boundary: TemplateSkillWording — skills/kiro-template/SKILL.md_
  - _Requirements: 3.1, 3.2, 3.3, 6.3_

- [x] 4. Integration: align repository documentation with the `.kiro/` layout
- [x] 4.1 (P) Update `AGENTS.md` artifact layout and template source
  - Describe target-project specs and steering artifacts under `.kiro/specs/` and `.kiro/steering/`, and name the `kiro-template` skill as the template source
  - State the real missing-template behavior (warn and fall back) instead of claiming skills report an error rather than improvising
  - Remove every `docs/specs/`, `docs/steering/`, and `docs/settings/templates/` reference
  - Done when grepping `AGENTS.md` for those three paths returns nothing and the file names `kiro-template`
  - _Boundary: LayoutDocumentation — AGENTS.md_
  - _Requirements: 5.1, 5.2_

- [x] 4.2 (P) Update `README.md` project layout and skill catalog
  - Show the consuming-project layout using `.kiro/` paths and mention the `kiro-template` skill as the template source
  - Remove the `docs/` artifact paths from the layout block
  - Done when grepping `README.md` for `docs/specs/`, `docs/steering/`, and `docs/settings/templates/` returns nothing and the file names `kiro-template`
  - _Boundary: LayoutDocumentation — README.md_
  - _Requirements: 5.3, 5.4_

- [x] 5. Validation: prove the migration is complete and boundaries intact
- [x] 5.1 Verify every template-reading skill resolves through `kiro-template`
  - Sweep all `SKILL.md` files for leftover settings-folder template paths and record zero matches
  - Confirm each of the seven migrated skills names `kiro-template` with the relative paths listed in the design path table, and that every named relative path exists in the resolver's available-template list
  - Confirm template-missing guidance in the migrated skills keeps the warn-plus-inline-fallback behavior and contains no project settings-folder or repository-setup instruction
  - Confirm every edited `SKILL.md` keeps valid YAML frontmatter with its previous key set
  - Done when the sweep reports zero leftover template paths and every coverage check is recorded as evidence
  - _Depends: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 3_
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 2.1, 2.2, 2.3, 3.1, 3.3, 6.3_

- [x] 5.2 Verify spec locations, layout docs, and preserved boundaries
  - Confirm `.kiro/specs/kiro-template/` holds all six spec files and `.kiro/specs/kiro-template-migration/` holds its spec files, both tracked in git on the branch, and `docs/specs/` no longer exists
  - Confirm neither `AGENTS.md` nor `README.md` names the old `docs/` artifact paths and both name `kiro-template`
  - Confirm the diff touches no file under the prompt-template folder or the 16-template folder and adds no tooling or config files
  - Done when the check output is recorded as evidence with zero violations
  - _Depends: 1, 3, 4.1, 4.2_
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 5.1, 5.2, 5.3, 5.4, 6.1, 6.2, 6.4_
