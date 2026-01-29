---
ID: PR-DEV-GP-001
Area / Practice: Development
Subarea: Golden Paths
Maturity level: 🟡 Intermediate
Prompt type: Guide
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Golden Path: Implement New Feature with Copilot

## Purpose

This golden path describes the step-by-step process to implement a new feature using GitHub Copilot consciously and effectively, from planning to final commit.

## When to Use This Path

- ✅ Implement new functionality from scratch
- ✅ Add new endpoint/method to existing system
- ✅ Create new module or component
- ✅ Significantly extend existing functionality

## Estimated Duration

**Time with Copilot**: 2-4 hours (depending on complexity)  
**Time without Copilot**: 4-8 hours (estimate, varies significantly)

---

## Phase 1: Planning and Design (15-30 min)

### Step 1.1: Understand Requirements

**Tasks:**
- [ ] Read ticket/requirement completely
- [ ] Identify inputs, outputs, business rules
- [ ] Identify edge cases and necessary validations
- [ ] Identify dependencies with existing code

**Output:**
- Brief document with clarified requirements
- Use case list
- Edge case list

### Step 1.2: Explore Existing Code

**Tasks:**
- [ ] Explore related modules/files
- [ ] Identify project patterns and conventions
- [ ] Identify functions/classes you can reuse
- [ ] Open related files in VS Code (context for Copilot)

**Use Copilot to explore:**
```python
# Explain how this module [module_name] works
# What patterns does it use? What conventions does it follow?
# How is the code structured?
```

**Output:**
- Key files open in VS Code
- Notes on patterns and conventions
- List of reusable code

### Step 1.3: Design Structure

**Tasks:**
- [ ] Define what functions/classes you need
- [ ] Define interfaces/contracts (data types)
- [ ] Define file structure

**Use Copilot to help:**
```python
# Design structure for feature [feature_name]
# 
# I need:
# - Function for [responsibility 1]
# - Function for [responsibility 2]
# - Class for [responsibility 3]
# 
# What structure would follow project patterns?
```

**Output:**
- Planned code structure
- List of functions/classes with responsibilities

---

## Phase 2: Implementation with CLEAR Prompting (60-120 min)

### Step 2.1: Create Base File with CLEAR Prompt

**Tasks:**
1. Create new file: `feature_name.py`
2. Write complete CLEAR prompt as comment at beginning:

```python
"""
Module: [Module Name]

Context: [Description of problem it solves, business domain]

Main Functionality:
- [Function 1]: [What it does]
- [Function 2]: [What it does]

Patterns and Conventions:
- Follow structure of [similar module]
- Use [specific framework/library]
- Follow conventions of [standard]

Usage Examples:
- [Concrete example 1]
- [Concrete example 2]
"""

# Now implement functions using individual CLEAR prompts
```

### Step 2.2: Implement Main Function

**For each function, follow this process:**

#### 2.2.1: Write Complete CLEAR Prompt

```python
# Implement function [function_name]
# 
# Context: [Why it exists, what problem it solves]
# 
# Language: Python 3.10+, type hints, PEP 8, use [specific libraries]
# 
# Examples:
#   function_name(input1, input2) -> output1
#   function_name(input3, input4) -> output2
# 
# Assumptions:
#   - [Assumption 1]
#   - [Assumption 2]
#   - [Do not assume that...]
# 
# Returns:
#   type: [What it returns, format]
# 
# Raises:
#   ValueError: If [condition]
#   TypeError: If [condition]
def function_name(param1: type, param2: type) -> type:
    ...
```

#### 2.2.2: Let Copilot Generate Implementation

- ✅ Wait for Copilot suggestion
- ✅ **DO NOT accept immediately**
- ✅ Review the suggestion

#### 2.2.3: Review and Refine

**Review checklist:**
- [ ] Is the logic correct?
- [ ] Does it handle mentioned edge cases?
- [ ] Does it follow project conventions?
- [ ] Does it have type hints?
- [ ] Is it well documented?

**If not optimal:**
- Refine the prompt
- Add more examples
- Specify more details
- Request regeneration

#### 2.2.4: Iterate Until Getting Correct Code

Repeat 2.2.2 and 2.2.3 until code is satisfactory.

### Step 2.3: Implement Auxiliary Functions

**Repeat process 2.2 for each necessary auxiliary function.**

**Tip:** Use main function context to help Copilot:
```python
# Implement auxiliary function for [purpose]
# This function will be used by main_function_name for [what]
# Should follow same pattern as [similar existing function]
```

### Step 2.4: Add Validations and Error Handling

**Use Copilot to improve:**
```python
# Improve function [name] by adding:
# - Input validation (types, ranges, formats)
# - Appropriate error handling
# - Descriptive error messages
# - Throw appropriate exceptions
```

---

## Phase 3: Unit Tests (45-90 min)

### Step 3.1: Create Test File

**Create:** `test_feature_name.py`

### Step 3.2: Generate Tests with Copilot

**Write complete prompt:**
```python
# Generate complete unit test suite for [module/function]
# 
# Context: I need to validate functionality of [description]
# 
# Cases to cover:
# 1. Basic successful case: [input] -> [expected output]
# 2. Edge case 1: [description]
# 3. Edge case 2: [description]
# 4. Error case 1: [what error, what input]
# 5. Error case 2: [what error, what input]
# 
# Requirements:
# - Use pytest
# - Function names: test_[case_description]
# - Target coverage: >90%
# - Independent tests
# - Use fixtures if applicable
# 
# Examples of specific cases:
# - test_basic_successful_case()
# - test_case_with_limit_values()
# - test_error_with_invalid_input()
import pytest
from module_name import function_name

def test_...():
    ...
```

