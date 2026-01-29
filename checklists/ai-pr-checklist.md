---
ID: PR-QA-CH-002
Area / Practice: Testing and Quality
Subarea: Checklists
Maturity level: 🟡 Intermediate
Prompt type: Review
Compatibility: Universal
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Checklist: AI-Assisted PR

## Purpose

Complete checklist for validating Pull Requests created or assisted by AI (GitHub Copilot, Azure OpenAI), ensuring quality, security, and consistency.

## Usage

Review each item before approving merge of AI-assisted PR.

---

## Pre-Review: Initial Verification (5 min)

### Context
- [ ] PR description is clear and complete
- [ ] Change objective is documented
- [ ] Change scope is appropriate
- [ ] Related tests included (if applicable)

### Tools
- [ ] AI used is documented (GitHub Copilot, Azure OpenAI, etc.)
- [ ] Generated code was reviewed before commit
- [ ] Basic security audit performed

---

## Security (CRITICAL - Always Review)

### Credentials and Secrets
- [ ] ❌ NO hardcoded passwords, API keys, tokens
- [ ] ❌ NO secrets in comments
- [ ] ✅ Uses environment variables for secrets
- [ ] ✅ `.env` files are in `.gitignore`
- [ ] ✅ Secrets management used appropriately (if applicable)

### Sensitive Data
- [ ] ❌ Does NOT contain real personal data (PII)
- [ ] ❌ Does NOT contain financial information
- [ ] ❌ Does NOT contain medical information
- [ ] ✅ Uses mock/anonymous data for examples
- [ ] ✅ Does not expose information in logs/error responses

### Common Vulnerabilities
- [ ] ✅ No SQL injection risk
- [ ] ✅ No XSS (Cross-Site Scripting) risk
- [ ] ✅ No CSRF risk
- [ ] ✅ No path traversal risk
- [ ] ✅ No command injection risk
- [ ] ✅ Adequate input validation
- [ ] ✅ Output sanitization (if applicable)

### Authentication and Authorization
- [ ] ✅ Authentication logic is secure
- [ ] ✅ Passwords hashed appropriately (bcrypt, argon2)
- [ ] ✅ Tokens/sessions handled correctly
- [ ] ✅ Authorization verified in backend
- [ ] ✅ No security bypass

### Configuration
- [ ] ✅ Default values are secure
- [ ] ✅ Does not expose infrastructure information
- [ ] ✅ Configuration follows corporate policies

---

## Code Quality

### Structure and Organization
- [ ] ✅ Code is well organized and structured
- [ ] ✅ Follows project patterns
- [ ] ✅ No unnecessary duplicate code
- [ ] ✅ Clear separation of responsibilities
- [ ] ✅ Cohesive functions/classes

### Readability
- [ ] ✅ Descriptive names (variables, functions, classes)
- [ ] ✅ Code easy to understand without explanation
- [ ] ✅ Reasonable cyclomatic complexity
- [ ] ✅ No "magic numbers" (use constants)

### Documentation
- [ ] ✅ Docstrings/comments present where needed
- [ ] ✅ Documentation is clear and useful
- [ ] ✅ README updated (if applicable)
- [ ] ✅ Changes documented in CHANGELOG (if applicable)

### Standards and Conventions
- [ ] ✅ Follows PEP 8 / project standards
- [ ] ✅ Type hints included (if applicable Python 3.5+)
- [ ] ✅ Formatter applied (black, prettier, etc.)
- [ ] ✅ Linter passes without critical errors

---

## Functionality and Logic

### Correctness
- [ ] ✅ Logic is correct and complete
- [ ] ✅ Implements requirements correctly
- [ ] ✅ Does not introduce known bugs
- [ ] ✅ Edge cases handled appropriately

### Validation
- [ ] ✅ Adequate input validation
- [ ] ✅ Data type validation
- [ ] ✅ Range/format validation
- [ ] ✅ Robust error handling

### Performance
- [ ] ✅ Performance is acceptable
- [ ] ✅ No obvious memory leaks
- [ ] ✅ DB queries optimized (if applicable)
- [ ] ✅ No unnecessary blocking operations

---

## Tests

