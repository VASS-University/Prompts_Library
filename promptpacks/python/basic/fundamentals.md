---
ID: PR-DEV-PP-001
Area / Practice: Development
Subarea: Promptpacks
Maturity level: 🟢 Basic
Prompt type: Generation
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Promptpack Python - Basic: Fundamentals

## Purpose

This promptpack contains fundamental prompts and techniques for using GitHub Copilot effectively with Python. It's designed for developers who are starting to use Copilot consciously (Level 1).

## Fundamental Principles

### 1. Context First
Always provide context before asking for code. Copilot needs to understand:
- What problem are you solving?
- What is the business domain?
- What constraints exist?

### 2. Descriptive Names
Variable and function names should be clear and descriptive. This helps Copilot understand the intention.

### 3. Strategic Comments
Use comments as natural prompts. Write the "what" and "why" before the "how".

---

## Prompt Templates by Task

### Template 1: Implement Simple Function

**CLEAR Structure:**

```python
# [CONTEXT] Clear description of what the function does and why it exists
# 
# [LANGUAGE] Python 3.10+, use type hints, follow PEP 8
# 
# [EXAMPLES] Concrete usage examples:
#   function_name(input1, input2) -> expected_output
#   function_name(input3, input4) -> expected_output
# 
# [ASSUMPTIONS] What we assume:
#   - Input must be valid according to...
#   - Do not assume that...
# 
# [RESULTS] What it returns:
#   - Data type
#   - Format
#   - Special cases
def function_name(parameter1: type, parameter2: type) -> return_type:
    ...
```

**Real Example:**

```python
# Calculate final product price with VAT tax
# 
# Context: E-commerce system needs to calculate final price
# applying VAT (19% in Chile) to base price
# 
# Language: Python 3.10+, use type hints, Decimal for money
# 
# Examples:
#   calculate_price_with_vat(1000.0) -> 1190.0
#   calculate_price_with_vat(5000.0) -> 5950.0
# 
# Assumptions:
#   - base_price >= 0
#   - VAT is fixed 19%
#   - Return rounded to 0 decimals
# 
# Returns:
#   float: Final price with VAT included
def calculate_price_with_vat(base_price: float) -> float:
    ...
```

### Template 2: Refactor Legacy Function

```python
# Refactor legacy function to improve readability and maintainability
# 
# Original function does: [describe what it does]
# 
# Needed improvements:
# - [ ] Improve variable names
# - [ ] Add documentation
# - [ ] Add type hints
# - [ ] Improve error handling
# - [ ] Extract complex logic
# 
# Maintain exact functionality, only improve code
def refactored_function(...):
    ...
```

### Template 3: Implement Validation

```python
# Validate [what is validated] according to [business rules]
# 
# Validation rules:
# 1. [Rule 1 with example]
# 2. [Rule 2 with example]
# 3. [Rule 3 with example]
# 
# Edge cases to handle:
# - [Edge case 1]: [what to return]
# - [Edge case 2]: [what to return]
# 
# Returns:
#   tuple[bool, str]: (is_valid, error_message)
#   If valid: (True, "")
#   If not valid: (False, "descriptive error message")
def validate_...(...):
    ...
```

### Template 4: Implement Unit Test

```python
# Generate unit tests for function [function_name]
# 
# Cases to cover:
# 1. Basic successful case: [input] -> [expected output]
# 2. Edge case 1: [description]
# 3. Edge case 2: [description]
# 4. Error case: [what error is expected]
# 
# Use pytest
# Function names: test_[case_description]
# Target coverage: >90%
import pytest
from module import function_name

def test_...():
    ...
```

---

## Common Prompting Patterns

### Pattern 1: Problem Decomposition

If the problem is complex, break it into steps:

```python
# Implement [complex function] following these steps:
# 
# Step 1: [What to do first]
# Step 2: [What to do second]
# Step 3: [What to do third]
# 
# Each step should:
# - Be a separate function/class if appropriate
# - Have clear documentation
# - Have unit tests
```

### Pattern 2: Few-Shot Learning

Show examples of what you want:

```python
# Implement function that follows this pattern:
# 
# Examples of expected behavior:
# function("input1") -> "output1"
# function("input2") -> "output2"
# function("input3") -> "output3"
# 
# Pattern to follow: [describe pattern]
def function(...):
    ...
```

### Pattern 3: Chain-of-Thought

Ask Copilot to "think step by step":

```python
# Calculate [complex result] following this logic:
# 
# Step 1: Calculate [intermediate value 1]
# Step 2: Apply [operation] using [intermediate value 1]
# Step 3: Validate [condition]
# Step 4: If valid, calculate [final result]
#         If not valid, return [default value]
# 
# Include comments in each step explaining the logic
def calculate_...(...):
    ...
```

---

## Practical Examples by Domain

### Example 1: Data Validation

