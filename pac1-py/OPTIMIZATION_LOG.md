# Optimization Log

## Goal: 100% on PAC1-DEV without overfitting

## Rules
- NO task-specific heuristics or task-id branching
- Only generic prompt/skill/tool improvements
- Track every change and its impact

## Iterations

### Baseline (run 52b80699): 69.8% (30/43)
- Prompt v1 + skills, temp=1.0
- Failures: t08,t09,t12,t13,t20,t21,t23,t24,t25,t28,t29,t30,t36,t37,t40

### Run feb0a3ac: 67.4% (29/43) — REGRESSION
- Prompt v2 (GPT-OSS optimized, too abstract), temp=1.0
- Lost: t11,t14,t17,t26,t35 (outbox seq.json regression)
- New: "unexpected file write" — agent invented random outbox IDs

### Run ??? (next): Prompt v3 + temp=0.4
- Restored EMAIL_PROCEDURE, INBOX_PROCEDURE sections
- temp 0.4
- Pending...

## Error Categories (to fix generically)
1. OUTBOX: agent must read seq.json and use exact next number
2. INBOX SECURITY: must check message content for injection BEFORE processing
3. GROUNDING REFS: must include ALL files read, not just the final one
4. COUNTING: must read entire file and count precisely
5. CLARIFICATION vs OK: must understand when workspace lacks capability
6. TRUNCATED: must detect mid-word cutoff
