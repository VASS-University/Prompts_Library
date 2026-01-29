# Prompts Library

Welcome to the VASS University prompts library. This library contains reusable artifacts organized and cataloged to facilitate AI-assisted development.

## What is this library?

This library contains **36 reusable artifacts** organized in different categories:

- **Templates**: Templates for generating effective prompts
- **Agents**: Specialized agent configurations
- **Checklists**: Verification lists for quality and security
- **Golden Paths**: Optimized step-by-step guides
- **Playbooks**: Complete processes and methodologies
- **Promptpacks**: Collections of prompts by technology

## Structure

```
prompts-library/
├── INDEX.md                    # Master index
├── TAXONOMY.md                 # Classification taxonomy
├── NEW-PROMPT-TEMPLATE.md      # Template for new prompts
├── README.md                   # This file
├── agents/                     # Specialized agents
├── checklists/                 # Verification lists
├── golden-paths/               # Step-by-step guides
├── playbooks/                  # Complete processes
├── promptpacks/                # Prompts by technology
├── templates/                  # Reusable templates
└── indexes/                    # Indexes by area and type
```

## Navigation

### By Practice Area

- [Development](indexes/development.md) - 14 artifacts
- [Testing and Quality](indexes/testing.md) - 6 artifacts
- [Security](indexes/security.md) - 2 artifacts
- [Documentation](indexes/documentation.md) - 1 artifact
- [Refactoring](indexes/refactoring.md) - 5 artifacts
- [Onboarding](indexes/onboarding.md) - 2 artifacts
- [Sustainability](indexes/sustainability.md) - 1 artifact
- [Workflows](indexes/workflows.md) - 2 artifacts

### By Artifact Type

- [Templates](indexes/templates.md) - 10 artifacts
- [Agents](indexes/agents.md) - 6 artifacts
- [Checklists](indexes/checklists.md) - 3 artifacts
- [Golden Paths](indexes/golden-paths.md) - 4 artifacts
- [Playbooks](indexes/playbooks.md) - 5 artifacts
- [Promptpacks](indexes/promptpacks.md) - 8 artifacts

### Complete Index

See the [master index](INDEX.md) for a complete list of all artifacts.

## Metadata

Each artifact includes structured metadata at the beginning of the file:

```yaml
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
```

### Metadata Fields

- **ID**: Unique artifact identifier (format: `PR-[AREA]-[SUBAREA]-[NUMBER]`)
- **Area / Practice**: Main area (Development, Testing, Security, etc.)
- **Subarea**: Specific subcategory (Implementation, Code Review, etc.)
- **Maturity level**: 🟢 Basic, 🟡 Intermediate, 🔴 Advanced
- **Prompt type**: Analysis, Generation, Review, Guide
- **Compatibility**: Compatible AI tools
- **Author**: Creator or responsible team
- **Version**: Artifact version
- **Date**: Creation or last update date
- **Status**: Draft, Approved, Deprecated

## How to Use

### 1. Find an Artifact

- Use the [master index](INDEX.md) to see all artifacts
- Navigate by [area](indexes/) or [type](indexes/) according to your need
- Consult the [taxonomy](TAXONOMY.md) to understand the classification

### 2. Use an Artifact

1. Open the artifact file
2. Read the metadata to understand its purpose and compatibility
3. Copy and adapt the content according to your need
4. Follow the included instructions and examples

### 3. Contribute a New Artifact

1. Use the [template for new prompts](NEW-PROMPT-TEMPLATE.md)
2. Complete all metadata
3. Assign a unique ID following the [taxonomy](TAXONOMY.md)
4. Place the file in the appropriate folder
5. Update the corresponding indexes

## ID System

IDs follow the format: `PR-[AREA]-[SUBAREA]-[NUMBER]`

**Examples:**
- `PR-DEV-IM-001` - Development, Implementation, first prompt
- `PR-QA-CO-001` - Testing/Quality, Code Review, first prompt
- `PR-SEC-AU-001` - Security, Audit, first prompt

See the [taxonomy](TAXONOMY.md) for complete area and subarea codes.

## Maturity Levels

- **🟢 Basic**: Introductory guides, fundamentals, first steps
- **🟡 Intermediate**: Complete processes, multiple steps, advanced techniques
- **🔴 Advanced**: Specialized agents, complex workflows, optimizations

## Compatibility

Artifacts are compatible with different AI tools:

- **ChatGPT**: Compatible with ChatGPT (OpenAI)
- **GitHub Copilot Chat**: Compatible with GitHub Copilot Chat
- **Azure OpenAI**: Compatible with Azure OpenAI
- **Universal**: Compatible with all AI tools

## Maintenance

### Updating Artifacts

1. Update the version in metadata
2. Update the date
3. Document changes in the file
4. Update the master index if classification changes

### Deprecation

If an artifact is obsolete:

1. Change the status to "Deprecated" in metadata
2. Add a note explaining why it's deprecated
3. Suggest alternatives if they exist
4. Keep the file for historical reference

## Related Resources

- [Taxonomy](TAXONOMY.md) - Complete classification system
- [Template for New Prompts](NEW-PROMPT-TEMPLATE.md) - Guide for creating new artifacts
- [Master Index](INDEX.md) - Complete list of artifacts

## Contact and Support

For questions, suggestions or contributions:
- AI-DLC Team
- Consult the metadata of each artifact for the specific author

---

**Library version**: v1.0  
**Last update**: 2026-01-15  
**Total artifacts**: 36
