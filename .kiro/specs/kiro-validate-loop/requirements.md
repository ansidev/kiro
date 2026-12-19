# Requirements: kiro-validate-loop

## Project Description
The kiro-* skills do not include looping validation to run kiro-validate-* skills. We need a new skill that runs a validation loop until PASS.

Suggested skill name: kiro-validate-loop

Invocation: kiro-validate-loop -t/--type [design|impl|gap] -s/--spec <spec>

Inputs:
- type (required): design | impl | gap
- spec (required): spec name

Workflow:
1. Parse inputs.
2. Stop immediately and respond to user if any required input is missing.
3. Depending on type and spec, execute loop:
   3.1. Invoke kiro-validate-<type> <spec>. Once finished, go to 3.2.
   3.2. If result is PASS, break the loop. Otherwise, address all findings, and repeat 3.1.

## Requirements

### Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-001 | Parse CLI arguments: --type (design|impl|gap), --spec (required), --max-iterations (optional), --verbose (optional) | High |
| FR-002 | Validate required inputs are provided; exit with clear error if missing | High |
| FR-003 | Invoke corresponding kiro-validate-<type> <spec> skill | High |
| FR-004 | Parse validation output for PASS/NO-GO decision and extract findings, including critical issues/findings/remediations | High |
| FR-005 | On PASS: exit successfully with summary | High |
| FR-006 | On NO-GO: extract findings, invoke kiro-impl <spec> with findings as context | High |
| FR-007 | Track iteration count, respect --max-iterations limit | Medium |
| FR-008 | Output summary per iteration; full output with --verbose | Medium |
| FR-009 | PASS requires both a PASS verdict and zero critical issues/findings/remediations; a PASS verdict containing critical items is downgraded to NO-GO | High |
| FR-010 | On NO-GO (including PASS-with-critical-items), the next iteration must address all critical items; all critical items are passed to the fix step untruncated, unless --max-iterations is exceeded | High |

### Non-Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| NFR-001 | Must not modify existing kiro-validate-* skills | High |
| NFR-002 | Must work with existing skill invocation patterns | High |
| NFR-003 | Must respect kiro-impl's review modes | Medium |
| NFR-004 | Iteration state is per-invocation (no persistent storage) | Low |

## Acceptance Criteria

- [ ] Skill invokes as `kiro-validate-loop -t design -s my-spec`
- [ ] Missing required args produces clear error message
- [ ] Loop runs validation → fix → validation until PASS
- [ ] PASS is only reported when the verdict is PASS and no critical issue/finding/remediation remains
- [ ] A PASS verdict with critical items is downgraded to NO-GO and the next iteration addresses all of them
- [ ] Every critical item is passed to the fix step untruncated
- [ ] Exiting on max iterations lists any unresolved critical items
- [ ] --max-iterations stops loop after N iterations
- [ ] --verbose shows full validation output each iteration
- [ ] Summary mode shows PASS/NO-GO + key findings per iteration
- [ ] kiro-impl is invoked with findings context on NO-GO

---

*Generated on 2026-11-25T16:15:00Z*