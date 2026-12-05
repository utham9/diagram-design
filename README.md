# diagram-design (slim fork)

A slim fork of [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design).
It keeps only the files that Claude Code and Gemini CLI use.

- `skills/diagram-design/` is the Agent Skill (`SKILL.md`, `references/`, `assets/`, `scripts/`).
- `commands/` holds the Claude Code slash commands.
- `.claude-plugin/` holds the Claude Code plugin and marketplace manifests.

## Claude Code

```
/plugin marketplace add utham9/diagram-design
/plugin install diagram-design@diagram-design
```

## Gemini CLI

Link the skill folder into the Gemini CLI skills folder:

```
mkdir -p ~/.gemini/skills
ln -s "$PWD/skills/diagram-design" ~/.gemini/skills/diagram-design
```

## Optional dependencies

PNG and PDF export need Playwright: `pip install playwright && playwright install chromium`.

## License

MIT. See `LICENSE` and `THIRD_PARTY_LICENSES.md`.