```python
# Validate Chilean RUT (format XX.XXX.XXX-Y)
# 
# Rules:
# - Format: numbers separated by dots, dash, verification digit
# - Verification digit can be number or 'K'
# - Valid examples: "12.345.678-9", "11.111.111-K"
# - Invalid examples: "12345678-9" (no dots), "12.345.678-K" (K only at end)
# 
# Returns:
#   bool: True if RUT is valid, False if not
def validate_chilean_rut(rut: str) -> bool:
    ...
```

### Example 2: Data Transformation

```python
# Normalize email list: convert to lowercase, remove spaces,
# remove duplicates, sort alphabetically
# 
# Input: List of strings that may have emails in any format
# Output: List of normalized emails, without duplicates, sorted
# 
# Examples:
#   normalize_emails(["  User@Example.COM  ", "user@example.com", "other@test.com"])
#   -> ["other@test.com", "user@example.com"]
# 
# Handle edge cases:
# - Invalid emails: ignore (don't include in result)
# - Empty list: return empty list
# - None: return empty list
def normalize_emails(emails: list[str]) -> list[str]:
    ...
```

### Example 3: Business Calculation

```python
# Calculate salesperson commission based on sale amount and customer type
# 
# Commission rules:
# - Premium customer: 15% of amount
# - Regular customer: 10% of amount
# - New customer: 5% of amount, maximum $500
# 
# Examples:
#   calculate_commission(1000, "premium") -> 150.0
#   calculate_commission(1000, "regular") -> 100.0
#   calculate_commission(10000, "new") -> 500.0  # Maximum applied
# 
# Validations:
# - amount must be > 0
# - customer_type must be "premium", "regular" or "new"
# - Raise ValueError if validations fail
# 
# Returns:
#   float: Calculated commission, never negative
def calculate_commission(amount: float, customer_type: str) -> float:
    ...
```

---

## Anti-Patterns to Avoid

### ❌ Anti-Pattern 1: Vague Prompt

**Bad:**
```python
def calc(a, b):
    ...
```

**Good:**
```python
# Calculate total price with percentage discount
# base_price: float, price without discount
# discount: float between 0 and 100, discount percentage
# Returns: float, final price rounded to 2 decimals
def calculate_price_with_discount(base_price: float, discount: float) -> float:
    ...
```

### ❌ Anti-Pattern 2: No Business Context

**Bad:**
```python
def process(data):
    ...
```

**Good:**
```python
# Process e-commerce orders: validate available stock,
# calculate total with taxes, apply promotional discounts
def process_order(order: dict) -> dict:
    ...
```

### ❌ Anti-Pattern 3: No Examples

**Bad:**
```python
# Validate email
def validate_email(email):
    ...
```

**Good:**
```python
# Validate corporate email format
# Valid examples: "user@company.com", "name.surname@company.com"
# Invalid examples: "user@", "@company.com", "no-at-sign.com"
def validate_email(email: str) -> bool:
    ...
```

### ❌ Anti-Pattern 4: Assuming Copilot Guesses

**Bad:**
```python
def func(x, y):
    # Do something with x and y
    ...
```

**Good:**
```python
# Multiply unit price by quantity, apply 10% discount
# if quantity > 10, return total rounded to 2 decimals
def calculate_total(unit_price: float, quantity: int) -> float:
    ...
```

---

## Best Practices

### 1. Always Review Before Accepting

- ✅ Don't accept suggestions without reviewing
- ✅ Read the generated code completely
- ✅ Verify the logic is correct
- ✅ Ensure it handles edge cases

### 2. Iterate and Refine

- ✅ If the first suggestion isn't optimal, refine the prompt
- ✅ Add more context if necessary
- ✅ Provide more specific examples
- ✅ Break complex problems into steps

### 3. Use Type Hints

- ✅ Always include type hints in prompts
- ✅ This helps Copilot generate more correct code
- ✅ Improves readability of generated code

### 4. Document While Coding

- ✅ Write docstrings as part of the prompt
- ✅ Copilot can generate documentation based on your comments
- ✅ Inline documentation helps maintain context

---

## Usage Checklist

Before using a prompt from this promptpack, verify:

- [ ] Does the prompt include clear context (C from CLEAR)?
- [ ] Does it specify language and conventions (L from CLEAR)?
- [ ] Does it include concrete examples (E from CLEAR)?
- [ ] Does it document assumptions (A from CLEAR)?
- [ ] Does it specify expected results (R from CLEAR)?
- [ ] Does it use descriptive names?
- [ ] Does it include type hints?
- [ ] Does it handle edge cases?

---

## Related Resources

- `promptpacks/python/advanced/` - For advanced techniques (Level 2+)
- `checklists/ai-security.md` - Security checklist
- `golden-paths/new-feature.md` - Complete golden path

---

**Version**: 1.0  
**Last update**: 2026-01-15  
**Level**: Basic (Level 1)  
**Stack**: Python
