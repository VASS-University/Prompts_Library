---
ID: PR-DEV-PB-002
Area / Practice: Development
Subarea: Playbooks
Maturity level: 🔴 Advanced
Prompt type: Guide
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Playbook: Agentic Bug Fix

## Plan-Act-Observe-Reflect Workflow for Bug Fix

### PLAN - Assisted Diagnosis

```
Analyze reported bug: [description]

CONTEXT:
- System: [description]
- Involved services: [list]
- Symptoms: [description]
- Frequency: [always/occasional/sporadic]

GENERATE DIAGNOSIS PLAN:
1. Possible hypotheses (top 3-5)
2. Files/code to review
3. Logs/data to analyze
4. Tests needed to reproduce
5. Step-by-step debugging strategy
```

### ACT - Investigation and Fix

**Phase 1: Investigation**
```
Review code looking for [specific hypothesis]:
- [File 1]: Look for [specific pattern]
- [File 2]: Verify [specific behavior]
- [File 3]: Analyze [specific logic]

Where is the problem? What is causing [symptom]?
```

**Phase 2: Reproduce**
```
Create test that reproduces the bug:
- Necessary conditions
- Test must fail demonstrating bug
- Must be deterministic or probabilistic
```

**Phase 3: Fix**
```
Implement fix for [identified problem]:
- Solution: [description]
- Ensure: [requirements]
- Maintain: [functionality that should not change]

Fix must make reproduction test pass.
```

### OBSERVE - Validation

```
Validate fix:

1. Does reproduction test pass?
2. Do existing tests pass?
3. Are there no regressions?
4. Is the fix robust?
5. Are edge cases considered?
```

### REFLECT - Refinement

```
Reflect on fix:
- Is it the best solution?
- Is there a better way?
- What did we learn?
- How to prevent similar issues?
```

---

**Typical time**: 2-4 hours depending on complexity

---

**Version**: 1.0
