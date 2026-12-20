# Spronta

Build and grow your site with Claude. Start with your idea for a website or connect one you already run.

This marketplace contains the [Spronta plugin](plugins/spronta/README.md) from Spronta Ltd. The plugin includes five skills and connects to Spronta over HTTPS. It needs no local server, hooks or build step.

## Claude Code

Register the Spronta marketplace and install the plugin.

```sh
claude plugin marketplace add spronta/claude-plugin
claude plugin install spronta@spronta-plugins
```

For a single session, run `claude --plugin-dir ./plugins/spronta` instead. Connect to create an account or sign in. Describe the site you want or name the one you already have.

## Claude and Cowork

Use the standalone plugin in `plugins/spronta`. To prepare a ZIP for upload, archive the contents of that directory, including the hidden `.claude-plugin/plugin.json` and `.mcp.json` files. Keep the marketplace manifest outside the upload. Add the plugin under Customize, connect Spronta and complete sign-in.

[Setup and examples](plugins/spronta/README.md) · [Connection guide](https://www.spronta.com/docs/agents-api/mcp-server/)

## Check the package

Run these checks from the repository root with Claude Code 2.1.353 or later. Earlier validators may flag the directory privacy link as an unknown field.

```sh
claude plugin validate --strict .
claude plugin validate --strict ./plugins/spronta
```

Report security concerns privately to [hello@spronta.com](mailto:hello@spronta.com). Keep credentials, account details and private preview links out of issues and attachments.

© 2026 Spronta Ltd. Proprietary. All rights reserved.
