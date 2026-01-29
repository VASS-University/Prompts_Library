---
ID: PR-DEV-PB-001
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

# Playbook: Complete Feature with Agentic Workflow

## Plan-Act-Observe-Reflect Process

### PLAN (10-15 min)
```
As a software architect, analyze this ticket and create detailed plan:

Ticket: [description]

Requirements:
- [requirement 1]
- [requirement 2]

Project context:
- Stack: [technologies]
- Patterns: [patterns used]
- Structure: [current structure]

Generate plan with:
1. Requirements analysis
2. Solution design (architecture, components)
3. Implementation plan (detailed steps)
4. Testing plan (what to test)
5. Documentation plan
6. Dependency identification
```

### ACT (60-120 min)
```
Implement feature according to generated plan.

Plan to follow:
[paste generated plan]

Implement step by step:
1. [Plan step 1]
2. [Plan step 2]
...

For each step:
- Generate code
- Generate corresponding tests
- Update documentation
- Verify integration
```

### OBSERVE (15-20 min)
```
Validate feature implementation:

Checks to perform:
1. Do all tests pass?
2. Coverage >80%?
3. Linter without errors?
4. Follows original plan?
5. Meets ticket requirements?

If there are issues, document them for REFLECT.
```

### REFLECT (10-15 min)
```
Reflect on implementation:

Issues found:
- [issue 1]
- [issue 2]

Necessary refinements:
- [improvement 1]
- [improvement 2]

Generate corrected code for identified issues.
Iterate until successful validation.
```

---

**Total time**: 2-3 hours  
**Deliverables**: Complete feature + tests + docs + PR ready
