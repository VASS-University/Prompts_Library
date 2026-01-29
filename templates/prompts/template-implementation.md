---
ID: PR-DEV-IM-001
Area / Practice: Development
Subarea: Implementation
Maturity level: 🟡 Intermediate
Prompt type: Generation
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Template: Implementation Prompt

## Purpose

Reusable template for generating effective prompts when implementing new code or features.

## Base Template

```
Implement [code type: function/class/endpoint/module] for [specific purpose]

CONTEXT:
- Problem to solve: [clear problem description]
- Business domain: [domain context]
- Project: [project or module name]

REQUIREMENTS:
- [Functional requirement 1]
- [Functional requirement 2]
- [Non-functional requirement 1: performance/security/scalability]

LANGUAGE AND TECHNOLOGY:
- Language: [Python/Java/JavaScript/etc.] version [X]
- Framework: [FastAPI/Django/Spring/etc.] version [X]
- Libraries: [specific libraries to use]

EXAMPLES:
- Input: [concrete input example]
- Expected output: [concrete output example]
- Use cases:
  * Case 1: [description] → [expected result]
  * Case 2: [description] → [expected result]

ASSUMPTIONS:
- [Assumption 1 about data/input]
- [Assumption 2 about environment]
- [DO NOT assume: what we should not assume]

EXPECTED RESULT:
- Return type: [data type]
- Format: [specific format if applicable]
- Behavior: [what it should do exactly]
- Error handling: [how to handle errors]

PATTERNS TO FOLLOW:
- Similar to: [similar existing function/class in project]
- Use pattern: [specific project pattern]
- Conventions: [naming, style conventions, etc.]

NECESSARY VALIDATIONS:
- [Validation 1]
- [Validation 2]

ADDITIONAL NOTES:
- [Any additional relevant information]
```

---

## Variations by Code Type

### Function Template

```
Implement function [function_name] that [clear description]

Parameters:
- [param1]: [type] - [description]
- [param2]: [type] - [description]

Returns:
- [type] - [return description]

Examples:
  function_name([input1], [input2]) → [output1]
  function_name([input3], [input4]) → [output2]

Error handling:
- If [condition], throw [exception] with message [message]
```

### Class Template

```
Implement class [ClassName] that [main responsibility]

Responsibilities:
- [Responsibility 1]
- [Responsibility 2]

Public methods:
- [method1]([params]) → [return] - [description]
- [method2]([params]) → [return] - [description]

Properties:
- [property1]: [type] - [description]

Patterns to use:
- [Specific pattern: Repository, Factory, etc.]
```

### Endpoint/API Template

```
Implement endpoint [HTTP_METHOD] [route]

Description: [what the endpoint does]

Request:
- Body: [body structure]
- Headers: [required headers]
- Params: [route/query parameters]

Response:
- Success (200): [successful response structure]
- Error (400): [validation error structure]
- Error (500): [server error structure]

Validations:
- [Validation 1]
- [Validation 2]

Authentication/Authorization:
- [Auth requirements if applicable]
```

---

## Complete Usage Example

```
Implement function calculate_final_price to calculate product price with taxes and discounts

CONTEXT:
- Problem: We need to calculate final product price in e-commerce
- Domain: Online sales system
- Module: pricing_calculator.py

REQUIREMENTS:
- Apply VAT (19% in Chile)
- Apply discount if applicable
- Round to 2 decimals
- Final price can never be negative

LANGUAGE:
- Python 3.10+
- Mandatory type hints
- Use Decimal for monetary calculations

EXAMPLES:
- calculate_final_price(1000, 0.10, apply_vat=True) → 1309.00
  (base price 1000, 10% discount, with VAT)
- calculate_final_price(500, 0.0, apply_vat=False) → 500.00
  (no discount, no VAT)

ASSUMPTIONS:
- base_price >= 0
- discount_percentage between 0 and 1 (0-100%)
- apply_vat is boolean

RESULT:
- Returns: Decimal (final price rounded to 2 decimals)
- Raises ValueError if base_price < 0 or discount out of range

PATTERNS:
- Similar to: calculate_price_with_shipping() in same module
- Use Decimal for monetary precision
- Follow PEP 8

VALIDATIONS:
- base_price must be >= 0
- discount_percentage must be between 0 and 1
- Validate final price is not negative after calculations
```

---

## Tips for Using the Template

1. **Complete all fields** - More context = better generated code
2. **Be specific in examples** - Concrete examples help a lot
3. **Mention existing patterns** - Copilot will learn from project context
4. **Include validations** - Specifying what to validate helps generate robust code
5. **Iterate if necessary** - Refine prompt if result is not optimal

---

**Version**: 1.0  
**Last update**: 2026-01-15
