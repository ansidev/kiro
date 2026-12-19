# Validation Loop Rules

## Purpose
Rules for orchestrating the validation loop in `kiro-validate-loop` skill.

## Loop Orchestration

### Iteration Flow
1. Check maxIterations limit at start of each iteration
2. Invoke Validation Invoker with type and spec
3. Parse output with Output Parser
4. If decision is PASS **and** there are zero critical items → format summary, return success
5. Otherwise (NO-GO, ambiguous, or PASS with critical items):
   - If this is the final allowed iteration → return MAX_ITERATIONS_EXCEEDED with the
     unresolved critical items listed
   - Otherwise invoke Fix Invoker with all findings (critical first), increment counter,
     repeat from step 1

### Max Iterations
- Default: 10 (configurable via --max-iterations)
- Checked at START of each iteration (iteration 1 checks before first validation)
- If exceeded: return MAX_ITERATIONS_EXCEEDED decision
- Fix is never invoked on the last allowed iteration, because the result could not be
  re-validated

## Output Parsing Patterns

### PASS Detection (ALL conditions required)
1. A PASS verdict pattern matches (case-insensitive):
   - "PASS" - standalone or in "DECISION: PASS"
   - "GO" - in "GO/NO-GO" or "Final Assessment: GO"
   - "✓" - checkmark indicating success
2. **AND** the validation result contains no critical issue, critical finding, or
   critical remediation

Both conditions must hold. A PASS verdict accompanied by any critical item is
**downgraded to NO-GO**; the loop continues so the next iteration addresses it.

### Critical Item Detection
Treat an item as critical when it appears in, or is labeled by, any of:
- Section headings: "Critical Issues", "Critical Findings", "Blockers",
  "Remediation Required", "Must Fix"
- Severity labels on a finding: `CRITICAL`, `BLOCKER`, `P0`, `SEV-1`, `MUST FIX`
- A remediation action attached to a critical finding

Empty sections (`None`, `No critical issues`, `N/A`, `—`) do NOT count. An empty
"Critical Issues" heading is not a blocker.

### NO-GO Detection
Match any of the following (case-insensitive):
- "NO-GO" - standalone or in "DECISION: NO-GO"
- "FAIL" - in "DECISION: FAIL" or "Validation Report: FAIL"
- "REJECTED" - in review verdict
- Any critical issue/finding/remediation present, even when the verdict reads PASS

### Default Behavior
- If neither PASS nor NO-GO patterns match → default to NO-GO (safe failure)
- Log warning when defaulting to NO-GO

## Findings Extraction

### Source Sections
Extract findings from these sections (in priority order):
1. "Critical Issues" - numbered or bulleted list
2. "Findings" - numbered or bulleted list
3. "Issues" - numbered or bulleted list
4. "Validation Report" - structured findings
5. "Review Verdict" - remediation items

### Extraction Rules
- Match bullet points (`- `, `* `) or numbered items (`1. `, `2. `)
- Include full text of each finding
- Preserve section context (e.g., "Critical Issues: ...")
- Critical findings are always extracted in full and are **never truncated**
- Non-critical findings are limited to the top 10 per iteration to avoid context overflow

## Fix Invocation

### Context Passing
- Pass findings as additional context to kiro-impl
- **All** critical findings must be included, unmodified and unabridged; never apply the
  top-10 limit to them
- Order findings critical-first so the next iteration addresses all of them
- Format: "Previous validation found: [findings]. Please address these issues."
- Use skill system's context mechanism

### Error Handling
- If kiro-impl fails: log error, continue loop (don't block)
- If kiro-impl times out: treat as NO-GO, continue loop

## Output Formatting

### Summary Mode (default)
```
Iteration N: DECISION - summary (X critical, Y non-critical)
  → Running kiro-impl to address findings...
```
Final: `✓ Validation loop completed successfully in N iterations` or `✗ Validation loop failed after N iterations`

When exiting on max iterations with critical items outstanding, list every unresolved
critical item below the failure line.

### Verbose Mode (--verbose)
- Full validation output each iteration
- Full kiro-impl output each iteration
- Detailed findings list with section headers

## Skill Integration

### Invocation Commands
- Validation: `/kiro-validate-{type} {spec}`
- Fix: `/kiro-impl {spec}`

### Skill System
- Uses agent's skill invocation mechanism
- Runs in current agent context
- Captures stdout/stderr for parsing