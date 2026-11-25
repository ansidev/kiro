# Validation Loop Rules

## Purpose
Rules for orchestrating the validation loop in `kiro-validate-loop` skill.

## Loop Orchestration

### Iteration Flow
1. Check maxIterations limit at start of each iteration
2. Invoke Validation Invoker with type and spec
3. Parse output with Output Parser
4. If PASS → format summary, return success
5. If NO-GO → invoke Fix Invoker, increment counter, repeat from step 1

### Max Iterations
- Default: 10 (configurable via --max-iterations)
- Checked at START of each iteration (iteration 1 checks before first validation)
- If exceeded: return MAX_ITERATIONS_EXCEEDED decision

## Output Parsing Patterns

### PASS Detection
Match any of the following (case-insensitive):
- "PASS" - standalone or in "DECISION: PASS"
- "GO" - in "GO/NO-GO" or "Final Assessment: GO"
- "✓" - checkmark indicating success

### NO-GO Detection
Match any of the following (case-insensitive):
- "NO-GO" - standalone or in "DECISION: NO-GO"
- "FAIL" - in "DECISION: FAIL" or "Validation Report: FAIL"
- "REJECTED" - in review verdict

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
- Limit to top 10 findings per iteration to avoid context overflow

## Fix Invocation

### Context Passing
- Pass findings as additional context to kiro-impl
- Format: "Previous validation found: [findings]. Please address these issues."
- Use skill system's context mechanism

### Error Handling
- If kiro-impl fails: log error, continue loop (don't block)
- If kiro-impl times out: treat as NO-GO, continue loop

## Output Formatting

### Summary Mode (default)
```
Iteration N: DECISION - summary
  → Running kiro-impl to address findings...
```
Final: `✓ Validation loop completed successfully in N iterations` or `✗ Validation loop failed after N iterations`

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