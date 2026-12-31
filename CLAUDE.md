# fink-skills

Fink's Claude Code skills marketplace. A plugin repository for sharing team skills.

## Structure

- `plugin.json` — Plugin manifest (name, version, skills path)
- `skills/<skill-name>/SKILL.md` — Each skill lives in its own directory
- `_template/SKILL.md` — Copy-paste starter for new skills

## Adding a Skill

1. Copy `_template/SKILL.md` to `skills/<name>/SKILL.md`
2. Fill in the YAML frontmatter (`name`, `description`, `version`, `metadata.author`)
3. Write clear instructions for when and how Claude should use the skill
4. Open a PR
