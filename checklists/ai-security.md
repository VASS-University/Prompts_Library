---
ID: PR-SEC-CH-001
Area / Practice: Security
Subarea: Checklists
Maturity level: 🟡 Intermediate
Prompt type: Review
Compatibility: Universal
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# AI Security Checklist

## Purpose

This checklist must be used **ALWAYS** before accepting any GitHub Copilot suggestion or before using AI-generated code. Security is everyone's responsibility and is non-negotiable.

---

## Pre-Acceptance: Quick Review (30 seconds)

Before accepting any Copilot suggestion, do this quick review:

- [ ] Does the suggestion make sense in context?
- [ ] Do I see anything obviously incorrect or suspicious?
- [ ] Does it contain text or values that appear to be real data?

**If any answer is "yes" or "I'm not sure", DO NOT accept. Review more thoroughly.**

---

## Complete Security Review (5 minutes)

### 1. Credentials and Secrets

- [ ] ❌ **NO hardcoded passwords**
  - Look for patterns: `password = "..."`, `passwd = "..."`, `pwd = "..."`
  - Verify no credentials in literal strings

- [ ] ❌ **NO hardcoded API keys or tokens**
  - Look for: `api_key = "..."`, `token = "..."`, `secret = "..."`
  - Verify configuration variables

- [ ] ❌ **NO certificates or private keys**
  - Look for: `.pem`, `.key`, `.p12`, certificate content
  - Verify they are not embedded in code

- [ ] ✅ **Environment variables used for secrets**
  - Verify: `os.getenv()`, `os.environ`, `.env` files
  - Confirm `.env` is in `.gitignore`

- [ ] ✅ **Secrets not exposed in logs**
  - Review calls to `print()`, `logger.info()`, etc.
  - Verify sensitive values are not logged

**If you find credentials or secrets:**
1. **DO NOT accept** the suggestion
2. **Report immediately** if code with secrets was already accepted
3. **Use secure version** with environment variables

---

### 2. Sensitive Data and Personal Information (PII)

- [ ] ❌ **Does NOT contain real personal data**
  - Real emails, real names, real phone numbers
  - Social security numbers, identity documents
  - Real physical addresses

- [ ] ❌ **Does NOT contain financial information**
  - Credit card numbers
  - Bank information
  - Real transaction data

- [ ] ❌ **Does NOT contain medical information**
  - Medical records
  - Health information
  - HIPAA-protected data (if applicable)

- [ ] ✅ **Uses mock/anonymous data for examples**
  - Emails: `test@example.com`, `user@test.com`
  - Names: `Test User`, `Demo User`
  - Phones: Clearly identifiable fictitious numbers

**If you find sensitive data:**
- **DO NOT accept** the suggestion
- If already accepted, **remove immediately** and replace with mock data
- **Report** if data is from real customers

---

### 3. Configuration and Default Values

- [ ] ❌ **NO insecure default values**
  - Default passwords: `"admin"`, `"12345"`, `"password"`
  - Exposed ports without authentication
  - Overly broad default permissions

- [ ] ✅ **Default configuration is secure**
  - Authentication required
  - Minimum necessary permissions
  - Does not expose services unnecessarily

- [ ] ❌ **NO sensitive information in comments**
  - Credentials in comments
  - Production URLs in comments
  - Sensitive infrastructure information

---

### 4. Code Vulnerabilities

- [ ] ❌ **NO SQL Injection risk**
  - If using SQL, verify use of prepared parameters
  - Do not concatenate strings directly in queries

- [ ] ❌ **NO XSS (Cross-Site Scripting) risk**
  - If generating HTML, verify sanitization
  - Do not render user input without escaping

- [ ] ❌ **NO Path Traversal risk**
  - Validate file paths
  - Do not allow `../` in user paths

- [ ] ❌ **NO Command Injection risk**
  - If executing system commands, validate and sanitize inputs
  - Use secure execution methods

- [ ] ✅ **Adequate input validation**
  - Validate data types
  - Validate ranges and formats
  - Reject invalid inputs appropriately

- [ ] ✅ **Secure error handling**
  - Do not expose sensitive information in error messages
  - Logs do not contain confidential information
  - Errors do not reveal internal structure

---

### 5. Authentication and Authorization

- [ ] ✅ **Authentication logic is secure**
  - No authentication bypass
  - Passwords are not in plain text
  - Uses secure hashing (bcrypt, argon2, not MD5/SHA1 without salt)

- [ ] ✅ **Tokens and sessions handled correctly**
  - JWT tokens have expiration
  - Sessions have timeout
  - Tokens not stored in localStorage (if web app)

- [ ] ✅ **Authorization verified adequately**
  - Verify permissions before sensitive operations
  - Do not rely only on frontend for authorization
  - Always validate in backend

