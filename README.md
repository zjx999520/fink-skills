# fink-skills

Fink's shared Claude Code skills marketplace. Install once, get access to all company skills.

## Quick Start

Add to your `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "fink-skills": {
      "source": { "source": "github", "repo": "zjx999520/fink-skills" }
    }
  },
  "enabledPlugins": {
    "fink-skills@fink-skills": true
  }
}
```

## Available Skills

| Skill | Description |
|-------|-------------|
| [tripletex](skills/tripletex/SKILL.md) | Tripletex time tracking via tripletex/finkletex CLIs |
| [slidedeck](skills/slidedeck/SKILL.md) | Generate single-file HTML slide decks with themes |

## Adding Skills

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add new skills to the marketplace.
