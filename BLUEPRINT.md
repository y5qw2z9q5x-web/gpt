Objective:
- Create a reusable in-repo "blueprint" skill that provides a structured workflow for turning vague requests into concrete deliverables.

Plan:
1. Create a new `blueprint` skill directory with a required `SKILL.md` file.
2. Add concise instructions that define planning, implementation, validation, and reporting phases.
3. Include an implementation-ready blueprint template in markdown.
4. Verify the skill file exists and is readable.

Acceptance checks:
- `test -f blueprint/SKILL.md`
- `sed -n '1,120p' blueprint/SKILL.md`
