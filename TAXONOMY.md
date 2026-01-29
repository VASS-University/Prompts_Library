# Prompts Library Taxonomy

## Main Areas

| Code | Area | Description |
|------|------|-------------|
| DEV | Development | Software development (Backend, Frontend, Full-stack) |
| QA | Testing and Quality | Testing, code quality, code review |
| SEC | Security | Security, audit, vulnerabilities |
| DOC | Documentation | Technical documentation, onboarding |
| REF | Refactoring | Code improvement, technical debt reduction |
| ONB | Onboarding | New developer integration |
| SUP | Sustainability | Program maintenance and evolution |
| WKF | Workflows | Complete processes and workflows |

## Subareas

| Code | Subarea | Description |
|------|---------|-------------|
| BE | Backend | Backend development (APIs, services, business logic) |
| FE | Frontend | Frontend development (UI, components, interactions) |
| FS | Full-stack | Full-stack development |
| UT | Unit Testing | Unit tests |
| IT | Integration Testing | Integration tests |
| CO | Code Review | Code review |
| IM | Implementation | Feature implementation, new code |
| AU | Audit | Code, security, quality audit |
| GE | Generation | Code, documentation generation |
| AN | Analysis | Code analysis, debugging, diagnostics |
| DB | Debugging | Bug debugging and resolution |
| PL | Planning | Feature planning, architecture |
| RE | Refactoring | Code refactoring |
| TE | Templates | Reusable templates |
| CH | Checklists | Verification lists |
| GP | Golden Paths | Optimized step-by-step guides |
| PB | Playbooks | Complete processes and methodologies |
| PP | Promptpacks | Prompt collections by technology |
| WF | Workflows | Agentic workflows |

## Maturity Levels

| Emoji | Level | Description |
|-------|-------|-------------|
| 🟢 | Basic | Introductory guides, fundamentals, first steps |
| 🟡 | Intermediate | Complete processes, multiple steps, advanced techniques |
| 🔴 | Advanced | Specialized agents, complex workflows, optimizations |

## Prompt Types

| Type | Description | Examples |
|------|-------------|----------|
| Analysis | Analyzes code, identifies problems, diagnoses bugs | Code review, debugging, audit |
| Generation | Generates code, documentation, tests | Implementation, templates, promptpacks |
| Review | Reviews and validates code, quality, security | Checklists, code review |
| Guide | Provides step-by-step processes, methodologies | Golden paths, playbooks, workflows |

## Compatibility

| Tool | Description |
|------|-------------|
| ChatGPT | Compatible with ChatGPT (OpenAI) |
| GitHub Copilot Chat | Compatible with GitHub Copilot Chat |
| Azure OpenAI | Compatible with Azure OpenAI |
| Claude | Compatible with Claude (Anthropic) |
| Universal | Compatible with all AI tools |

## File Type to Classification Mapping

### Templates
- **Type**: Generation / Guide
- **Area**: Depends on content (DEV, QA, SEC, etc.)
- **Subarea**: Depends on content (IM, CO, DB, etc.)

### Agents
- **Type**: Generation / Analysis
- **Area**: Depends on agent (DEV, QA, SEC, DOC, REF, ONB)
- **Subarea**: Generally GE (Generation) or AN (Analysis)
- **Level**: 🔴 Advanced

### Checklists
- **Type**: Review
- **Area**: QA, SEC, DEV
- **Subarea**: CO (Code Review), AU (Audit)
- **Level**: 🟡 Intermediate

### Golden Paths
- **Type**: Guide
- **Area**: DEV, QA, REF
- **Subarea**: IM (Implementation), UT (Unit Testing), RE (Refactoring)
- **Level**: 🟡 Intermediate

### Playbooks
- **Type**: Guide
- **Area**: DEV, QA, REF, SUP
- **Subarea**: WF (Workflows), PB (Playbooks)
- **Level**: 🟡 Intermediate / 🔴 Advanced

### Promptpacks
- **Type**: Generation
- **Area**: DEV
- **Subarea**: PP (Promptpacks)
- **Level**: 🟢 Basic / 🟡 Intermediate
- **Note**: Technology-specific (Python, Java, JavaScript, etc.)

## ID Examples

- `PR-DEV-IM-001` - Development, Implementation, first prompt
- `PR-QA-CO-001` - Testing/Quality, Code Review, first prompt
- `PR-SEC-AU-001` - Security, Audit, first prompt
- `PR-DOC-ON-001` - Documentation, Onboarding, first prompt
- `PR-REF-RE-001` - Refactoring, Refactoring, first prompt
- `PR-WKF-WF-001` - Workflows, Workflows, first prompt
