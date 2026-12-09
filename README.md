# diagram-design (slim fork)

A slim fork of [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design),
cut down to one job: **reading a codebase and generating a self-contained HTML
architecture diagram** in Claude Code or Gemini CLI.

Supported diagram types: architecture (default), layer stack, dependency graph,
deployment, and sequence.

```
skills/diagram-design/
  SKILL.md                      # instructions the agent follows
  references/design-system.md   # colors, fonts, SVG primitives, connector rules, layout, budgets
  references/diagram-types.md   # one section per diagram type
  assets/                       # 3 templates (light, dark, full) + 1 example per type
  scripts/                      # self_check.py, verify_geometry.py
```

## Claude Code

```
/plugin marketplace add utham9/diagram-design
/plugin install diagram-design@diagram-design
```

Then ask: *"Generate an architecture diagram of this codebase."*

## Gemini CLI

Install it as an extension (the skill ships in `skills/`):

```
gemini extensions install https://github.com/utham9/diagram-design
```

Or link the skill folder directly:

```
mkdir -p ~/.gemini/skills
ln -s "$PWD/skills/diagram-design" ~/.gemini/skills/diagram-design
```

## Requirements

- Python 3 for the checkers (`self_check.py`, `verify_geometry.py`), standard library only.

## License

MIT. See `LICENSE`.
