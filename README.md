# Spronta for Claude

Build and grow your site with Claude

The [Spronta plugin](plugins/spronta/README.md) provides five skills and one remote connection to Spronta. Find a site, edit a private draft, work with content models, compare pageviews or investigate a health report.

## Install in Claude Code

Run these commands in a terminal

```sh
claude plugin marketplace add spronta/claude-plugin
claude plugin install spronta@spronta-plugins
```

From a local checkout, use `claude plugin marketplace add ./` instead. For a single session, use `claude --plugin-dir ./plugins/spronta`. Run `/mcp` to check the Spronta connection, finish sign-in and ask “Which websites can I access?”

## Use in Claude or Cowork

Connect Spronta from the plugin’s Connectors section. For a private plugin upload where supported, archive the contents of `plugins/spronta/`, including the hidden `.claude-plugin/plugin.json` and `.mcp.json` files. Keep the marketplace manifest outside that archive.

[Setup, example prompts and troubleshooting](plugins/spronta/README.md) · [Hosted MCP guide](https://www.spronta.com/docs/agents-api/mcp-server/)

## Check the package

```sh
claude plugin validate --strict .
claude plugin validate --strict ./plugins/spronta
```

The package contains only documentation, skills and manifests. It needs no local server or setup script. Never add credentials, customer files, private preview links or account details to this repository. Report security concerns privately to [hello@spronta.com](mailto:hello@spronta.com) and leave sensitive details out of public issues.

© 2026 Spronta Ltd. Proprietary. All rights reserved.
