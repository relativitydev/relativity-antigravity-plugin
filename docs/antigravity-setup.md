# Google Antigravity

This topic describes how to set up and use Google Antigravity with the Relativity MCP server through the Relativity aiR plugin.

## Prerequisites

Before beginning, you must have the following:

- System Administrator access in Relativity to create OAuth2 clients.
- Google Antigravity, with the `agy` command-line tool available. See the [Antigravity documentation](https://antigravity.google/docs/cli/plugins) for installation.
- Git, to download the plugin.

## Setting up Antigravity

Complete these steps to connect Antigravity to Relativity aiR:

1. [Create a Relativity OAuth2 client](#create-a-relativity-oauth2-client)
2. [Install the plugin](#install-the-plugin)
3. [Enter your instance details](#enter-your-instance-details)
4. [Authorize and verify the connection](#authorize-and-verify-the-connection)

### Create a Relativity OAuth2 client

Create an OAuth2 client in Relativity that Antigravity will use to authenticate.

1. In Relativity, navigate to the **OAuth2 Client** tab.
2. Click **New OAuth2 Client** and fill in the following values:

   | Field | Value |
   | --- | --- |
   | Name | Google Antigravity (or any descriptive name) |
   | Flow Grant Type | Code |
   | Redirect URLs | `https://antigravity.google/oauth-callback` |
   | Allow Refresh Tokens | Yes |

3. Click **Save**.
4. Copy the **Client ID**. The plugin needs only the Client ID, not the Client Secret.

> **Important:** The Flow Grant Type must be **Code**. A client set to Client Credentials can request tokens directly, but it cannot sign a user in through the browser, and Relativity shows an error page when you try.

### Install the plugin

Download the plugin into a folder named `relativity`, then install it:

```
git clone https://github.com/relativitydev/relativity-antigravity-plugin relativity
cd relativity
agy plugin install .
```

> **The folder name matters.** Antigravity names each tool `mcp_<folder>_<server>_<tool>` and disables any tool whose name is longer than 64 characters. In a folder with a longer name, about 30 Relativity tools are disabled, including `relone_list_workspaces`.

### Enter your instance details

Antigravity asks for two values when you install the plugin:

| Value | What to enter |
| --- | --- |
| Relativity aiR hostname | Your Relativity aiR hostname, for example `yourinstance.relativity.one`. Do not include `https://`, `/mcp`, or a trailing slash. |
| Relativity OAuth2 Client ID | The Client ID you copied when you created the OAuth2 client. |

To find your hostname, look at the first part of the web address in your browser after you sign in to Relativity aiR. If your Relativity login URL is `https://yourinstance.relativity.one/Relativity/Identity/login`, the hostname is `yourinstance.relativity.one`.

### Authorize and verify the connection

The first time you use the plugin, you must sign in to Relativity.

1. In Antigravity, open the **Relativity aiR** plugin and go to the **Accounts** tab.
2. Start the sign-in. Select **Authenticate**, or **Restart sign-in** if you have tried before.
3. Complete the Relativity login flow in the browser window that opens.
4. Copy the authorization code that is shown after you sign in, paste it into the **Paste code** box in Antigravity, and click **Submit**.
5. Start a new chat and send a test prompt to confirm the connection is working. For example: *Am I connected to Relativity aiR? Which instance?*

## Frequently asked questions

These answers cover common questions about connecting Antigravity to Relativity.

**Who needs to authorize the plugin?**

Each user must sign in once with their own Relativity credentials. Every action runs with that user's existing Relativity permissions.

**Why does Antigravity show no Relativity tools?**

The Relativity MCP server shows tools only to users who are in the System Administrators group. Sign in with a System Administrator account.

**Why are some Relativity tools missing or disabled?**

The plugin folder is probably not named `relativity`. See [Install the plugin](#install-the-plugin). Rename the folder, reinstall the plugin, and enter your instance details again.

**Why does sign-in end on a Relativity error page?**

Check the OAuth2 client in Relativity. Its Flow Grant Type must be **Code**, and its redirect URL must be exactly `https://antigravity.google/oauth-callback`.
