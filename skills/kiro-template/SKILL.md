---
name: kiro-template
description: Resolve a Kiro spec or steering template name to the absolute real path of the template file this skill owns. Use before reading any template (specs/design.md, specs/init.json, specs/requirements.md, specs/tasks.md, steering/tech.md, steering-custom/*.md, and the rest) so the agent reads the real file instead of a per-project docs/settings/templates copy. Invoke as /kiro-template -t <relative-path> (also --template).
---

# Template Path Resolver

<background_information>
This skill owns the 16 spec and steering templates that Kiro skills read. It performs one
job: turn a relative template path into the absolute real filesystem path of the existing
template file, so the caller can read that file in the next step.

The skill returns a path only. It never returns template content, never copies templates
into a consuming project, and never edits a template.
</background_information>

<instructions>

## Invocation

```text
/kiro-template -t <relative-path>
/kiro-template --template <relative-path>
```

- `-t` and `--template` are equivalent. Accept exactly one of them.
- `<relative-path>` is a single relative path, interpreted against this skill's
  `templates/` root. `specs/design.md` and `./specs/design.md` are the same request.
- The path is always relative to `templates/`, never to the current working directory and
  never to a consuming project.

## Templates root

The root is the `templates/` directory that sits next to this `SKILL.md`:

1. Take the absolute real path of the directory containing this `SKILL.md`.
2. Join `templates/` to it. That is the root.
3. Never hardcode a machine-specific prefix, never use `$PWD`, and never fall back to
   `<project>/docs/settings/templates/`.

## Resolution Rules

Validate in this order and stop at the first failure:

1. **Presence**: a template flag was supplied and its value is non-empty. Failure →
   usage error.
2. **Relative**: the value is not absolute (does not start with `/` or a drive prefix).
   Failure → absolute-path error.
3. **Containment**: resolve the real path of `root` joined with the value. The resolved
   path must be `root` itself or a path inside `root` after resolving `..` segments and
   symlinks. Failure → escaping-path error.
4. **Existence**: the resolved path exists and is a regular file (not a directory).
   Failure → unknown-template error.

Only a request that passes all four checks produces a path.

## Output

On success, output exactly one line: the absolute real path of the template file.

```text
/absolute/path/to/skills/kiro-template/templates/specs/design.md
```

- No label, prefix, bullet, quotes, or trailing commentary.
- No second line, no trailing explanation, no "here is the path" preamble.
- The caller reads that file next; nothing else is added.

## Errors

Every failure outputs an error and **no filesystem path**. Never fabricate, normalize, or
guess a path for a template that does not exist.

```text
ERROR: missing template path. Usage: /kiro-template -t <relative-path> (or --template)
```

```text
ERROR: template path must be relative: <requested-value>
```

```text
ERROR: template path escapes templates root: <requested-value>
```

```text
ERROR: unknown template: <requested-value>
Available templates:
specs/design.md
specs/init.json
specs/requirements-init.md
specs/requirements.md
specs/research.md
specs/tasks.md
steering/product.md
steering/structure.md
steering/tech.md
steering-custom/api-standards.md
steering-custom/authentication.md
steering-custom/database.md
steering-custom/deployment.md
steering-custom/error-handling.md
steering-custom/security.md
steering-custom/testing.md
```

- Use the usage error when the flag or its value is missing or empty.
- Use the absolute-path error for any absolute path, including paths that would exist.
- Use the escaping-path error when the resolved path leaves `templates/`, for example
  `../SKILL.md`.
- Use the unknown-template error for anything else that is not an existing regular file,
  including a directory such as `specs`, and include the requested value verbatim.
- The available-template list is the canonical set of this skill's templates. Keep it in
  sync with the files under `templates/` whenever a template is added, renamed, or
  removed.

## Out of Boundary

- Do not read or summarize template content; the caller reads the returned path.
- Do not copy templates into a consuming project.
- Do not edit, create, or delete template files.
- Do not rewrite other Kiro skills' `docs/settings/templates/...` references.

</instructions>

## Safety & Fallback

- **Template folder missing**: report that `templates/` is missing next to `SKILL.md` and
  emit no path.
- **Ambiguous request**: when more than one path or more than one flag is supplied, emit
  the usage error instead of picking one.
- **Multiple matches**: there are none; resolution is an exact file lookup, so never fall
  back to a nearest-name match that would return a different template.
