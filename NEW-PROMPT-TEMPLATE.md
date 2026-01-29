# Template: New Prompt

This template should be used when creating a new artifact for the corporate prompts library.

## Instructions

1. Copy this template
2. Complete all metadata in the frontmatter
3. Replace the example content with your artifact
4. Assign a unique ID following the [taxonomy](TAXONOMY.md)
5. Place the file in the appropriate folder
6. Update the corresponding indexes

---

```markdown
---
ID: PR-[AREA]-[SUBAREA]-[NUMBER]
Area / Practice: [Development / Testing and Quality / Security / Documentation / Refactoring / Onboarding / Sustainability / Workflows]
Subarea: [See TAXONOMY.md for options]
Maturity level: [🟢 Basic / 🟡 Intermediate / 🔴 Advanced]
Prompt type: [Analysis / Generation / Review / Guide]
Compatibility: [ChatGPT, GitHub Copilot Chat / Universal / etc.]
Author: [Name / Team]
Version: v1.0
Date: YYYY-MM-DD
Status: [Draft / Approved / Deprecated]
---

# [Artifact Title]

## Purpose

[Clear description of the artifact's purpose. What problem does it solve? When to use it?]

## When to Use

- ✅ [Situation 1 where to use this artifact]
- ✅ [Situation 2 where to use this artifact]
- ❌ [Situation where NOT to use this artifact]

---

## [Main Section 1]

[Artifact content...]

### Subsection

[Additional details...]

---

## [Main Section 2]

[Additional content...]

---

## Usage Examples

### Example 1: [Description]

```
[Concrete usage example]
```

### Example 2: [Description]

```
[Another example]
```

---

## Best Practices

1. [Practice 1]
2. [Practice 2]
3. [Practice 3]

---

## Related Resources

- [Link to related artifact 1](path/file.md)
- [Link to related artifact 2](path/file.md)

---

**Version**: v1.0  
**Last update**: YYYY-MM-DD
```

---

## Guide for Completing Metadata

### ID

Format: `PR-[AREA]-[SUBAREA]-[NUMBER]`

- Consult [TAXONOMY.md](TAXONOMY.md) for area and subarea codes
- The number should be sequential within the category
- Example: `PR-DEV-IM-002` (second Development-Implementation prompt)

### Area / Practice

Select one of the main areas:
- Development
- Testing and Quality
- Security
- Documentation
- Refactoring
- Onboarding
- Sustainability
- Workflows

### Subarea

Consult [TAXONOMY.md](TAXONOMY.md) for the complete list of available subareas.

### Maturity Level

- **🟢 Basic**: Introductory guides, fundamentals, first steps
- **🟡 Intermediate**: Complete processes, multiple steps, advanced techniques
- **🔴 Advanced**: Specialized agents, complex workflows, optimizations

### Prompt Type

- **Analysis**: Analyzes code, identifies problems, diagnoses bugs
- **Generation**: Generates code, documentation, tests
- **Review**: Reviews and validates code, quality, security
- **Guide**: Provides step-by-step processes, methodologies

### Compatibility

List compatible AI tools:
- `ChatGPT, GitHub Copilot Chat` - For specific prompts
- `Universal` - For general checklists and guides
- `ChatGPT, GitHub Copilot Chat, Azure OpenAI` - For multiple tools

### Status

- **Draft**: In development, not ready for use
- **Approved**: Ready for production use
- **Deprecated**: Obsolete, do not use (keep for reference)

## File Location

Place the file in the appropriate folder according to type:

- **Templates**: `templates/prompts/` or `templates/workflows/`
- **Agents**: `agents/`
- **Checklists**: `checklists/`
- **Golden Paths**: `golden-paths/`
- **Playbooks**: `playbooks/` or `playbooks/workflows/`
- **Promptpacks**: `promptpacks/[technology]/`

## Index Updates

After creating the file, update:

1. [INDEX.md](INDEX.md) - Add the new artifact to the complete table
2. Area index - Add to `indexes/[area].md`
3. Type index - Add to `indexes/[type].md`

---

**Note**: This template is just a guide. Adapt the structure according to the specific needs of your artifact.