### Step 3.3: Execute and Validate Tests

```bash
# Execute tests
pytest test_feature_name.py -v

# See coverage
pytest --cov=module_name test_feature_name.py

# See detailed coverage
pytest --cov=module_name --cov-report=html test_feature_name.py
```

**Tasks:**
- [ ] All tests pass
- [ ] Coverage >80% (ideal >90%)
- [ ] Tests are readable and maintainable

### Step 3.4: Add Missing Tests

**If coverage is missing, use Copilot:**
```python
# Generate additional tests to cover these cases:
# - [Uncovered case 1]
# - [Uncovered case 2]
# - Integration cases if applicable
```

---

## Phase 4: Refinement and Improvements (30-60 min)

### Step 4.1: Generated Code Review

**Review checklist:**
- [ ] Is there duplicate code that can be extracted?
- [ ] Are names descriptive?
- [ ] Is the structure clear and maintainable?
- [ ] Does it follow PEP 8 (or project standards)?
- [ ] Is documentation complete?

### Step 4.2: Refactoring with Copilot

**If you find improvements:**
```python
# Refactor this function to:
# - Extract magic constant [constant_name]
# - Improve variable name [variable] to [better_name]
# - Simplify complex logic
# - Improve overall readability
```

### Step 4.3: Optimization (Optional)

**If optimization is needed:**
```python
# Optimize this function for better performance:
# - [What to optimize specifically]
# - Maintain readability
# - Add comments explaining optimization
```

---

## Phase 5: Security Audit (15-30 min)

### Step 5.1: Security Checklist

**Use complete checklist:** `checklists/ai-security.md`

**Critical verifications:**
- [ ] No hardcoded credentials or secrets
- [ ] No sensitive data
- [ ] Adequate input validation
- [ ] Secure error handling (does not expose information)
- [ ] No common vulnerabilities (SQLi, XSS, etc.)

### Step 5.2: Verification Tools

```bash
# Python
bandit -r module_name/

# Dependencies
safety check
pip-audit
```

### Step 5.3: Fix Found Issues

**If you find issues, use Copilot to fix:**
```python
# Fix security issue: [description]
# - [Specific change 1]
# - [Specific change 2]
# Maintain functionality, only improve security
```

---

## Phase 6: Documentation (15-30 min)

### Step 6.1: Improve Docstrings

**Use Copilot to generate complete docstrings:**
```python
# Generate complete docstring in Google/NumPy format for function [name]
# Include: description, args, returns, raises, usage examples
```

### Step 6.2: Module Documentation

**If necessary, create README:**
```markdown
# Generate README for module [name]
# Include: purpose, installation, basic usage, examples, API reference
```

---

## Phase 7: Integration and Commit (15 min)

### Step 7.1: Verify Integration

**Tasks:**
- [ ] Code integrates correctly with existing code
- [ ] Does not break existing tests
- [ ] Linter passes without errors
- [ ] Formatter applied correctly

### Step 7.2: Final Commit

**Suggested commit message:**
```
feat: [brief feature description]

- Implements [main function]
- Adds [specific functionality]
- Includes tests with coverage >80%
- Complete documentation

[Ticket/Issue: #123]
```

**Final verifications:**
- [ ] Code completely reviewed
- [ ] All tests pass
- [ ] Security verified
- [ ] Documentation complete
- [ ] Ready for PR

---

## Complete Final Checklist

Before considering the feature complete:

### Functionality
- [ ] Feature implemented according to requirements
- [ ] All use cases covered
- [ ] Edge cases handled
- [ ] Validations implemented

### Quality
- [ ] Complete unit tests (>80% coverage)
- [ ] All tests pass
- [ ] Code follows standards (PEP 8, etc.)
- [ ] Type hints included
- [ ] Complete documentation

### Security
- [ ] Security audit completed
- [ ] No known vulnerabilities
- [ ] No sensitive data
- [ ] Adequate input validation

### Integration
- [ ] Integrates correctly with existing code
- [ ] Does not break existing functionality
- [ ] Linter/formatter passes
- [ ] Ready for code review

---

## Troubleshooting

### Problem: Copilot doesn't understand context

**Solution:**
- Open more related files in VS Code
- Add more context to prompt
- Break down problem into smaller steps
- Provide more specific examples

### Problem: Generated code has bugs

**Solution:**
- Refine prompt with more details
- Add edge case examples
- Write tests first then request implementation
- Iterate and refine multiple times

### Problem: Code doesn't follow project conventions

**Solution:**
- Add existing code examples to prompt
- Explicitly specify conventions
- Review and adjust manually afterwards
- Use formatter/linter to correct

---

## Success Metrics

### Time
- **With Copilot**: 2-4 hours (complete feature)
- **Without Copilot**: 4-8 hours (estimate)

### Quality
- Test coverage: >80%
- Bugs found in code review: <2 critical
- Security: 0 critical vulnerabilities

### Adoption
- Uses CLEAR prompting: ✅
- Reviews code before accepting: ✅
- Tests generated with Copilot: ✅
- Security audit: ✅

---

## Related Resources

- `promptpacks/python/basic/fundamentals.md` - Base prompts
- `checklists/ai-security.md` - Security checklist
- `playbooks/ai-code-review.md` - AI-assisted code review

---

**Version**: 1.0  
**Last update**: 2026-01-15  
**Level**: Basic (Level 1)  
**Total estimated time**: 3-6 hours
