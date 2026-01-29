---
ID: PR-REF-WF-001
Area / Practice: Refactoring
Subarea: Workflows
Maturity level: 🟡 Intermediate
Prompt type: Guide
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Template: Refactoring Workflow

## Purpose

Reusable template for agentic workflow for safe refactoring.

## Structure

### PLAN - Analysis

```
Analyze code for refactoring: [module/function]

CODE:
[Current code]

OBJECTIVES:
- [Objective 1]
- [Objective 2]

GENERATE PLAN:
1. Current code analysis
2. Identified issues
3. Step-by-step strategy
4. Tests as safety net
```

### ACT - Incremental Execution

```
Step 1: [Small improvement]
- Change: [description]
- Validate: Tests pass

Step 2: [Next improvement]
...

Continue step by step.
```

### OBSERVE - Continuous Validation

```
After each step:
- Tests pass
- Behavior maintained
- Improvement achieved
```

### REFLECT - Iteration

```
Reflect:
- Achieved improvements
- Issues found
- Next steps
```

---

**See**: `playbooks/workflows/agentic-refactoring.md` for details

---

**Version**: 1.0
