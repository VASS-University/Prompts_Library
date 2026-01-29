---
ID: PR-REF-GP-001
Area / Practice: Refactoring
Subarea: Golden Paths
Maturity level: 🟡 Intermediate
Prompt type: Guide
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Golden Path: Safe Refactoring with Tests as Safety Net

## Purpose

Safe process for refactoring legacy code using existing tests as safety net, improving code without breaking functionality.

## When to Use

- Refactor legacy code
- Improve hard-to-maintain code
- Reduce complexity without changing behavior

---

## Process

### Phase 1: Baseline (15 min)

1. **Execute existing tests:**
   ```bash
   pytest test_module.py -v
   # ALL must pass - this is your baseline
   ```

2. **Document current state:**
   - What tests exist?
   - What do they cover?
   - What's missing?

3. **Open files:**
   - Code to refactor
   - Existing tests
   - Documentation (if exists)

### Phase 2: Incremental Refactoring (90-120 min)

**Principle**: Refactor in small steps, validating after each step.

#### Step 1: Small improvement

```python
# Refactor: Improve variable name X to descriptive_name
# Maintain exact behavior
# Tests must keep passing
```

1. Make small change
2. Execute tests immediately
3. If pass → Continue
4. If fail → Revert and adjust

#### Step 2: Extract function/method

```python
# Extract complex logic to separate function
# Maintain behavior
# Tests as validation
```

#### Step 3: Improve structure

Continue step by step, always validating.

### Phase 3: Update Tests (30 min)

While refactoring, improve tests:
```python
# Improve tests after refactoring:
# - Add discovered edge cases
# - Improve readability
# - Increase coverage if needed
```

### Phase 4: Documentation (15 min)

Update documentation with changes:
```markdown
# Document performed refactoring:
# - What was changed
# - Why it was changed
# - What improvements were achieved
```

---

## Golden Rules

1. **Tests first**: Always have passing tests before refactoring
2. **Small steps**: Incremental changes, not big refactorings
3. **Validate constantly**: Execute tests after each change
4. **Revert quickly**: If tests fail, revert immediately

---

**Version**: 1.0
