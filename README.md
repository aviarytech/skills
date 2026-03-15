<p align="center">
  <img src="./banner.svg" alt="Aviary Skills" width="100%"/>
</p>

A curated collection of agent skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Skills

| Skill | Description |
|-------|-------------|
| **[creative-coding-mentor](creative-coding-mentor/)** | Guides Claude in producing high-quality creative coding sketches, generative art, and computational design. Covers ideation, aesthetic principles, controlled randomness, organic forms, color theory, and more. Based on *Learning Creative Coding* by Stig Møller Hansen. |

## Installation

Add a skill to your project by copying the skill directory into your project and referencing it from your `CLAUDE.md`:

```
/install-skill creative-coding-mentor
```

Or manually add to your `.claude/settings.json`:

```json
{
  "skills": ["./creative-coding-mentor/SKILL.md"]
}
```

## License

Individual skills may have their own licenses — see each skill's `SKILL.md` for details.
