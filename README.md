# Relativity aiR for Google Antigravity

This plugin connects [Google Antigravity](https://antigravity.google) to the Relativity aiR MCP server. Antigravity signs you in to your own Relativity aiR instance with OAuth 2.0, and every action runs with your Relativity permissions.

## Before you start

A Relativity System Administrator creates an OAuth2 client in your Relativity aiR instance:

1. Open the **OAuth2 Client** tab and select **New OAuth2 Client**.
2. Enter these values:

   | Field | Value |
   |---|---|
   | Name | Google Antigravity |
   | Flow Grant Type | Code |
   | Redirect URLs | `https://antigravity.google/oauth-callback` |
   | Allow Refresh Tokens | Yes |

3. Save the client and copy its **Client ID**.

## Install the plugin

Name the plugin folder `relativity`, then install it:

```
git clone https://github.com/relativitydev/relativity-antigravity-plugin relativity
cd relativity
agy plugin install .
```

> **The folder name matters.** Antigravity names each tool `mcp_<folder>_<server>_<tool>` and disables any tool whose name is longer than 64 characters. In a folder with a longer name, such as `relativity-antigravity-plugin`, about 30 Relativity tools are disabled, including `relone_list_workspaces`.

## Set up the plugin

1. Enter the two values the plugin asks for:
   - **Relativity aiR hostname:** your instance hostname, for example `yourinstance.relativity.one`. Leave out `https://`, `/mcp` and any trailing slash.
   - **Relativity OAuth2 Client ID:** the Client ID from the step above.
2. On the plugin's **Accounts** tab, select **Authenticate** (or **Restart sign-in**), sign in to Relativity aiR in the browser window that opens, then paste the authorization code into **Paste code** and click **Submit**.

For a fuller walkthrough, including troubleshooting, see [docs/antigravity-setup.md](docs/antigravity-setup.md).

To check the connection, ask: *Am I connected to Relativity aiR? Which instance?*

## Contents

| File | Purpose |
|---|---|
| `plugin.json` | Plugin manifest |
| `mcp_config.json` | Remote MCP server (`https://<host>/mcp`) with OAuth and the two setup variables |
| `assets/logo.png` | Plugin logo |
| `docs/antigravity-setup.md` | Setup page: OAuth2 client, install, sign-in and troubleshooting |

## Validate locally

```
agy plugin validate --strict .
```

## License

See [LICENSE](LICENSE).
