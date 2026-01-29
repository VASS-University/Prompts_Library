---
ID: PR-QA-PB-001
Area / Practice: Testing and Quality
Subarea: Playbooks
Maturity level: 🟡 Intermediate
Prompt type: Guide
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Playbook: AI-Assisted Code Review

## Purpose

Complete guide for performing effective code reviews using AI (GitHub Copilot, Azure OpenAI) to identify issues, suggest improvements, and validate quality.

## When to Use

- ✅ Review AI-generated Pull Requests
- ✅ Review your own code before commit
- ✅ Review colleagues' code
- ✅ Quality and security audit

---

## AI-Assisted Review Process

### Phase 1: Preparation (5 min)

#### 1.1 Initial Context
- [ ] Read complete PR description
- [ ] Review changed files
- [ ] Understand change objective
- [ ] Identify scope and impact

#### 1.2 Tool Configuration
- [ ] Open PR in VS Code
- [ ] Open related files for context
- [ ] Configure analysis tools (linters, security scanners)

---

### Phase 2: Structural Review (10 min)

#### 2.1 Quick Review with AI

**Use Copilot Chat or Azure OpenAI:**

```
Review this Pull Request and provide structural analysis:
- Is the code structure appropriate?
- Does it follow project patterns?
- Is there duplicate code?
- Is the organization clear?

Main changed files:
[List files]
```

#### 2.2 Structural Checklist

- [ ] Code well organized and structured
- [ ] Follows project patterns
- [ ] No unnecessary duplication
- [ ] Clear separation of responsibilities
- [ ] Appropriate architecture for the change

---

### Phase 3: Security Review (15 min)

#### 3.1 Security Analysis with AI

**Prompt for AI:**

```
Analyze code for common security vulnerabilities:
- Hardcoded credentials or secrets
- SQL injection, XSS, CSRF risks
- Input validation
- Secure error handling
- Sensitive information exposure

Code to review:
[Paste code or reference files]

Provide:
1. List of vulnerabilities found
2. Severity of each
3. Correction recommendations
```

#### 3.2 Security Checklist (See `checklists/ai-security.md`)

- [ ] No hardcoded credentials/secrets
- [ ] No exposed sensitive data
- [ ] Adequate input validation
- [ ] Secure error handling
- [ ] No common vulnerabilities (OWASP Top 10)

---

### Phase 4: Quality Review (20 min)

#### 4.1 Quality Analysis with AI

**Prompt for AI:**

```
Review code quality:
- Readability and maintainability
- Descriptive names
- Cyclomatic complexity
- Adequate documentation
- Tests and coverage
- Edge case handling

Code:
[Paste code]

Provide:
1. Identified quality issues
2. Improvement suggestions
3. Improved code examples
```

#### 4.2 Quality Checklist

- [ ] Readable and well-structured code
- [ ] Descriptive names
- [ ] Adequate documentation (docstrings, comments)
- [ ] Type hints included (if applicable)
- [ ] Tests present and passing
- [ ] Adequate coverage
- [ ] Handles edge cases

---

### Phase 5: Logic and Bug Review (15 min)

#### 5.1 Bug Identification with AI

**Prompt for AI:**

```
Identify possible bugs and logic issues:
- Incorrect logic
- Unhandled edge cases
- Potential race conditions
- Memory leaks
- Performance issues

Code:
[Paste specific code]

Provide:
1. Potential bugs
2. Uncovered edge cases
3. Performance issues
4. Recommendations
```

#### 5.2 Logic Checklist

- [ ] Correct and complete logic
- [ ] Edge cases handled
- [ ] Appropriate validations
- [ ] Robust error handling
- [ ] No obvious bugs
- [ ] Acceptable performance

---

### Phase 6: Test Review (10 min)

#### 6.1 Test Analysis with AI

**Prompt for AI:**

```
Analyze unit tests:
- Do they cover main functionality?
- Are edge cases covered?
- Are tests independent?
- Do they use mocks appropriately?
- Is coverage adequate?

Tests:
[Paste test code]

Provide:
1. Coverage gaps
2. Recommended missing tests
3. Suggested improvements
```

#### 6.2 Test Checklist

- [ ] Tests cover main functionality
- [ ] Edge cases included
- [ ] Independent and deterministic tests
- [ ] Mocks used appropriately
- [ ] Coverage >80% (ideal >90%)
- [ ] Tests are maintainable

---

### Phase 7: Review Documentation (10 min)

#### 7.1 Structure Feedback

**Code Review Template:**

