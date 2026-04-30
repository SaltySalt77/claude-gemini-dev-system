# Shared — Inter-Agent Communication

This directory is the **async communication channel** between agents.
All files in this directory MUST be written in **English** for token efficiency.

## Communication Protocol

### Review ↔ Result Loop

```
Reviewer (Gemini #2)              Implementer (Claude Code)
       │                                    │
       ├─ creates review_YYYY_MM_DD.md ────→│
       │                                    ├─ reads review
       │                                    ├─ applies fixes
       │←── creates result_YYYY_MM_DD.md ───┤
       ├─ reads result                      │
       ├─ verifies fixes                    │
       └─ (optional) creates follow-up ────→│
```

### File Naming

| File | Author | Purpose |
|------|--------|---------|
| `review_YYYY_MM_DD.md` | Reviewer (Gemini #2) | Runtime review report |
| `result_YYYY_MM_DD.md` | Implementer (Claude Code) | Fix report responding to review |
| `review_YYYY_MM_DD_v2.md` | Reviewer | Follow-up if result is insufficient |
| `result_YYYY_MM_DD_v2.md` | Implementer | Response to follow-up |

When multiple reviews occur on the same date, append version suffix: `_v2`, `_v3`, etc.

### File Format — review_*.md

```markdown
# Review Report — YYYY-MM-DD
> Reviewer: Gemini CLI #2
> Scope: {files or modules reviewed}
> Platform: {target OS / runtime}

## Critical
1. [{file}:{line}] {problem description}
   - checklist: {item number, e.g. 2-1}
   - cause: {why this is a problem}
   - fix: {specific fix suggestion}

## Warning
1. [{file}:{line}] {problem description}
   - checklist: {item number}
   - cause:
   - fix:

## Info
1. [{file}:{line}] {note}

## Summary
- critical: {N}
- warning: {N}
- info: {N}
```

### File Format — result_*.md

```markdown
# Result Report — YYYY-MM-DD
> Implementer: Claude Code
> Responding to: review_YYYY_MM_DD.md

## Applied Fixes

### Critical
1. [{file}:{line}] {what was fixed}
   - review item: Critical #1
   - change: {description of code change}
   - status: fixed | deferred | wontfix
   - reason: {if deferred or wontfix, explain why}

### Warning
1. [{file}:{line}] {what was fixed}
   - review item: Warning #1
   - change:
   - status:

## Deferred Items
{list items not fixed in this cycle with reasons}

## Summary
- fixed: {N}
- deferred: {N}
- wontfix: {N}
```

### Rules

1. **Language**: All communication in English. No exceptions.
2. **Immutability**: Once created, files are never modified. Corrections go in new files.
3. **Traceability**: Every result item must reference the original review item.
4. **Scope**: Only runtime/execution concerns. No design opinions or feature suggestions.
5. **Cleanup**: Files older than 30 days may be archived to `temporary/` by the human.

### How to Trigger

Tell the Reviewer agent:
```
Read REVIEWER.md, then review the code and write your report to
project-docs/shared/review_YYYY_MM_DD.md
```

Tell the Implementer agent:
```
Read project-docs/shared/review_YYYY_MM_DD.md,
apply fixes, then write your report to
project-docs/shared/result_YYYY_MM_DD.md
```
