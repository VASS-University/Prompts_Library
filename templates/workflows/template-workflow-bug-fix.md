---
ID: PR-WKF-WF-001
Area / Practice: Workflows
Subarea: Workflows
Maturity level: 🟡 Intermediate
Prompt type: Guide
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Template: Bug Fix Workflow

## Purpose

Reusable template for agentic workflow for complex bug resolution.

## Structure

### PLAN - Diagnosis

```
Analyze bug: [description]

CONTEXT:
- System: [description]
- Components: [list]
- Symptoms: [description]

GENERATE PLAN:
1. Possible hypotheses
2. Files to review
3. Debugging strategy
4. Tests to reproduce
```

### ACT - Investigation and Fix

```
Phase 1: Investigate
[Specific investigation prompt]

Phase 2: Reproduce
Create test that reproduces bug

Phase 3: Fix
Implement fix for identified problem
```

### OBSERVE

```
Validate fix:
- Reproduction test passes
- Existing tests pass
- No regressions
```

### REFLECT

```
Reflect:
- Is it the best solution?
- What did we learn?
- How to prevent similar issues?
```

---

**See**: `playbooks/workflows/agentic-bug-fix.md` for details

---

**Version**: 1.0
