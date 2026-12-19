# Research: kiro-validate-loop

## Research Questions
1. How do existing kiro-validate-* skills output PASS/NO-GO decisions?
2. How does kiro-impl accept findings context for auto-fix?
3. What skill invocation mechanism should be used?

## Findings

### Validation Skill Output Analysis
Examined three existing validation skills:
- **kiro-validate-design**: Outputs "GO/NO-GO decision with rationale" in Final Assessment section
- **kiro-validate-gap**: Outputs "Analysis Summary" with next steps guidance
- **kiro-validate-impl**: Outputs "DECISION: GO | NO-GO | MANUAL_VERIFY_REQUIRED" in Validation Report

**Common patterns**: All use explicit PASS/GO or NO-GO/FAIL terminology in structured output sections.

### kiro-impl Integration
kiro-impl is invoked as `/kiro-impl <spec> [tasks]`. It reads tasks.md and implements tasks. For auto-fix, findings need to be passed as context - likely through skill system's context mechanism or by updating tasks.md with fix tasks.

### Skill Invocation Mechanism
Skills are invoked through the agent's skill system using `/skill:name` syntax. The skill instructions execute in the current agent context.

## Alternatives Considered

| Approach | Pros | Cons | Decision |
|----------|------|------|----------|
| Subagent orchestration (Approach C) | Survives context limits, parallelizable | Complex, overkill for this use case | Rejected |
| Structured loop in main agent (Approach B) | Simple, observable, sufficient | Limited by context window | Chosen |
| Simple loop with string parsing (Approach A) | Simplest | Fragile parsing | Rejected |

## Design Decisions

1. **Output parsing**: Match "PASS"/"GO" for success, "NO-GO"/"FAIL" for failure. Default to NO-GO on ambiguity for safety.
2. **Findings extraction**: Look for "Critical Issues", "Findings", "Issues" sections in validation output.
3. **Fix invocation**: Pass findings as additional context to kiro-impl via skill system.
4. **Iteration state**: In-memory only, no persistence needed.
5. **Max iterations default**: 10 (configurable via --max-iterations).

## References
- kiro-validate-design SKILL.md: /Users/ansidev/.pi/agent/skills/kiro-validate-design/SKILL.md
- kiro-validate-gap SKILL.md: /Users/ansidev/.pi/agent/skills/kiro-validate-gap/SKILL.md
- kiro-validate-impl SKILL.md: /Users/ansidev/.pi/agent/skills/kiro-validate-impl/SKILL.md
- kiro-impl SKILL.md: /Users/ansidev/.pi/agent/skills/kiro-impl/SKILL.md

---

*Generated on 2026-11-25T16:30:00Z*