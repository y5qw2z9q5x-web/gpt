---
name: blueprint
description: Use a lightweight blueprint workflow to transform a user request into a concrete implementation plan, then produce the requested artifact with clear acceptance checks.
---

# Blueprint Skill

Use this skill when a user asks to "use the blueprint" or wants a structured build process.

## Workflow

1. **Clarify the target artifact**
   - Identify what should be created (code module, document, feature, or scaffold).
   - Infer constraints from repository context when requirements are sparse.

2. **Draft the blueprint**
   - Define objective in one sentence.
   - List 3-6 implementation steps.
   - Define acceptance checks (commands or observable outcomes).

3. **Create the artifact**
   - Implement only what is required by the blueprint.
   - Keep files minimal and focused.

4. **Validate**
   - Run acceptance checks from the blueprint.
   - Capture outcomes and adjust if checks fail.

5. **Report**
   - Summarize what was built.
   - Include checks executed and next steps.

## Blueprint Template

Use this template before implementation:

```md
Objective:
- <single sentence describing final deliverable>

Plan:
1. <step>
2. <step>
3. <step>

Acceptance checks:
- <command or manual check>
- <command or manual check>
```
