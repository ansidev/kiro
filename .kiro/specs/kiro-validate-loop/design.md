# Design: kiro-validate-loop

## Overview
A new skill `kiro-validate-loop` that automates the iterative validation cycle: run a validation skill (`kiro-validate-design`, `kiro-validate-gap`, or `kiro-validate-impl`), parse its PASS/NO-GO output, and on NO-GO invoke `kiro-impl` to address findings, then repeat until PASS or max iterations reached.

## Goals / Non-Goals

### Goals
- CLI entry point: `kiro-validate-loop -t <type> -s <spec> [--max-iterations N] [--verbose]`
- Automate validate → fix → re-validate loop
- Support all three validation types: design, impl, gap
- Clear iteration summary output (PASS/NO-GO + key findings)
- Respect max-iterations safety limit

### Non-Goals
- Modify existing validation skills
- Implement new validation logic
- Persistent state across sessions
- Cross-spec validation coordination

## Boundary Commitments

### What This Spec Owns
- CLI argument parsing and validation
- Loop orchestration and state management (iteration count, max-iterations)
- Invocation of `kiro-validate-<type> <spec>` skills
- Output parsing for PASS/NO-GO decision
- Invocation of `kiro-impl <spec>` with findings context on NO-GO
- Output formatting (summary vs verbose)

### Out of Boundary
- Validation criteria or logic (owned by kiro-validate-* skills)
- Implementation fix logic (owned by kiro-impl)
- Skill system internals (invocation mechanism, agent context)
- Persistent storage of iteration history

### Allowed Dependencies
- **Internal**: `kiro-validate-design`, `kiro-validate-gap`, `kiro-validate-impl`, `kiro-impl` skills
- **External**: None (uses existing skill invocation infrastructure)

### Revalidation Triggers
- Changes to validation skill output format (PASS/NO-GO parsing)
- Changes to kiro-impl invocation interface
- New validation types added to kiro system

## Architecture

### Component Diagram
```mermaid
graph LR
    CLI[CLI Parser] --> Loop[Loop Controller]
    Loop --> Validate[Validation Invoker]
    Validate --> Parse[Output Parser]
    Parse -->|PASS verdict + 0 critical items| Format[Output Formatter]
    Format --> ExitPass[Exit: PASS]
    Parse -->|NO-GO or any critical item| Fix[Fix Invoker]
    Fix --> Loop
```

### Component Summary

| Component | Domain | Intent | Requirements | Key Dependencies | Contracts |
|-----------|--------|--------|--------------|------------------|-----------|
| CLI Parser | Entry | Parse and validate CLI args | FR-001, FR-002 | — | — |
| Loop Controller | Orchestration | Manage iteration state, loop flow, max-iterations, PASS gating | FR-003, FR-005, FR-006, FR-007, FR-009 | — | — |
| Validation Invoker | Integration | Invoke kiro-validate-<type> skill | FR-003 | kiro-validate-* skills | Skill invocation |
| Output Parser | Analysis | Detect PASS/NO-GO and critical items in validation output | FR-004, FR-009 | — | — |
| Fix Invoker | Integration | Invoke kiro-impl with all findings (critical first) | FR-006, FR-010 | kiro-impl skill | Skill invocation |
| Output Formatter | Presentation | Format iteration summary/verbose output | FR-008 | — | — |

### Dependencies

| Dependency | Direction | Type | Criticality | Notes |
|------------|-----------|------|-------------|-------|
| kiro-validate-design | Outbound | Skill | P0 | Required for --type design |
| kiro-validate-gap | Outbound | Skill | P0 | Required for --type gap |
| kiro-validate-impl | Outbound | Skill | P0 | Required for --type impl |
| kiro-impl | Outbound | Skill | P0 | Required for auto-fix on NO-GO |

## File Structure Plan
```
skills/kiro-validate-loop/
  SKILL.md
  rules/
    validation-loop.md
```

## Components & Interfaces

### 1. CLI Parser
**Intent**: Parse and validate command-line arguments for the skill.

**Requirements**: FR-001, FR-002

