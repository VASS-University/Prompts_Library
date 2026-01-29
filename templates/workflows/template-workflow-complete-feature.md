---
ID: PR-WKF-WF-002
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

# Template: Complete Feature Workflow

## Purpose

Reusable template for executing complete agentic feature workflow: from ticket to PR ready.

## Workflow Structure

### PLAN

```
As a senior software architect, analyze this ticket and generate detailed plan.

TICKET:
[Complete title and description]

REQUIREMENTS:
- Functional: [list]
- Non-functional: [performance, security, etc.]

CONTEXT:
- Stack: [technologies]
- Architecture: [pattern]
- Patterns: [project patterns]

GENERATE PLAN WITH:
1. Requirements analysis
2. Solution design
3. Step-by-step implementation plan
4. Testing plan
5. Documentation plan
6. Risk identification
```

### ACT

```
Implement feature according to this plan:

[Paste generated plan]

Implement step by step. For each step:
1. Implement code
2. Generate tests
3. Update documentation
4. Verify integration
```

### OBSERVE

```
Validate implementation:

Checks:
- [ ] All tests pass
- [ ] Coverage >80%
- [ ] Linter without errors
- [ ] Follows original plan
- [ ] Meets requirements
```

### REFLECT

```
Reflect on implementation:

Issues found:
- [issue 1]
- [issue 2]

Refinements:
- [improvement 1]
- [improvement 2]

Generate corrected code.
```

---

**See**: `playbooks/workflows/complete-feature.md` for complete details

---

**Version**: 1.0
