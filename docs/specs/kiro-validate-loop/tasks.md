# Tasks: kiro-validate-loop

## Implementation Tasks

- [x] 1. Foundation: project structure and skill scaffolding
- [x] 1.1 Create skill directory structure
  - Create skills/kiro-validate-loop/ directory
  - Create skills/kiro-validate-loop/rules/ directory
  - Verify directory structure matches skill conventions
  - _Requirements: FR-001_

- [x] 1.2 Create validation loop rules file
  - Create rules/validation-loop.md with loop orchestration rules
  - Document output parsing patterns for PASS/NO-GO detection
  - Document findings extraction rules
  - _Requirements: FR-004_

- [x] 2. Core: CLI argument parsing and validation
- [x] 2.1 Implement CLI parser
  - Parse -t/--type (design|impl|gap) - required
  - Parse -s/--spec - required
  - Parse --max-iterations - optional, default null (unlimited)
  - Parse --verbose - optional flag
  - Validate required arguments present
  - Return structured config object or clear error message
  - _Requirements: FR-001, FR-002_

- [x] 3. Core: Loop orchestration components
- [x] 3.1 (P) Implement Loop Controller
  - Track iteration count starting at 1
  - Check maxIterations at start of each iteration
  - Return MAX_ITERATIONS_EXCEEDED when limit reached
  - Coordinate Validation Invoker, Output Parser, Fix Invoker
  - Return LoopResult with all iterations and final decision
  - _Boundary: Loop Controller_
  - _Requirements: FR-003, FR-005, FR-006, FR-007_

- [x] 3.2 (P) Implement Validation Invoker
  - Accept type (design|impl|gap) and spec name
  - Invoke corresponding kiro-validate-<type> skill via skill system
  - Capture full stdout/stderr output
  - Return raw output string
  - _Boundary: Validation Invoker_
  - _Requirements: FR-003_

- [x] 3.3 (P) Implement Output Parser
  - Detect PASS/GO in output (case-insensitive) → PASS decision
  - Detect NO-GO/FAIL in output (case-insensitive) → NO-GO decision
  - Default to NO-GO when decision ambiguous
  - Extract findings from "Critical Issues", "Findings", "Issues" sections
  - Return structured ValidationDecision with decision, findings, rawOutput
  - _Boundary: Output Parser_
  - _Requirements: FR-004_

- [x] 3.4 (P) Implement Fix Invoker
  - Accept spec name and findings array
  - Invoke kiro-impl skill with findings passed as context
  - Wait for kiro-impl completion
  - Handle kiro-impl errors gracefully
  - _Boundary: Fix Invoker_
  - _Requirements: FR-006_

- [x] 3.5 (P) Implement Output Formatter
  - Format iteration summary (default): "Iteration N: DECISION - summary"
  - Format verbose output (--verbose): full validation + fix output
  - Format final summary with iteration count and outcome
  - _Boundary: Output Formatter_
  - _Requirements: FR-008_

- [x] 4. Integration: Main skill entry point
- [x] 4.1 Create SKILL.md with full skill definition
  - Define name: kiro-validate-loop
  - Define description for discovery
  - Wire all components: CLI parser → Loop Controller → formatters
  - Include usage examples in instructions
  - Define error handling and safety fallbacks
  - _Requirements: FR-001, FR-002, FR-003, FR-005, FR-007, FR-008_

- [x] 4.2 Wire components in skill execution flow
  - Parse args → validate → runLoop → format output
  - Handle parse errors with clear messages
  - Handle loop completion/failure with appropriate exit codes
  - _Requirements: FR-001, FR-002, FR-003, FR-005, FR-007_

- [x] 5. Validation: testing and verification
- [x] 5.1 Create unit tests for CLI parser
  - Test valid args parsing: -t design -s myspec --max-iterations 5 --verbose
  - Test missing type error: -s myspec (no -t)
  - Test invalid type error: -t invalid -s myspec
  - Test missing spec error: -t design (no -s)
  - Test default maxIterations (null) and verbose (false)
  - _Requirements: FR-001, FR-002_

- [x] 5.2 Create unit tests for Output Parser
  - Test PASS detection: output contains "PASS" or "GO"
  - Test NO-GO detection: output contains "NO-GO" or "FAIL"
  - Test ambiguous output defaults to NO-GO
  - Test findings extraction from Critical Issues section
  - Test findings extraction from Findings section
  - _Requirements: FR-004_

- [x] 5.3 Create integration test for validation loop
  - Test PASS on first iteration
  - Test NO-GO then PASS on second iteration
  - Test max iterations exceeded (--max-iterations 2, never PASS)
  - Verify LoopResult structure matches spec
  - _Requirements: FR-003, FR-005, FR-006, FR-007_

- [x] 5.4 Verify skill loads and executes
  - Test skill discovery: /skill:kiro-validate-loop appears
  - Test help output: kiro-validate-loop --help shows usage
  - Test end-to-end with mock validation skill
  - _Requirements: FR-001, FR-003, FR-008_

---

*Generated on 2026-11-25T17:00:00Z*