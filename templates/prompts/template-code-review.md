---
ID: PR-QA-CO-001
Area / Practice: Testing and Quality
Subarea: Code Review
Maturity level: 🟡 Intermediate
Prompt type: Review
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Template: Code Review Prompt

## Purpose

Template for generating effective prompts when performing AI-assisted code review, identifying quality issues, security, and best practices.

## Base Template

```
Perform complete code review of this Pull Request / code

PR INFORMATION:
- Title: [PR title]
- Description: [PR description]
- Objective: [what is being attempted]

CHANGED FILES:
- [file1.py] - [brief change description]
- [file2.py] - [brief change description]

PROJECT CONTEXT:
- Stack: [technologies used]
- Patterns: [project architectural patterns]
- Conventions: [coding standards]
- Architecture: [architecture type]

CODE TO REVIEW:
[Paste code or reference specific files]

REVIEW AREAS:
1. Security
   - Common vulnerabilities (OWASP Top 10)
   - Exposed credentials or secrets
   - Input validation
   - Secure handling of sensitive data

2. Code Quality
   - Readability and maintainability
   - Cyclomatic complexity
   - Code duplication
   - Descriptive names
   - Adequate documentation

3. Functionality
   - Correct logic
   - Edge cases handled
   - Appropriate validations
   - Error handling

4. Tests
   - Adequate coverage
   - Test quality
   - Edge cases covered

5. Standards and Conventions
   - Follows PEP 8 / project standards
   - Follows established patterns
   - Consistency with existing code

6. Performance
   - Efficient operations
   - Optimized queries
   - No memory leaks

EXPECTED OUTPUT:
Provide structured feedback with:
- Issues found (with severity: Critical/High/Medium/Low)
- Exact location (file:line)
- Problem description
- Potential impact
- Solution recommendation
- Suggested code if applicable
```

---

## Variations by Review Type

### Security Review Template

```
Audit security of this code:

CODE:
[Code to audit]

LOOK SPECIFICALLY FOR:
- Hardcoded credentials (passwords, API keys, tokens)
- OWASP Top 10 vulnerabilities:
  * SQL Injection
  * XSS (Cross-Site Scripting)
  * CSRF
  * Insecure deserialization
  * Security misconfiguration
- Inadequate input validation
- Sensitive information exposure in errors/logs
- Insecure authentication/authorization
- Insecure secrets handling

PROVIDE:
- List of vulnerabilities found
- Severity of each (Critical/High/Medium/Low)
- Exact location
- Risk description
- Suggested corrected code
```

### Quality Review Template

```
Review code quality:

CODE:
[Code to review]

METRICS TO EVALUATE:
- Cyclomatic complexity (should be < 10 for functions)
- Code duplication
- Readability (names, structure)
- Maintainability
- Documentation

COMMON ISSUES TO LOOK FOR:
- Code smells
- Anti-patterns
- SOLID principle violations
- Dead code
- Magic numbers

PROVIDE:
- Identified quality issues
- Improvement suggestions
- Recommended refactorings
- Improved code examples
```

### Test Review Template

```
Review test quality and coverage:

TESTS:
[Test code to review]

TESTED CODE:
[Reference to code that tests cover]

EVALUATE:
- Main functionality coverage
- Edge cases covered
- Test quality (readability, maintainability)
- Appropriate use of mocks
- Independent and deterministic tests
- Meaningful tests (not trivial)

PROVIDE:
- Identified coverage gaps
- Recommended missing tests
- Suggested improvements
- Issues in existing tests
```

---

## Complete Usage Example

```
Perform complete code review of this Pull Request

INFORMATION:
- Title: Add JWT authentication
- Description: Implement authentication using JWT tokens
- Objective: Allow user authentication in the API

FILES:
- auth.py - New authentication module
- test_auth.py - Authentication tests
- config.py - Modified configuration

CONTEXT:
- Stack: Python 3.10, FastAPI, PostgreSQL
- Patterns: Repository, Dependency Injection
- Conventions: PEP 8, mandatory type hints

CODE:
[Paste code from auth.py, test_auth.py, config.py changes]

REVIEW AREAS:
1. Security: Look for vulnerabilities, secrets, validations
2. Quality: Readability, structure, documentation
3. Functionality: Correct logic, edge cases
4. Tests: Coverage, test quality
5. Standards: PEP 8, project patterns
6. Performance: Operation efficiency

OUTPUT:
Structured feedback with issues, severity, location, recommendations.
```

---

## AI Review Checklist

Use this template along with PR checklist:
- Security: `checklists/ai-security.md`
- Complete PR: `checklists/ai-pr-checklist.md`
- Quality: `checklists/ai-code-quality.md`

---

**Version**: 1.0  
**Last update**: 2026-01-15
