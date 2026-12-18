# Implementation Plan

- [ ] 1. Copy the 16 template files into the new skill's template tree
  - Create `skills/kiro-template/templates/` and preserve the original layout: `specs/` (6 files), `steering/` (3 files), `steering-custom/` (7 files)
  - Copy content verbatim from the main checkout at `~/projects/personal/agent-skills/kiro/.kiro/settings/templates/`; do not edit any template file. The source files are untracked, so copy them explicitly rather than relying on git
  - The branch must contain no `.kiro/settings/templates/` path; do not modify the main checkout's untracked `.kiro/` folder
  - Leave template content untouched — no reformatting, no placeholder edits
  - Observable completion: `find skills/kiro-template/templates -type f | wc -l` returns 16, the `specs/`, `steering/`, and `steering-custom/` subdirectories exist, and a recursive diff against the source directory reports no differences
  - _Boundary: TemplateTree_
  - _Requirements: 1.1, 1.2, 1.3, 1.4_

- [ ] 2. Define the kiro-template skill
- [ ] 2.1 Create `skills/kiro-template/SKILL.md` with valid frontmatter
  - Frontmatter contains only `name: kiro-template` and a `description` that names the template-path trigger surface and the invocation form `/kiro-template -t/--template <relative-path>`
  - Body is self-contained: no references to other skills' files or to `docs/settings/templates/...`
  - Observable completion: the file exists, `name` equals the directory name, and a reader can tell from the description alone when to invoke the skill
  - _Requirements: 2.1, 2.2_

- [ ] 2.2 Document the invocation and path resolution contract
  - Document the argument grammar for both `-t` and `--template`, and state that the path is interpreted relative to the skill's own `templates/` root (`specs/design.md` and `./specs/design.md` are equivalent)
  - Document the ordered path validation: path must be relative, resolved real path must stay inside `templates/`, target must exist and be a regular file
  - Document the output contract: exactly one line containing the absolute real path, no label, punctuation, or commentary
  - Argument-presence failures belong to the error contract in 2.3; reference it instead of restating it
  - Observable completion: SKILL.md documents the grammar, the validation order, and the single-line output contract
  - _Requirements: 2.3, 2.4, 2.5, 3.1, 3.2, 3.4_

- [ ] 2.3 Document the error contract
  - Owns all usage errors: missing `-t`/`--template` flag, missing value, empty value
  - Owns absolute-path rejection, traversal rejection, and unknown-template errors; the unknown-template error names the requested relative path and lists exactly the 16 canonical template relative paths from `design.md`
  - State that no filesystem path is emitted on any failure and that a path is never fabricated or guessed
  - Same file as 2.2; perform this edit after 2.2 so the two contracts stay consistent
  - Observable completion: SKILL.md contains the four fixed `ERROR:` forms (usage, absolute path, escaping path, unknown template) with the available-template list
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

- [ ] 3. Verify template parity, skill definition, and resolver behavior
- [ ] 3.1 Verify template parity and layout
  - Confirm 16 files exist, the `specs/`, `steering/`, `steering-custom/` layout matches the source, and a recursive content diff against `.kiro/settings/templates/` is empty
  - Confirm no `.kiro/settings/templates/` path exists in the branch
  - Observable completion: recorded diff output is empty and the file count is 16
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 3.3_

- [ ] 3.2 Verify the skill definition and documented contracts
  - Confirm frontmatter has `name: kiro-template` plus a description naming the `/kiro-template -t/--template` form, and that the body documents grammar, resolution rules, output contract, and error contract
  - Observable completion: each documented contract can be pointed at by section in SKILL.md
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_

- [ ] 3.3 Verify resolution behavior
  - Positive: `/kiro-template -t specs/design.md` and `--template steering/tech.md` each print one absolute line; read the printed path and confirm its content matches the original template
  - Negative: an unknown path, `../SKILL.md`, `/etc/passwd`, a missing flag, and `-t` with no value each produce the documented error and print no path
  - Because the skill is not installed in this worktree, simulate the documented steps directly against `skills/kiro-template/templates/` and record the commands used
  - Observable completion: every positive check returns an existing file path and every negative check returns the matching `ERROR:` line with no path
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_
