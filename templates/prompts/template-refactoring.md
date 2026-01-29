---
ID: PR-REF-RE-001
Area / Practice: Refactoring
Subarea: Refactoring
Maturity level: 🟡 Intermediate
Prompt type: Generation
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Template: Refactoring Prompt

## Purpose

Template for generating effective prompts when refactoring existing code, improving readability and maintainability without changing functionality.

## Base Template

```
Refactor [code/module/function] to improve [specific objective: readability/maintainability/performance]

CURRENT CODE:
[Code to refactor or file reference]

REFACTORING OBJECTIVES:
- [Objective 1: improve variable names]
- [Objective 2: reduce cyclomatic complexity]
- [Objective 3: extract functions/methods]
- [Objective 4: improve documentation]

CRITICAL REQUIREMENTS:
- ✅ Maintain EXACT functionality
- ✅ Existing tests must keep passing
- ✅ Do not change public API
- ✅ Do not change visible behavior

TESTS AS SAFETY NET:
- Test file: [path]
- Tests that validate behavior: [list of relevant tests]

SPECIFIC IMPROVEMENTS:
1. [Specific improvement 1]
   - What to change: [description]
   - Why: [reason]
   
2. [Specific improvement 2]
   - What to change: [description]
   - Why: [reason]

PATTERNS TO APPLY:
- [Pattern 1: extract function, rename, etc.]
- [Pattern 2: apply specific SOLID principle]

DO NOT CHANGE:
- [What should NOT change]
- [Specific constraints]

VALIDATION:
After refactoring:
- [ ] All tests pass
- [ ] Behavior is identical
- [ ] Code is more readable
- [ ] Complexity reduced
```

---

## Variations by Refactoring Type

### Improve Names Template

```
Refactor variable/function names in [code] to improve readability

CODE:
[Current code]

NAME CHANGES:
- [old_variable] → [new_variable] - [reason]
- [old_function] → [new_function] - [reason]

MAINTAIN:
- Exact functionality
- Tests passing
```

### Extract Function Template

```
Extract logic from [large function] to separate function

ORIGINAL FUNCTION:
[Large function code]

LOGIC TO EXTRACT:
[Specific code section]

NEW FUNCTION:
- Name: [descriptive_name]
- Parameters: [list]
- Return: [type]
- Responsibility: [what it does]

MAINTAIN:
- Exact functionality
- Existing tests pass
- Calls to original function keep working
```

### Reduce Complexity Template

```
Reduce cyclomatic complexity of [function/method]

CURRENT CODE:
[Code with high complexity]

CURRENT COMPLEXITY:
- [Measurement if available]
- Issues: [nested ifs, multiple returns, etc.]

OBJECTIVE:
- Reduce to complexity < [target number]
- Maintain exact functionality

STRATEGY:
- [Strategy 1: early returns]
- [Strategy 2: extract functions]
- [Strategy 3: simplify logic]
```

---

## Complete Usage Example

```
Refactor function process_order to improve readability and reduce complexity

CURRENT CODE:
def process_order(data):
    x = data.get('items')
    y = data.get('customer')
    if x:
        if y:
            z = 0
            for i in x:
                z += i.get('price', 0) * i.get('qty', 0)
            if z > 0:
                if y.get('type') == 'premium':
                    z = z * 0.9
                return {'total': z, 'status': 'ok'}
            else:
                return {'error': 'invalid'}
        else:
            return {'error': 'no customer'}
    else:
        return {'error': 'no items'}

OBJECTIVES:
- Improve variable names (x, y, z are not descriptive)
- Reduce nesting (too many nested ifs)
- Extract calculation logic to separate function
- Improve overall readability

REQUIREMENTS:
- ✅ Exact functionality maintained
- ✅ Tests in test_order_processor.py must pass
- ✅ Public API does not change (same input/output)

IMPROVEMENTS:
1. Rename variables:
   - x → items
   - y → customer
   - z → total_price
   - i → item

2. Reduce nesting:
   - Use early returns for validations
   - Extract validations to auxiliary functions

3. Extract calculation:
   - Function calculate_order_total(items, customer_type)
   - Returns total price with discounts applied

PATTERNS:
- Early returns for validations
- Guard clauses pattern
- Single Responsibility Principle

VALIDATION:
- All tests in test_order_processor.py pass
- Identical behavior
- More readable code
- Cyclomatic complexity reduced from [X] to [Y]
```

---

## Tips for Effective Refactoring

1. **Tests first** - Ensure tests pass before refactoring
2. **Small steps** - Refactor incrementally, not all at once
3. **Validate constantly** - Run tests after each change
4. **Maintain behavior** - Don't add features during refactoring
5. **Document changes** - Explain what changed and why

---

**Version**: 1.0  
**Last update**: 2026-01-15
