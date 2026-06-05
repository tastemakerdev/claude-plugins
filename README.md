# TasteMaker plugins for Claude Code

Official [Claude Code](https://claude.com/claude-code) plugin marketplace for
**[TasteMaker](https://tastemakerdev.com)** — pull your brand kit (colors,
typography, logo, design tokens) into your coding tool and apply it to the
project you're working in.

## Install

In Claude Code:

```bash
/plugin marketplace add tastemakerdev/claude-plugins
/plugin install tastemaker@tastemakerdev
```

That's it — installing the plugin wires up the TasteMaker MCP server and the
`apply-brand` skill. The first time you use it, connect over OAuth:

```bash
/mcp            # select "tastemaker" → Authenticate (opens your browser)
```

## What you get

The **`tastemaker`** plugin bundles:

- **The TasteMaker MCP server** (`https://tastemakerdev.com/mcp/`, read-only,
  OAuth) — tools to list your brands, pull a brand kit, and fetch the generated
  Agent Skill, plus token resources (`brand://{slug}/tokens.css` and
  `/tailwind`).
- **The `apply-brand` skill** — guides Claude through finding your brand,
  pulling its tokens, detecting your project's styling stack (Tailwind, plain
  CSS, Radix, shadcn/ui, MUI, …), and applying the brand without trampling your
  existing styles.

## Without the plugin

You can also add just the MCP server directly:

```bash
claude mcp add --transport http --scope user tastemaker https://tastemakerdev.com/mcp/
```

## Updating

```bash
/plugin marketplace update tastemakerdev
```

## Links

- TasteMaker: https://tastemakerdev.com
- Docs: https://tastemakerdev.com/docs/mcp
- Registry: `com.tastemakerdev/tastemaker` at registry.modelcontextprotocol.io
