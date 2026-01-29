---
ID: PR-DEV-PL-001
Area / Practice: Development
Subarea: Planning
Maturity level: 🟡 Intermediate
Prompt type: Analysis
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Template: Feature Planning Prompt

## Usage
Use this template to generate planning prompts before implementing complex features.

## Template

```
As a senior software architect, analyze this ticket and generate detailed implementation plan.

TICKET:
[Ticket title]
[Complete description]

FUNCTIONAL REQUIREMENTS:
- [Requirement 1]
- [Requirement 2]
- [Requirement 3]

NON-FUNCTIONAL REQUIREMENTS:
- Performance: [requirements]
- Security: [requirements]
- Scalability: [requirements]

PROJECT CONTEXT:
- Tech stack: [technologies]
- Architecture: [architectural pattern]
- Patterns used: [specific patterns]
- Current structure: [brief description]
- Related files: [list of key files]

CONSTRAINTS:
- [Constraint 1]
- [Constraint 2]

GENERATE DETAILED PLAN WITH:

1. REQUIREMENTS ANALYSIS
   - Requirements decomposition
   - Identified dependencies
   - Identified edge cases

2. SOLUTION DESIGN
   - Proposed architecture
   - Necessary components/classes
   - Interfaces/Contracts
   - Data flow

3. IMPLEMENTATION PLAN
   - Step 1: [Detailed description]
   - Step 2: [Detailed description]
   - Step 3: [Detailed description]
   - [Add more steps as needed]

4. TESTING PLAN
   - Necessary unit tests
   - Necessary integration tests
   - Edge cases to test
   - Coverage target

5. DOCUMENTATION PLAN
   - Necessary code documentation
   - API documentation (if applicable)
   - README/docs updates

6. RISK IDENTIFICATION
   - Technical risks
   - Proposed mitigations

7. ESTIMATION
   - Estimated time per step
   - Total estimated time

Output format: Structured Markdown with clear sections.
```

---

## Usage Example

```
As a senior software architect, analyze this ticket and generate detailed implementation plan.

TICKET:
Add JWT authentication to system

FUNCTIONAL REQUIREMENTS:
- Login with email/password
- JWT token generation
- Token validation in requests
- Refresh token mechanism

NON-FUNCTIONAL REQUIREMENTS:
- Performance: <100ms for validation
- Security: Tokens expire in 1 hour
- Scalability: Stateless server

PROJECT CONTEXT:
- Stack: Python 3.10+, FastAPI, PostgreSQL
- Architecture: Clean Architecture with layers
- Patterns: Repository, Dependency Injection
- Structure: app/domain, app/application, app/infrastructure

[Continue with template...]
```

---

**Version**: 1.0  
**Last update**: 2026-01-15
