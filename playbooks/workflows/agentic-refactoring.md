---
ID: PR-REF-PB-001
Area / Practice: Refactoring
Subarea: Playbooks
Maturity level: 🔴 Advanced
Prompt type: Guide
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Playbook: Agentic Refactoring

## Plan-Act-Observe-Reflect Workflow for Refactoring

### PLAN - Analysis and Planning

```
Analyze code for refactoring: [module/function]

CURRENT CODE:
[Paste code or reference]

REFACTORING OBJECTIVES:
- [Objective 1: improve readability]
- [Objective 2: reduce complexity]
- [Objective 3: improve maintainability]

GENERATE REFACTORING PLAN:
1. Current code analysis (issues, complexity, debt)
2. Specific refactoring objectives
3. Step-by-step strategy (incremental refactoring)
4. Existing tests that validate behavior
5. Validation plan after each step
6. Risks and mitigations
```

### ACT - Incremental Execution

**Principle**: Refactor in small steps, validating after each one.

**Step 1: Small improvement**
```
Refactor: [specific small change]
- Example: Improve variable name X to descriptive_name
- Maintain exact behavior
- Tests must keep passing
```

**Step 2: Extraction**
```
Extract [specific logic] to separate function/method:
- Name: [descriptive name]
- Responsibility: [what it does]
- Maintain exact behavior
```

**Step 3: Reorganization**
```
Reorganize structure:
- [Specific change]
- Maintain functionality
```

**Continue step by step...**

### OBSERVE - Continuous Validation

After EACH step:
```
Validate refactoring step [N]:

1. Do all tests pass?
2. Is behavior maintained?
3. Is improvement achieved (readability, complexity)?
4. Are there no regressions?
```

If something fails:
```
REFLECT: Issue in step [N]
- What went wrong?
- How to correct?
- Revert or adjust?
```

### REFLECT - Iteration

```
Reflect on refactoring:

Achieved improvements:
- [Improvement 1]
- [Improvement 2]

Issues found:
- [Issue 1 and solution]

Next steps:
- [Next step or refinement]
```

---

## Golden Rules

1. **Tests first**: Always have passing tests
2. **Small steps**: Incremental changes
3. **Validate constantly**: After each step
4. **Revert quickly**: If something fails, revert immediately

---

**Typical time**: 2-4 hours depending on code size

---

**Version**: 1.0
