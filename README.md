# Plugin Demand Radar

By Learning Circus Studios.

Find out which Claude plugins and MCP tools people actually install, see what is rising, and get a scored list of plugin ideas worth building.

## Install

In Claude, open the plugin directory and add **Plugin Demand Radar**. In Claude Code:

```
/plugin install plugin-demand-radar --marketplace LearningCircusStudios/plugin-demand-radar
```

## Skills

- **demand-radar**: full scan. Ranks Claude plugins by real install counts, pulls npm, PyPI and GitHub signals for each, scores them 0 to 100, and sorts ideas into BUILD, BEAT or SKIP with the reason for each.
- **idea-check**: checks one plugin idea for existing competitors and demand, and gives a verdict.

## Try it

- "Run the demand radar"
- "What are the most installed Claude plugins right now?"
- "Is there demand for a plugin that turns meeting notes into invoices?"

## Data

Public sources only: Anthropic's published plugin install stats, the Claude plugin directory, npm, PyPI, GitHub and public MCP registries. No accounts, keys or connectors needed. The plugin never invents numbers; missing data is labeled "not available". Other assistants' stores do not publish install counts, so the plugin reports only whether an equivalent tool is listed there.

## License

MIT
