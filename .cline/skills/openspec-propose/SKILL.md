# Skill: openspec-propose

Create a new OpenSpec change for the Armenian Learn project.

## When to use
User wants to propose a feature or fix (e.g. "add word counter", "improve flip animation").

## Steps
1. Ask user for change name or description (kebab-case).
2. Create `openspec/changes/<change-name>/`.
3. Write `proposal.md` with Intent, Scope, Approach.
4. Write `tasks.md` as a checklist referencing `index.html` only.
5. Stop and present artifacts to user for review before implementation.
6. Do NOT modify code until user approves.

## Conventions
- Only edit `index.html` per AGENTS.md rules.
- Do not change the `W` word list without explicit task.