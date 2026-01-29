---
ID: PR-QA-UT-001
Area / Practice: Testing and Quality
Subarea: Unit Testing
Maturity level: 🟡 Intermediate
Prompt type: Generation
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Template: Test Generation Prompt

## Purpose

Template for generating effective prompts when creating unit, integration, or E2E tests using AI.

## Base Template

```
Generate complete test suite for [code/function/class to test]

CODE TO TEST:
[Code that needs tests]

CONTEXT:
- Testing framework: [pytest/jest/junit/etc.]
- Coverage target: [X]% (ideal >90%)
- Test type: [unit/integration/E2E]

FUNCTIONALITY TO COVER:
- [Main functionality 1]
- [Main functionality 2]
- [Important edge cases]

REQUIRED TEST CASES:

1. Successful Cases:
   - [Case 1: normal input] → [expected output]
   - [Case 2: alternative input] → [expected output]

2. Edge Cases:
   - [Edge case 1: minimum limit]
   - [Edge case 2: maximum limit]
   - [Edge case 3: null/empty value]
   - [Edge case 4: incorrect format]

3. Error Cases:
   - [Error 1: invalid input] → [expected exception]
   - [Error 2: error condition] → [expected exception]

TEST REQUIREMENTS:
- Independent tests (don't depend on execution order)
- Deterministic tests (same result always)
- Use mocks appropriately for external dependencies
- Readable and maintainable tests
- Descriptive names: test_[case_description]

EXPECTED STRUCTURE:
- [ ] Setup/teardown if necessary
- [ ] Tests organized by functionality
- [ ] Clear and descriptive assertions
- [ ] Mocks configured appropriately
```

---

## Variations by Test Type

### Unit Tests Template

```
Generate unit tests for function [function_name]

FUNCTION:
[Function code]

FRAMEWORK:
[pytest/jest/etc.]

COVER:
- All code paths
- Normal cases
- Edge cases
- Expected errors

NECESSARY MOCKS:
- [Dependency 1: what to mock and how]
- [Dependency 2: what to mock and how]
```

### Integration Tests Template

```
Generate integration tests for [module/component]

INTEGRATED COMPONENTS:
- [Component 1]
- [Component 2]
- [Database/external APIs]

FLOW TO TEST:
1. [Flow step 1]
2. [Flow step 2]
3. [Expected result]

CONFIGURATION:
- Testing environment: [description]
- Test data: [what data to use]
- Cleanup: [how to clean up afterwards]
```

### E2E Tests Template

```
Generate end-to-end tests for flow [flow_name]

COMPLETE FLOW:
1. [Initial action]
2. [Intermediate action]
3. [Final action]
4. [Result verification]

INVOLVED COMPONENTS:
- Frontend: [if applicable]
- Backend: [services]
- Database: [verifications]
- External services: [mocks or stubs]

SCENARIOS:
- Happy path: [complete successful flow]
- Error path: [what happens if it fails at X point]
```

---

## Complete Usage Example

```
Generate complete test suite for function calculate_price_with_discount

CODE TO TEST:
def calculate_price_with_discount(base_price: float, discount_percentage: float, apply_vat: bool = True) -> Decimal:
    """
    Calculates final price with discount and optionally VAT.
    """
    if base_price < 0:
        raise ValueError("base_price must be >= 0")
    if not (0 <= discount_percentage <= 1):
        raise ValueError("discount must be between 0 and 1")
    
    discounted_price = base_price * (1 - discount_percentage)
    
    if apply_vat:
        final_price = discounted_price * 1.19
    else:
        final_price = discounted_price
    
    return Decimal(str(final_price)).quantize(Decimal('0.01'))

CONTEXT:
- Framework: pytest
- Coverage target: >90%
- Type: Unit tests

TEST CASES:

1. Successful Cases:
   - calculate_price_with_discount(1000, 0.10, True) → 1071.00
     (price 1000, 10% discount, with 19% VAT)
   - calculate_price_with_discount(500, 0.0, False) → 500.00
     (no discount, no VAT)

2. Edge Cases:
   - base_price = 0 → should return 0.00
   - discount_percentage = 1.0 (100%) → discounted price 0, then VAT if applicable
   - discount_percentage = 0.0 (0%) → no discount
   - apply_vat = True vs False

3. Error Cases:
   - base_price < 0 → ValueError("base_price must be >= 0")
   - discount_percentage > 1 → ValueError("discount must be between 0 and 1")
   - discount_percentage < 0 → ValueError("discount must be between 0 and 1")

REQUIREMENTS:
- Independent tests
- Deterministic
- Names: test_calculate_price_[description]
- Use Decimal for monetary comparisons
- Clear assertions

STRUCTURE:
- test_calculate_price_with_discount_and_vat
- test_calculate_price_without_vat
- test_calculate_price_with_100_percent_discount
- test_calculate_price_with_zero_price
- test_error_negative_price
- test_error_discount_out_of_range
```

---

## Tips for Effective Tests

1. **Complete coverage** - Cover all code paths
2. **Edge cases** - Not just happy path, also limit cases
3. **Meaningful tests** - Tests that actually validate behavior
4. **Independence** - Tests should not depend on each other
5. **Maintainability** - Tests should be easy to update

---

**Version**: 1.0  
**Last update**: 2026-01-15