---

### 6. Corporate Policies

- [ ] ✅ **Code is not in exclusion list**
  - Verify `.copilotignore`
  - Confirm not critical legacy code
  - Verify project policies

- [ ] ✅ **Follows project security standards**
  - Review project security documentation
  - Follow secure coding guides
  - Use approved libraries and frameworks

- [ ] ✅ **Does not expose infrastructure information**
  - Internal URLs, server IPs
  - Database names, buckets, etc.
  - Internal network configuration

---

## Post-Acceptance Audit

If you already accepted AI-generated code, perform this audit:

### Complete Code Review

- [ ] Review **all** lines of generated code
- [ ] Manually search for suspicious patterns
- [ ] Run security tools:
  - `bandit` (Python)
  - `eslint-plugin-security` (JavaScript)
  - `gosec` (Go)
  - `brakeman` (Ruby)

### Dependency Verification

- [ ] Verify no unauthorized dependencies were added
- [ ] Review dependency versions for known vulnerabilities
- [ ] Use tools like `npm audit`, `pip-audit`, `safety`

### Security Tests

- [ ] Include tests that validate security behaviors
- [ ] Test edge and malicious cases
- [ ] Verify validations work correctly

---

## Quick Audit Checklist (Print)

```
┌─────────────────────────────────────────────────────────┐
│     QUICK CHECKLIST - AI SECURITY                       │
├─────────────────────────────────────────────────────────┤
│ □ No hardcoded passwords/API keys                       │
│ □ No real personal data                                 │
│ □ Uses environment variables for secrets                │
│ □ No common vulnerabilities (SQLi, XSS, etc.)           │
│ □ Adequate input validation                             │
│ □ Secure error handling                                 │
│ □ Correct authentication/authorization                  │
│ □ Does not expose sensitive information in logs         │
│ □ Follows corporate policies                            │
│ □ Code not in exclusions                                │
└─────────────────────────────────────────────────────────┘
```

---

## What to Do if You Find Problems

### Critical Security Problem Found

**IF you find a security problem:**

1. **IMMEDIATE**: Do not accept suggestion or revert if already accepted
2. **URGENT**: Report to `security@company.com` or security contact
3. **DOCUMENT**: What code, what tool, what data, what risk
4. **CONTAIN**: If already in production, take containment measures
5. **COMMUNICATE**: Alert your team if necessary

### Incident Report Template

```
SECURITY INCIDENT - AI/COPILOT

Date/Time: [timestamp]
Reported by: [your name]
Tool: GitHub Copilot / Azure OpenAI / [other]

DESCRIPTION:
[What happened, what code was generated, what data was exposed]

AFFECTED CODE:
[File, function, specific lines]

RISK/IMPACT:
[How severe, what systems affected, what data at risk]

ACTION TAKEN:
[What was done to contain/correct]

STATUS:
[ ] Contained
[ ] Corrected
[ ] Investigation in progress
[ ] Closed

SEVERITY:
[ ] Critical - Immediate action required
[ ] High - Fix within 24 hours
[ ] Medium - Fix in next sprint
[ ] Low - Fix when possible
```

---

## Verification Tools

### For Python

```bash
# Bandit - Security linter
pip install bandit
bandit -r src/

# Safety - Check dependencies
pip install safety
safety check

# pip-audit - Audit dependencies
pip install pip-audit
pip-audit
```

### For JavaScript/TypeScript

```bash
# npm audit
npm audit

# eslint-plugin-security
npm install --save-dev eslint-plugin-security
```

### Pre-commit Hooks

Configure hooks to validate automatically:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/PyCQA/bandit
    hooks:
      - id: bandit
        args: ["-r", "src/"]
  - repo: https://github.com/Yelp/detect-secrets
    hooks:
      - id: detect-secrets
```

---

## Continuous Best Practices

### Secure Development

- ✅ **Never** paste code with sensitive data into AI tools
- ✅ **Always** use mock/anonymous data for examples
- ✅ **Always** review generated code before accepting
- ✅ **Always** use environment variables for secrets
- ✅ **Always** validate user inputs
- ✅ **Always** handle errors securely

### Continuous Education

- ✅ Stay updated on common vulnerabilities
- ✅ Review OWASP Top 10 regularly
- ✅ Participate in security trainings
- ✅ Share learnings with the team

---

## Additional Resources

- OWASP Top 10: https://owasp.org/www-project-top-ten/
- CWE Top 25: https://cwe.mitre.org/top25/
- `checklists/ai-pr-checklist.md` - Complete PR checklist
- Corporate security policies (consult with security)

---

**Version**: 1.0  
**Last update**: 2026-01-15  
**Applicable to**: All levels  
**Responsibility**: All developers