### Coverage
- [ ] ✅ Tests present for new functionality
- [ ] ✅ Coverage >80% (ideal >90%)
- [ ] ✅ Tests cover edge cases
- [ ] ✅ Tests cover error cases

### Test Quality
- [ ] ✅ Tests are independent
- [ ] ✅ Tests are deterministic (not flaky)
- [ ] ✅ Tests use mocks appropriately
- [ ] ✅ Tests are maintainable and readable
- [ ] ✅ All tests pass locally

### Test Types
- [ ] ✅ Unit tests present
- [ ] ✅ Integration tests (if applicable)
- [ ] ✅ E2E tests (if applicable)

---

## Integration

### Compatibility
- [ ] ✅ Does not break existing functionality
- [ ] ✅ Compatible with recent changes
- [ ] ✅ Does not cause regressions
- [ ] ✅ Migrations/scripts correct (if applicable)

### Dependencies
- [ ] ✅ New dependencies are justified
- [ ] ✅ Dependency versions are appropriate
- [ ] ✅ Dependencies have no known vulnerabilities
- [ ] ✅ Requirements/dependencies updated

### Database
- [ ] ✅ Migrations correct (if applicable)
- [ ] ✅ No data loss
- [ ] ✅ Rollback is possible (if applicable)

---

## AI-Specific Review

### AI Usage
- [ ] ✅ AI-generated code was carefully reviewed
- [ ] ✅ Code was not accepted without review
- [ ] ✅ Prompts used were appropriate (if documented)
- [ ] ✅ Context provided to AI was adequate

### Common AI Problems
- [ ] ✅ No generic/vague AI code
- [ ] ✅ No obviously generated meaningless comments
- [ ] ✅ Code is specific to project context
- [ ] ✅ No code that "works but shouldn't be like this"

### Iteration and Refinement
- [ ] ✅ Code was refined after initial generation
- [ ] ✅ Improvements applied based on feedback
- [ ] ✅ Not first generated version without adjustments

---

## Policies and Standards

### Exclusions
- [ ] ✅ Code is not in exclusion list
- [ ] ✅ Not critical legacy code (per policy)
- [ ] ✅ Permissions to use AI on this code

### Project Standards
- [ ] ✅ Follows project architecture
- [ ] ✅ Follows naming conventions
- [ ] ✅ Follows established patterns
- [ ] ✅ Integrates well with existing code

---

## Quick Checklist (Print)

```
┌─────────────────────────────────────────────────────────┐
│         AI-ASSISTED PR CHECKLIST                        │
├─────────────────────────────────────────────────────────┤
│ SECURITY                                                │
│ □ No credentials/secrets                               │
│ □ No sensitive data                                    │
│ □ No common vulnerabilities                            │
│ □ Adequate input validation                            │
│                                                         │
│ QUALITY                                                 │
│ □ Well-structured code                                 │
│ □ Adequate documentation                               │
│ □ Follows standards                                    │
│                                                         │
│ FUNCTIONALITY                                           │
│ □ Correct logic                                        │
│ □ Edge cases handled                                   │
│ □ Tests present and passing                            │
│                                                         │
│ INTEGRATION                                             │
│ □ Does not break existing functionality                │
│ □ Compatible with changes                              │
│                                                         │
│ AI                                                      │
│ □ Code carefully reviewed                              │
│ □ Refined after generation                             │
│ □ Appropriate context used                             │
└─────────────────────────────────────────────────────────┘
```

---

## Review Decisions

### Approve
✅ All critical items met  
✅ Acceptable quality  
✅ Tests pass  
✅ No security issues

### Approve with Changes
⚠️ Some non-critical items missing  
⚠️ Suggested improvements but not blocking  
⚠️ Requires follow-up after merge

### Request Changes (Do Not Approve)
❌ Critical items not met  
❌ Security issues  
❌ Significant bugs  
❌ Missing or failing tests

---

## Post-Review Process

### If Approved
- [ ] Merge after approval
- [ ] Monitor after deploy
- [ ] Close related issue/ticket

### If Changes Required
- [ ] Communicate feedback clearly
- [ ] Provide improved code examples
- [ ] Wait for corrections
- [ ] Re-review after changes

---

**Version**: 1.0  
**Last update**: 2026-01-15  
**Level**: 2 - Multi-task AI  
**Usage**: Mandatory for AI-assisted PRs
