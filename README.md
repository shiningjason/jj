# jj

A personal Claude Code plugin.

## Install

```bash
# Via plugin directory (for local development)
claude --plugin-dir /path/to/jj

# Or add as a marketplace plugin
/plugin marketplace add shiningjason/jj
```

## Usage

```
/jj:hello    # A friendly greeting
```

## Structure

```
├── .claude-plugin/plugin.json   # Plugin manifest
├── skills/                      # Slash command skills
├── agents/                      # Subagent definitions
└── hooks/                       # Event handlers
```

## License

MIT
