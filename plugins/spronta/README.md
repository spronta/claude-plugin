# Spronta

Build and grow your site with Claude

Ask Claude to preview a page, draft an entry in your existing content model or find the pages that brought in the most traffic. Spronta uses your workspace permissions. You can also connect an existing site while keeping it with its current host.

## Connect your account

1. In Claude or Cowork, open the plugin’s Connectors section and connect Spronta. In Claude Code, check the connection with `/mcp`. Your organization may need to enable the connector first.
2. Complete sign-in through Spronta’s authorization screen. Keep passwords, codes and tokens out of chat.
3. Ask “Which sites can I access in Spronta?” If several match, choose the intended workspace and domain before editing.

Website previews require a supported Spronta-hosted site. Analytics needs data and the appropriate role. A published health report requires a completed scan. Where interactive panels are unavailable, Claude can summarize the results in text.

## Try a task

| In Claude Code | Example request |
| --- | --- |
| `/spronta:site` | Show my current pricing draft. Keep it private. |
| `/spronta:existing-site` | Check whether my external site has reported a Spronta tag from the expected domain. |
| `/spronta:content` | Show my content models and find entries with upcoming dates. |
| `/spronta:analytics` | Which pages got the most views in the last 14 days? Include the counts. |
| `/spronta:site-health` | Which issue affects the most pages? Show an example before making any changes. |

A draft stays private until a separate release or sharing action. A preview link shared publicly may be accessible to anyone with the link. Confirm the target and revision before approving a release.

## Data and permissions

The bundled skills connect to [Spronta’s hosted MCP server](https://www.spronta.com/docs/agents-api/mcp-server/) at `https://app.spronta.com/mcp`. A tool call sends the selected site or workspace and the arguments needed for that task. These can include a date range, page path, content fields or edits to Spronta-hosted files. Results can include private website content, site reports or account and member details. Requested writes can modify records in the connected workspace. Enabled integrations may involve additional services.

The plugin contains no executable code, hooks or local server. In Claude Code, the existing-site workflow uses the project access you grant. Its setup check uses framework information and installation observations without uploading your checkout. Keep credentials and private source files local.

## Troubleshooting

If a site is missing, check the signed-in account and workspace. If a tool is unavailable, refresh the connection and check your site permissions. For an interrupted save, ask Claude to inspect the latest revision before retrying.

Read the [setup guide](https://www.spronta.com/docs/agents-api/mcp-server/) or email [support@spronta.com](mailto:support@spronta.com) with the action, approximate time and a redacted error. Report security concerns privately to [hello@spronta.com](mailto:hello@spronta.com). Never attach tokens or private preview links.

[Privacy policy](https://www.spronta.com/legal/privacy/) · [Terms of service](https://www.spronta.com/legal/terms/)

© 2026 Spronta Ltd. Proprietary. All rights reserved.