**Interface**:
```typescript
interface LoopConfig {
  type: 'design' | 'impl' | 'gap';
  spec: string;
  maxIterations: number | null;  // null = unlimited
  verbose: boolean;
}

function parseArgs(args: string[]): Result<LoopConfig, string>
```

**Error Envelope**:
```typescript
interface ParseError {
  code: 'MISSING_TYPE' | 'INVALID_TYPE' | 'MISSING_SPEC' | 'INVALID_MAX_ITERATIONS';
  message: string;
}
```

### 2. Loop Controller
**Intent**: Orchestrate the validation loop with iteration tracking and max-iterations enforcement.

**Requirements**: FR-003, FR-005, FR-006, FR-007

**Interface**:
```typescript
interface IterationResult {
  iteration: number;
  validationOutput: string;
  decision: 'PASS' | 'NO-GO';
  findings: string[];
  criticalFindings: string[];
}

interface LoopResult {
  success: boolean;
  iterations: IterationResult[];
  finalDecision: 'PASS' | 'NO-GO' | 'MAX_ITERATIONS_EXCEEDED';
  unresolvedCritical: string[];
}

function runLoop(config: LoopConfig): Promise<LoopResult>
```

**Implementation Notes**:
- Iteration counter starts at 1
- Each iteration:
  1. Check maxIterations limit → if exceeded, return MAX_ITERATIONS_EXCEEDED
  2. Invoke Validation Invoker
  3. Parse output with Output Parser
  4. If decision is PASS **and** `criticalFindings` is empty: format summary, return success
  5. Otherwise (NO-GO, ambiguous, or PASS downgraded because critical items remain):
     - If this is the final allowed iteration → return MAX_ITERATIONS_EXCEEDED with
       `unresolvedCritical` populated
     - Else invoke Fix Invoker with all findings (critical first), increment counter, repeat
- maxIterations checked at START of each iteration (iteration 1 checks before first validation)
- A PASS verdict alone never ends the loop; the critical-item gate must also be clear

### 3. Validation Invoker
**Intent**: Invoke the appropriate kiro-validate-<type> skill and capture its output.

**Requirements**: FR-003

**Interface**:
```typescript
interface ValidationInvocation {
  type: 'design' | 'impl' | 'gap';
  spec: string;
}

function invokeValidation(invocation: ValidationInvocation): Promise<string>
```

**Integration Notes**:
- Uses skill system invocation: `/kiro-validate-${type} ${spec}`
- Captures full stdout/stderr for parsing

### 4. Output Parser
**Intent**: Parse validation skill output to determine PASS/NO-GO and extract findings.

**Requirements**: FR-004

**Interface**:
```typescript
interface ValidationDecision {
  decision: 'PASS' | 'NO-GO';
  findings: string[];
  criticalFindings: string[];
  rawOutput: string;
}

function parseValidationOutput(output: string, type: string): ValidationDecision
```

**Parsing Logic**:
- Look for "PASS" or "GO" in output (case-insensitive) → candidate PASS
- Look for "NO-GO" or "FAIL" in output (case-insensitive) → NO-GO
- Detect critical items from section headings ("Critical Issues", "Critical Findings",
  "Blockers", "Remediation Required", "Must Fix") and severity labels (`CRITICAL`,
  `BLOCKER`, `P0`, `SEV-1`, `MUST FIX`); empty sections do not count
- A candidate PASS is downgraded to NO-GO when any critical item is detected
- Extract findings from sections like "Critical Issues", "Findings", "Issues";
  critical findings are never truncated, non-critical findings cap at top 10
- Default to NO-GO if decision cannot be determined

### 5. Fix Invoker
**Intent**: Invoke kiro-impl with findings context to address validation failures.

**Requirements**: FR-006

**Interface**:
```typescript
interface FixInvocation {
  spec: string;
  findings: string[];
}

function invokeFix(invocation: FixInvocation): Promise<void>
```

**Integration Notes**:
- Invokes `/kiro-impl ${spec}` with findings passed as context
- All critical findings are passed untruncated and ordered first, so the next iteration
  addresses every one of them
- Respects kiro-impl's review mode (uses existing skill behavior)
- Runs synchronously, waits for completion

### 6. Output Formatter
**Intent**: Format iteration results for user consumption.

