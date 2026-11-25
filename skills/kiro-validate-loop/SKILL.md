---
name: kiro-validate-loop
description: "Run validation loop until PASS: kiro-validate-loop -t/--type [design|impl|gap] -s/--spec <spec> [--max-iterations N] [--verbose]"
---

# Validation Loop Skill

<background_information>
- **Mission**: Automate the iterative validation cycle — run a validation skill, parse PASS/NO-GO, on NO-GO invoke kiro-impl to address findings, repeat until PASS or max iterations.
- **Success Criteria**:
  - CLI parses required args (--type, --spec) and optional args (--max-iterations, --verbose)
  - Loop runs validation → fix → re-validate until PASS
  - Respects --max-iterations safety limit
  - Outputs summary by default, verbose with --verbose
</background_information>

<instructions>

## Core Task
Execute validation loop for feature **$1** with validation type **$2** (design|impl|gap).

## Execution Steps

### 1. Parse CLI Arguments
Parse the following arguments from the invocation:
- `-t, --type` (required): `design` | `impl` | `gap`
- `-s, --spec` (required): spec name (directory under docs/specs/)
- `--max-iterations` (optional): number, default 10, null/0 = unlimited
- `--verbose` (optional): flag, default false

If required args missing, exit with clear error message.

### 2. Validate Inputs
- Type must be one of: design, impl, gap
- Spec must exist as directory under docs/specs/
- Max-iterations must be positive integer if provided

### 3. Run Validation Loop
Execute the loop with the following flow:

```
iteration = 1
while true:
  if maxIterations and iteration > maxIterations:
    return MAX_ITERATIONS_EXCEEDED
  
  output = invokeValidation(type, spec)
  decision, findings = parseValidationOutput(output)
  
  if decision == PASS:
    formatSummary(iterations)
    return SUCCESS
  
  if decision == NO-GO:
    invokeFix(spec, findings)
    iteration += 1
    continue
```

### 4. Output Formatting
- **Summary (default)**: "Iteration N: DECISION - key findings" per iteration, final summary
- **Verbose (--verbose)**: Full validation output + full kiro-impl output each iteration

## Component Specifications

### CLI Parser
```typescript
interface LoopConfig {
  type: 'design' | 'impl' | 'gap';
  spec: string;
  maxIterations: number | null;
  verbose: boolean;
}

function parseArgs(args: string[]): Result<LoopConfig, string>
```

### Loop Controller
```typescript
interface IterationResult {
  iteration: number;
  validationOutput: string;
  decision: 'PASS' | 'NO-GO';
  findings: string[];
}

interface LoopResult {
  success: boolean;
  iterations: IterationResult[];
  finalDecision: 'PASS' | 'NO-GO' | 'MAX_ITERATIONS_EXCEEDED';
}

function runLoop(config: LoopConfig): Promise<LoopResult>
```

### Validation Invoker
```typescript
function invokeValidation(type: string, spec: string): Promise<string>
```

### Output Parser
```typescript
interface ValidationDecision {
  decision: 'PASS' | 'NO-GO';
  findings: string[];
  rawOutput: string;
}

function parseValidationOutput(output: string, type: string): ValidationDecision
```

### Fix Invoker
```typescript
function invokeFix(spec: string, findings: string[]): Promise<void>
```

### Output Formatter
```typescript
function formatIteration(result: IterationResult, verbose: boolean): string
function formatSummary(loopResult: LoopResult, verbose: boolean): string
```

## Parsing Rules (from rules/validation-loop.md)

### PASS Patterns
- "PASS" (case-insensitive)
- "GO" in "GO/NO-GO" or "Final Assessment: GO"
- "✓" checkmark

### NO-GO Patterns
- "NO-GO" (case-insensitive)
- "FAIL" in "DECISION: FAIL"
- "REJECTED" in review verdict

### Default
- Ambiguous output → NO-GO (safe failure)

### Findings Extraction
- From sections: "Critical Issues", "Findings", "Issues", "Validation Report", "Review Verdict"
- Extract bullet/numbered items
- Limit to top 10 per iteration

## Error Handling
- Missing required args → exit with usage message
- Invalid type → exit with error
- Spec not found → exit with error
- Validation skill invocation fails → treat as NO-GO
- Fix invocation fails → log, continue loop
- Max iterations exceeded → exit with MAX_ITERATIONS_EXCEEDED

## Testing
- Unit tests for CLI parser (valid args, missing args, invalid args)
- Unit tests for Output Parser (PASS/NO-GO detection, findings extraction)
- Integration test for full loop (PASS first iter, NO-GO then PASS, max iter exceeded)
- Verify skill loads and executes via /skill:kiro-validate-loop

## Safety & Fallback
- **Infinite loop protection**: Default max-iterations = 10
- **Safe failure**: Ambiguous output defaults to NO-GO
- **No persistent state**: Iteration state is per-invocation only
- **Graceful degradation**: Fix failures don't block loop continuation

</instructions>

## Tool Guidance
- **Read first**: Load spec, rules, and any referenced skills before implementation
- **Grep if needed**: Search codebase for skill invocation patterns
- **Write last**: Generate skill file only after complete implementation

## Output Description
Provide output in English with:
1. **Status**: Confirm skill created at `skills/kiro-validate-loop/SKILL.md`
2. **Components**: CLI Parser, Loop Controller, Validation Invoker, Output Parser, Fix Invoker, Output Formatter
3. **Testing**: Unit tests + integration test approach
4. **Next Action**: Ready for use via `/kiro-validate-loop -t <type> -s <spec>`

## Safety & Fallback

### Error Scenarios
- **Invalid Arguments**: Clear error message with usage
- **Skill Not Found**: Report which validation skill failed to invoke
- **Spec Missing**: Report spec directory not found
- **Parse Failure**: Default to NO-GO, log warning

### Next Phase
- Run `/kiro-validate-loop -t design -s <spec>` to test
- Run `/kiro-validate-loop -t impl -s <spec>` to test
- Run `/kiro-validate-loop -t gap -s <spec>` to test
</skill>