# Brief: kiro-validate-loop

## Problem
The kiro-* skills include three validation skills (`kiro-validate-design`, `kiro-validate-gap`, `kiro-validate-impl`) but no automated way to run them iteratively until they pass. Users must manually re-run validation, address findings, and re-validate — a tedious loop that should be automated.

## Current State
- Three validation skills exist, each invoked as `/kiro-validate-<type> <spec>`
- Each outputs PASS/NO-GO with findings
- No skill orchestrates the "validate → fix → re-validate" cycle
- Users manually invoke skills in sequence

## Desired Outcome
A new skill `kiro-validate-loop` that:
1. Takes required inputs: `--type design|impl|gap` and `--spec <spec-name>`
2. Runs the corresponding `kiro-validate-<type> <spec>` in a loop
3. On PASS: exits successfully
4. On FAIL: invokes `kiro-impl <spec>` to address findings automatically, then repeats
5. Supports optional `--max-iterations` safety limit
6. Outputs summary by default, verbose with `--verbose`

## Approach
**Approach B: Structured loop in main agent**
- Parse CLI args (type, spec, max-iterations, verbose)
- Loop: invoke `kiro-validate-<type> <spec>` via skill system
- Parse output for PASS/NO-GO decision
- If NO-GO: extract findings, invoke `kiro-impl <spec>` with findings as context
- Track iteration count, respect max-iterations
- Output summary per iteration; full output with --verbose

## Scope
- **In**: CLI parsing, validation loop, auto-fix via kiro-impl, iteration tracking, PASS/NO-GO detection
- **Out**: New validation logic (reuses existing skills), complex orchestration, multi-spec coordination

## Boundary Candidates
- CLI argument parsing and validation
- Loop control and state management
- kiro-validate-* invocation and output parsing
- kiro-impl invocation with findings context
- Output formatting (summary vs verbose)

## Out of Boundary
- Modifying existing kiro-validate-* skills
- Implementing new validation criteria
- Cross-spec validation coordination
- Persistent state across sessions (beyond iteration count)

## Upstream / Downstream
- **Upstream**: Existing `kiro-validate-design`, `kiro-validate-gap`, `kiro-validate-impl`, `kiro-impl` skills
- **Downstream**: Users running validation loops; potential future skills that compose validation workflows

## Existing Spec Touchpoints
- **Extends**: None (new skill)
- **Adjacent**: All three kiro-validate-* skills and kiro-impl

## Constraints
- Must work with existing skill invocation patterns
- Must not modify existing validation skills
- Should respect kiro-impl's review modes
- Iteration state is per-invocation (no persistent storage needed)