**Requirements**: FR-008

**Interface**:
```typescript
interface FormatOptions {
  verbose: boolean;
}

function formatIteration(result: IterationResult, options: FormatOptions): string
function formatSummary(loopResult: LoopResult, options: FormatOptions): string
```

**Summary Format** (default):
```
Iteration 1: NO-GO - 3 critical issues found
  → Running kiro-impl to address findings...
Iteration 2: PASS - All validations passed
✓ Validation loop completed successfully in 2 iterations
```

**Verbose Format** (--verbose):
- Full validation output each iteration
- Full kiro-impl output each iteration
- Detailed findings list

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| FR-001 | CLI arg parsing | CLI Parser | parseArgs | — |
| FR-002 | Input validation | CLI Parser | parseArgs | — |
| FR-003 | Validation invocation | Validation Invoker | invokeValidation | Loop → Validate |
| FR-004 | Output parsing | Output Parser | parseValidationOutput | Validate → Parse |
| FR-005 | PASS exit | Loop Controller | runLoop | Parse → Exit |
| FR-006 | Fix invocation | Fix Invoker | invokeFix | Parse (NO-GO) → Fix → Loop |
| FR-007 | Max iterations | Loop Controller, Max Iteration Guard | runLoop | Loop → Guard |
| FR-008 | Output formatting | Output Formatter | formatIteration, formatSummary | All → Output |
| FR-009 | Critical-item PASS gate | Output Parser, Loop Controller | parseValidationOutput, runLoop | Parse → Gate → Exit |
| FR-010 | Critical items reach fix step | Fix Invoker, Loop Controller | invokeFix, runLoop | Parse → Fix → Loop |

## Testing Strategy

| Test Item | Component | Requirement | Description |
|-----------|-----------|-------------|-------------|
| Parse valid args | CLI Parser | FR-001 | -t design -s myspec --max-iterations 5 --verbose |
| Parse missing type | CLI Parser | FR-002 | -s myspec (no -t) → error |
| Parse invalid type | CLI Parser | FR-002 | -t invalid -s myspec → error |
| Parse missing spec | CLI Parser | FR-002 | -t design (no -s) → error |
| PASS on first iteration | Loop Controller | FR-003, FR-005 | Validation returns PASS immediately |
| NO-GO then PASS | Loop Controller | FR-003, FR-006 | First NO-GO, fix, second PASS |
| Max iterations exceeded | Loop Controller | FR-007 | --max-iterations 2, never PASS |
| PASS detection | Output Parser | FR-004 | Output contains "PASS" |
| NO-GO detection | Output Parser | FR-004 | Output contains "NO-GO" |
| PASS with critical item downgraded | Output Parser | FR-009 | Output says PASS but lists a Critical Issue → NO-GO |
| Empty critical section ignored | Output Parser | FR-009 | "Critical Issues: None" → PASS allowed |
| Critical findings untruncated | Fix Invoker | FR-010 | 12 critical findings → all 12 passed to fix |
| Findings extraction | Output Parser | FR-004 | Extract bullet points from Critical Issues |
| Summary output format | Output Formatter | FR-008 | Default format matches spec |
| Verbose output format | Output Formatter | FR-008 | --verbose includes full output |

## Security Considerations
- No external input processing beyond CLI args
- Skill invocation uses existing trusted infrastructure
- No file system writes beyond skill's own directory

## Performance Targets
- Loop overhead: <100ms per iteration (excluding validation/fix execution)
- Memory: constant regardless of iteration count

## Open Questions / Risks
1. **Output parsing reliability**: Validation skills may change output format. Mitigation: parse multiple patterns, default to NO-GO on ambiguity.
2. **kiro-impl interaction**: Fix invocation must pass findings effectively. Mitigation: use skill context mechanism, test with real validation outputs.
3. **Infinite loop protection**: max-iterations default should be reasonable (e.g., 10).
4. **Stale critical items**: a PASS verdict may still carry critical findings. Mitigation: hard gate — PASS is rejected while any critical item remains, and all critical items are forwarded to the fix step.

---

*Generated on 2026-11-25T16:30:00Z*