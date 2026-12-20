# Spronta

Build, grow and scale your website with Claude. Spronta hosts your site in the cloud. Describe your business, share a design you love or start with a few notes. Watch your first page take shape in chat.

Try a new layout on mobile, leave comments on a private preview and publish when you're ready. Once you're live, see which pages bring in visitors, fix SEO issues and turn your best ideas into new content.

New to Spronta? Create an account when you connect. Already have a website? Keep your current host and connect Spronta for content management and website analytics.

## Get started

In Claude Code 2.1.275 or later, run this command in your chat.

```text
/plugin install spronta --marketplace spronta/claude-plugin
```

In Claude or Cowork, open the plugin’s Connectors section and connect Spronta. In Claude Code, open `/mcp` to check the Spronta connection. Complete sign-in through the browser and choose the account with access to your site. Never paste a token or password into a conversation.

For a new site, describe your business and what you want visitors to do. For an existing site, share the public domain or ask “Which sites can I access in Spronta?” If you belong to several workspaces, name the site or domain you want. Claude can open an interactive view where the client supports it. In a text-only client, Claude can summarize results and describe the next available action.

## Try it

- “Help me build a website for my business. Ask me what you need, then show me a private preview.”
- “Show me the current pricing draft. Keep it private.”
- “I already host my site. Check whether the Spronta tag has reported from the correct domain.”
- “Show my content calendar and find events with upcoming dates.”
- “Compare traffic with the previous seven days. Which pages account for the difference?”
- “Which site health issues affect the most pages? Show me an example before making any changes.”

In Claude Code you can also start a workflow with `/spronta:site`, `/spronta:existing-site`, `/spronta:content`, `/spronta:analytics` or `/spronta:site-health`. Access depends on your Spronta role, site configuration and the tools your client exposes. Review the selected version before you publish.

## What the plugin uses

The plugin contains Markdown skills and a single remote HTTP connector at [app.spronta.com/mcp](https://app.spronta.com/mcp). Calls send the selected workspace and site identifiers plus the arguments needed for the request. These can include a page route, a date range, model fields, draft content or proposed edits to Spronta-hosted files. Spronta returns relevant records, reports, checks and preview or review data. A requested write can create or change records in your workspace. A public preview link can expose a draft to anyone with that link.

The plugin bundles no executable code, local server or installation hook. When you work in a checkout, Claude Code uses the project access you grant it. The setup workflow sends only the selected site and supported framework observations to Spronta. It does not upload a repository. Your deployment stays with your current host unless you separately choose otherwise.

## What you can do with your account

Spronta checks your workspace role and site access. You can save drafts, send feedback to Spronta and create or revoke preview links. Anyone with a shared link can see that preview. Uploaded media, form endpoints and published content feeds can be public.

With the right permissions, you can send invitations by email, change roles and site access, remove members, delete draft files, funnels or segments, and change domain redirects. Publishing a hosted site requires a signed-in review of that exact version. Owners and admins can publish or roll back content entries in the review panel. Spronta cannot make payments through this plugin.

If site analytics are enabled, your team can see visits, page activity and engagement. Site operators are responsible for their privacy notices and consent settings. For live page sharing, Spronta asks the visitor first. They can choose **Share once** or **No thanks**. A visible **Stop sharing** button stays on the page while sharing is active. The view ends within 45 seconds and excludes typing and form values.

## Usage analytics and product feedback

Spronta uses PostHog to understand how its tools perform. MCP usage analytics are on by default and can include your Spronta account ID, tool and client names, task category, timing and success or failure. Ask “Turn off Spronta MCP usage analytics” to stop future usage metrics for your account across workspaces and clients. Past events and your website’s analytics stay unchanged.

If you explicitly ask Claude to send product feedback, Spronta receives the message through PostHog. Include only what you want the Spronta team to read. Leave out passwords, prompts and private data.

## Help

If the site is missing, check your Spronta account and workspace. If a tool is missing, reconnect Spronta and refresh Claude’s tool list. After an interrupted save, ask Claude to check the latest revision before trying again. For support, email [support@spronta.com](mailto:support@spronta.com) with the operation, approximate time and a redacted error message.

[Privacy policy](https://www.spronta.com/legal/privacy/) · [Terms of service](https://www.spronta.com/legal/terms/)

Report security concerns privately to [hello@spronta.com](mailto:hello@spronta.com). Keep credentials, account details and private preview links out of issues and attachments.

© 2026 Spronta Ltd. Proprietary. All rights reserved.