```markdown
# Code Review: [PR Title]

## Summary
- Status: [Approved / Approve with changes / Request changes]
- Critical issues: [number]
- Security issues: [number]
- Quality issues: [number]

## Critical Issues (Blocking)

### [Title]
- **File**: `file.py:45`
- **Severity**: Critical
- **Description**: [Detail]
- **Recommendation**: [Solution]
- **Suggested code**: [If applicable]

## Security Issues
[Repeat structure]

## Quality Issues
[Repeat structure]

## Suggested Improvements (Optional)
[Non-blocking improvements]

## Positive Points
[Highlight what's good]

## Final Recommendation
[Status and reason]
```

---

## Reusable Prompts

### Generic Review Prompt

```
Perform complete code review of this Pull Request:

Main files:
[List files]

Review:
1. Security (vulnerabilities, secrets, validations)
2. Quality (readability, structure, documentation)
3. Logic (bugs, edge cases, validations)
4. Tests (coverage, quality, cases)
5. Standards (PEP 8, project conventions)

Provide structured feedback with:
- Issues found with severity
- Specific location (file:line)
- Correction recommendations
- Improved code examples when applicable
```

### Specific Security Prompt

```
Audit security of this Python code:

[Paste code]

Look specifically for:
- Hardcoded credentials (passwords, API keys, tokens)
- SQL injection risks
- XSS risks
- Input validation
- Secure secrets handling
- Information exposure in errors/logs

List vulnerabilities found with:
- Vulnerability type
- Exact line
- Severity (Critical/High/Medium/Low)
- Risk description
- Suggested corrected code
```

---

## Complete Review Checklist

### Security (Critical)
- [ ] No credentials/secrets
- [ ] No sensitive data
- [ ] Adequate input validation
- [ ] No OWASP Top 10 vulnerabilities
- [ ] Secure error handling

### Quality
- [ ] Readable and maintainable code
- [ ] Follows project standards
- [ ] Adequate documentation
- [ ] Type hints included
- [ ] No duplicate code

### Functionality
- [ ] Correct logic
- [ ] Edge cases handled
- [ ] Tests present and passing
- [ ] Adequate coverage
- [ ] Acceptable performance

### Integration
- [ ] Does not break existing functionality
- [ ] Compatible with recent changes
- [ ] Migrations/scripts correct (if applicable)
- [ ] Documentation updated

---

## Best Practices

### 1. Be Constructive
- ✅ Provide specific and actionable feedback
- ✅ Include improved code examples
- ✅ Explain the "why" of suggestions
- ❌ Don't be personal or aggressive

### 2. Prioritize
- Critical issues first (security, bugs)
- Quality issues second
- Optional improvements last

### 3. Use AI as Assistant
- ✅ AI identifies issues, you decide what's important
- ✅ Always review AI suggestions
- ✅ Don't blindly trust AI
- ✅ Combine AI analysis with your expertise

### 4. Document Well
- Clear and specific feedback
- Exact locations of issues
- Actionable recommendations
- Examples when helpful

---

## Complementary Tools

### Static Analysis
- **Python**: `bandit`, `pylint`, `mypy`, `black`
- **JavaScript**: `eslint`, `prettier`, `typescript`
- **General**: `sonarqube`, `codeclimate`

### Security
- **Dependencies**: `safety`, `npm audit`, `pip-audit`
- **Secrets**: `git-secrets`, `truffleHog`
- **Vulnerabilities**: OWASP Dependency-Check

### Tests
- **Coverage**: `pytest-cov`, `jest --coverage`
- **Quality**: `mutmut` (mutation testing)

---

## Complete Example

### PR to Review
Feature: Add JWT authentication endpoint

### AI-Generated Review

```
# Code Review: Add JWT authentication endpoint

## Summary
- Status: Approve with changes
- Critical issues: 2
- Security issues: 3
- Quality issues: 4

## Critical Issues

### 1. Hardcoded Secret Key
- **File**: `auth.py:12`
- **Severity**: Critical
- **Description**: SECRET_KEY is hardcoded in code
- **Risk**: Secrets exposure in repository
- **Recommendation**: Use environment variable
- **Suggested code**:
```python
import os
SECRET_KEY = os.getenv("JWT_SECRET_KEY")
if not SECRET_KEY:
    raise ValueError("JWT_SECRET_KEY not configured")
```

[Continue with more issues...]
```

---

**Version**: 1.0  
**Last update**: 2026-01-15  
**Level**: 2 - Multi-task AI
