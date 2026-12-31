# Contributing

## Adding a New Skill

1. **Copy the template**
   ```bash
   cp -r _template skills/your-skill-name
   ```

2. **Edit `skills/your-skill-name/SKILL.md`**
   - Set `name` to match the directory name
   - Write a clear `description` — this is what Claude uses to decide when to trigger your skill
   - Add your instructions in markdown

3. **Open a PR**
   - CI will validate that your SKILL.md has valid frontmatter
   - Get a review from the team

## Skill Design Tips

- **Be specific in `description`** — include trigger phrases like "Use when the user asks to..."
- **Structure with sections**: "When to Use", "Instructions", "Rules"
- **Include examples** of commands or workflows where helpful
- **Keep it focused** — one skill per concern, not a kitchen sink

## Frontmatter Reference

```yaml
---
name: fink-skill-name          # Required. Must match directory name.
description: "..."             # Required. When should Claude activate this?
version: "1.0.0"              # Required. Semver.
metadata:
  author: your-name           # Optional but recommended.
---
```

## Supporting Files

Skills can include helper scripts or resources alongside SKILL.md:

```
skills/your-skill/
├── SKILL.md
└── scripts/
    └── helper.sh
```
