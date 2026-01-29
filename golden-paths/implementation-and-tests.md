---
ID: PR-QA-GP-001
Area / Practice: Testing and Quality
Subarea: Golden Paths
Maturity level: 🟡 Intermediate
Prompt type: Guide
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Golden Path: Simultaneous Implementation + Tests

## Purpose

Optimized process to implement code and generate tests simultaneously using AI, reducing total time and improving coverage.

## When to Use

- Implement new functionality
- Add features to existing modules
- Extend APIs or endpoints

---

## Process

### Phase 1: Preparation (10 min)

1. **Open files simultaneously:**
   - Implementation file (e.g.: `feature.py`)
   - Test file (e.g.: `test_feature.py`)
   - Related file if exists (e.g.: `models.py`)

2. **Create context:**
   ```markdown
   # .copilot-context/feature.md
   Feature: [name]
   Requirements: [list]
   Patterns: [patterns to follow]
   ```

### Phase 2: Implementation + Tests (60-90 min)

**Key technique**: Write in both files alternately.

#### Step 1: Write function with CLEAR prompt

In `feature.py`:
```python
# Implement function [name]
# [Complete CLEAR prompt]
def function_name(...):
    ...
```

#### Step 2: Immediately write test

In `test_feature.py` (while Copilot suggests implementation):
```python
# Test for function_name
# Cases: basic, edge case 1, edge case 2, error
def test_function_name_basic():
    ...
```

**Copilot will see both files and suggest related code and tests.**

#### Step 3: Iterate simultaneously

- Accept code suggestion → Copilot suggests related test
- Accept test suggestion → Copilot improves code to pass it
- Continue until function is complete

### Phase 3: Simultaneous Validation (15 min)

```bash
# Execute tests in watch mode
pytest test_feature.py -w

# While tests run, refine code and tests
# See immediate feedback
```

### Phase 4: Refinement (20 min)

Use AI to improve both:
```python
# Improve feature.py and test_feature.py simultaneously:
# - Add edge cases
# - Improve coverage
# - Optimize code
```

---

## Advantages

- **Reduced time**: 2-3 hours vs. 4-5 hours sequential
- **Better coverage**: Tests generated alongside code
- **Synchronization**: Code and tests always aligned

---

**Version**: 1.0
