# Completa plugin for Grok Build

Connects Grok Build to [Completa](https://completa.studio), the remote MCP server that builds, changes, deploys and
monitors business apps for the organization and team you are signed in to.

Describe the app you need and Grok plans it, writes it from a Completa template, connects it to your team's data
sources and deploys it. Change existing apps in a draft while the live app keeps running, run a go-live check, deploy
to Dev, Test or Live, and see an app's health, logs and versions.

## What this plugin contains

One remote MCP server, and nothing else: no skills, hooks, commands, scripts or local code.

| Component | Value |
| --- | --- |
| MCP server | `completa`, Streamable HTTP, `https://mcp.completa.studio/mcp` (`.mcp.json`) |

## Network endpoints and credentials

- **Endpoint:** `https://mcp.completa.studio` only (the MCP server and its OAuth endpoints).
- **Credentials:** none are stored in this plugin. On first use Grok opens a browser sign-in (OAuth 2.1 with PKCE);
  you sign in with your Completa account. Tokens are held by Grok, not written to disk by this plugin.
- **Access:** every tool acts as you, limited to your role in the team that is active on the Completa website.

## Requirements

A Completa account that belongs to a team. Ask your Completa organization admin, or see
[app.completa.studio/mcp](https://app.completa.studio/mcp).

## Try it

1. "Build me an app that shows stock buffers per location from our data mart."
2. "Add a zone filter to the Buffer Health dashboard."
3. "Is Buffer Health ready to go live?"
4. "Put Buffer Health live."
5. "Why is the Order Book app failing?"

## Privacy and support

- Privacy policy: https://app.completa.studio/legal/privacy
- Help and troubleshooting: https://app.completa.studio/mcp
- Support: support@completa.studio

## License

MIT, see [LICENSE](LICENSE).
