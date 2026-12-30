# Wiro MCP Server

Connect AI assistants to Wiro's models, workflows, Studio and agents through the Model Context Protocol.

## Connect with a browser sign-in

**Easiest way.** No API key to copy. Add this URL as a remote MCP server in
your app, then sign in with your Wiro account when the app asks:

```
https://mcp.wiro.ai/v1
```

Works with ChatGPT, Claude, Claude Code, Cursor, VS Code, Gemini CLI, Codex,
Devin, Kiro, goose and Grok.

1. **Add the server.** In your app, add a remote MCP server with the URL above. Leave the `Authorization` header out.
2. **Sign in to Wiro.** The app opens wiro.ai in your browser. Sign in, or create an account.
3. **Pick a project and how long.** Runs are paid from the project's workspace wallet. The app stays connected for 90 days unless you pick another length, from 7 days to unlimited.
4. **Click Allow.** Your browser goes back to the app, and the Wiro tools are ready to use.

One-click install: [Add to Cursor](https://cursor.com/install-mcp?name=wiro&config=eyJ1cmwiOiJodHRwczovL21jcC53aXJvLmFpL3YxIn0=),
[Install in VS Code](https://vscode.dev/redirect/mcp/install?name=wiro&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.wiro.ai%2Fv1%22%7D),
[Add to Kiro](https://kiro.dev/launch/mcp/add/?name=wiro&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.wiro.ai%2Fv1%22%7D),
[Add to goose](https://goose-docs.ai/extension/?url=https%3A%2F%2Fmcp.wiro.ai%2Fv1&type=streamable_http&id=wiro&name=Wiro%20AI&description=Run%20image%2C%20video%2C%20audio%20and%20LLM%20models%20on%20Wiro%20AI).

Claude, ChatGPT and Devin have no one-click link yet. Open the app's connector
settings and paste the URL above:
[Claude connectors](https://claude.ai/customize/connectors),
[ChatGPT plugins](https://chatgpt.com/plugins),
[Devin MCP settings](https://app.devin.ai/customize?tab=mcps).

## What is MCP?

[Model Context Protocol](https://modelcontextprotocol.io/) (MCP) is an open standard that lets AI assistants use external tools directly. With the Wiro MCP server, your AI assistant can find and run models, build and run workflows, create media with Studio, deploy and talk to your own agents, and check or change your spend limits and your Model Access, Data Retention, PII Protection and Data Storage rules, all without leaving your editor or chat app.

The hosted MCP server is available at `https://mcp.wiro.ai/v1`. Most apps
connect with the browser sign-in above. Clients that send custom request
headers, including Cursor, Claude Code, Windsurf, Kiro, goose, OpenClaw, and
Hermes, can use your API key instead. An API key sent in a header is never
stored on the hosted server.

You need a Wiro account. With a browser sign-in you pick a project while connecting. For the API key method, [create a project here](https://wiro.ai/panel/project/new).

### Links

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/): open standard specification
- [GitHub: wiroai/Wiro-MCP](https://github.com/wiroai/Wiro-MCP) (source code & self-hosting instructions)
- [npm: @wiro-ai/wiro-mcp](https://www.npmjs.com/package/@wiro-ai/wiro-mcp) (npm package)
- [Wiro Model Catalog](https://wiro.ai/models): browse all available models
- [Create API Key](https://wiro.ai/panel/project/new): get started in seconds

## Browser sign-in details

ChatGPT, Claude (claude.ai, Claude Desktop and Claude Code), Cursor, VS Code,
Gemini CLI, Codex, Zed, Devin, Kiro, goose, Grok, Grok Bot, Cline and MCP
Inspector connect this way, and so does any app on your computer that follows
the [MCP authorization
spec](https://modelcontextprotocol.io/specification/latest/basic/authorization).
An app that signs in through its own website needs its callback address on
Wiro's list: write to [support@wiro.ai](mailto:support@wiro.ai) to add one.

### Projects and billing

- Each connection uses one project. A personal project bills your personal wallet, a team project the team's wallet.
- In a team, members can connect the projects they created. Team admins and the organization owner can connect any project of the team.
- The connection acts as the person who created the project. Its Controls tools change spend limits and Model Access, Data Retention, PII Protection and Data Storage rules only when the project has Full Access and that person can change them: a personal account's owner, or in a team a team admin or the organization owner.
- The project's Key Access decides which tools work: pick a project with Run Access or Read Access to give an app less (see [Key Access](/docs/wiro-mcp-server#mcp-key-access)).
- A project with an IP whitelist can't be connected by signing in: the sign-in page shows it but doesn't let you pick it. ChatGPT and Claude call Wiro from their own servers, and apps on your computer from your address, which can change. An app on your computer can still use such a project with its API key in the app's settings (see [Setup](/docs/wiro-mcp-server#mcp-setup)), as long as your address is on the whitelist.

### How long it stays connected

You pick it on the sign-in page: 7 days, 30 days, 90 days (the default), 180
days, 1 year, or unlimited. When the time is up, the app asks you to sign in
again. An unlimited connection lasts until you disconnect it.

A connection also ends when its project is removed, or when you leave the team
or lose the role that allowed it. The same happens once the project's API key
stops working, for example when the person who created a team project leaves
the team; the sign-in page then no longer offers that project. Access tokens
last one hour and renew on their own, so there is nothing to copy or rotate.

### See, change and disconnect apps

Every app you connected is listed under
[Projects, Connected Apps](https://wiro.ai/panel/project?view=apps) in the
panel, with its project, when it was last used and when it ends. Pick a new
length there to extend or shorten it; it counts from that day. **Disconnect**
ends its access within a minute, and the app asks you to sign in again the next
time.

### For MCP client developers

| Item | Value |
| --- | --- |
| Protected resource metadata | `https://mcp.wiro.ai/.well-known/oauth-protected-resource/v1` |
| Authorization server metadata | `https://mcp.wiro.ai/.well-known/oauth-authorization-server` |
| Authorize, token, revoke | `https://mcp.wiro.ai/authorize`, `/token`, `/revoke` |
| Client registration | A Client ID Metadata Document, or dynamic client registration at `https://mcp.wiro.ai/register` |
| Resource and scope | `https://mcp.wiro.ai/v1`, scope `mcp` |

Use the authorization code flow with PKCE (`S256`). Authorization responses
carry `iss`. Sign-in returns only to the callbacks of known apps and to loopback
addresses on your own computer (any port). To add your app's callback, write to
[support@wiro.ai](mailto:support@wiro.ai).

## Setup

### Cursor

#### Sign in with your browser

Click
[Add to Cursor](https://cursor.com/install-mcp?name=wiro&config=eyJ1cmwiOiJodHRwczovL21jcC53aXJvLmFpL3YxIn0=),
or add the server to your `mcp.json` with only its URL:

```json
{
  "mcpServers": {
    "wiro": {
      "url": "https://mcp.wiro.ai/v1"
    }
  }
}
```

Cursor asks you to sign in to Wiro the first time it connects.

#### Or use your API key

1. **Open MCP Settings**: Use `Cmd+Shift+P` (`Ctrl+Shift+P` on Windows) and search for **"Open MCP settings"**.

2. **Add the Wiro server** to your `mcp.json` file:

**Signature Auth** (if your project uses signature-based authentication):

```json
{
  "mcpServers": {
    "wiro": {
      "url": "https://mcp.wiro.ai/v1",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY:YOUR_API_SECRET"
      }
    }
  }
}
```

**API Key Only Auth** (if your project uses API Key Only authentication):

```json
{
  "mcpServers": {
    "wiro": {
      "url": "https://mcp.wiro.ai/v1",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

3. **Restart Cursor**: Save the file and restart Cursor to activate the connection.

### Claude Code

#### Sign in with your browser

Run this command in your terminal:

```bash
claude mcp add --transport http wiro https://mcp.wiro.ai/v1
```

Then run `/mcp` inside Claude Code, pick **wiro** and sign in to Wiro in your
browser.

#### Or install as a plugin

Run these two commands inside Claude Code:

```
/plugin marketplace add wiroai/Wiro-Plugin
/plugin install wiro-ai@wiro
```

Then open `/mcp`, pick the Wiro server and choose **Authenticate** to sign in
to Wiro in your browser. The plugin comes from the
[wiroai/Wiro-Plugin](https://github.com/wiroai/Wiro-Plugin) repository.

The plugin also adds slash commands, such as `/wiro-ai:image`,
`/wiro-ai:video` and `/wiro-ai:speech`, and five agent skills. Each command
picks a model from the catalog, shows the price and waits for your yes before a paid run and can save
the results into your project.

#### Or add the server with your API key

Run this command in your terminal:

```bash
claude mcp add --transport http wiro \
  https://mcp.wiro.ai/v1 \
  --header "Authorization: Bearer YOUR_API_KEY:YOUR_API_SECRET"
```

For an API Key Only project, use `Bearer YOUR_API_KEY` without the colon or
secret. Verify the connection with `claude mcp get wiro`, or run `/mcp` inside
Claude Code.

### Claude Desktop

The quickest way is a custom connector: open
[Connectors](https://claude.ai/customize/connectors) in Claude, click **Add
custom connector**, enter the URL `https://mcp.wiro.ai/v1` and sign in with
your Wiro account when Claude asks. See
[Connect with a browser sign-in](#connect-with-a-browser-sign-in). The same
connector works on claude.ai.

You can also run the official local package. It provides the same Wiro tools
through Claude Desktop's stdio MCP support.

Install [Node.js 20 or later](https://nodejs.org/), then add the following to
your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "wiro": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@wiro-ai/wiro-mcp@latest"],
      "env": {
        "WIRO_API_KEY": "YOUR_API_KEY",
        "WIRO_API_SECRET": "YOUR_API_SECRET"
      }
    }
  }
}
```

For API Key Only authentication, keep `WIRO_API_KEY` and remove the
`WIRO_API_SECRET` entry completely. Save the file, fully quit Claude Desktop,
and reopen it.

Keep `@latest` in `args`: `npx` then looks up the newest version on npm each
time the client starts the server. Without it, `npx` can keep running an older
cached build after a package update.

This setup runs the open-source
[`@wiro-ai/wiro-mcp`](https://www.npmjs.com/package/@wiro-ai/wiro-mcp) bridge on
your machine and calls Wiro with your project credentials. See
[Self-Hosted MCP](/docs/mcp-self-hosted) for the complete local package guide.

#### Claude connection and timeout troubleshooting

- **"Not valid MCP server configurations"**: ensure the entry contains
  `"type": "stdio"`, `command`, `args`, and `env` exactly as shown above.
- **The Wiro tools do not appear**: confirm `node --version` reports 20 or
  later, then fully quit and reopen Claude Desktop.
- **Tools appear but every call fails immediately**: use
  `@wiro-ai/wiro-mcp@latest` as shown above so `npx` does not reuse an older
  cached package, then fully quit and reopen Claude Desktop.
- **A generation reaches Claude's tool timeout**: Wiro waits for at most 45
  seconds per call. If the task is still running, the response contains
  `nextAction.tool: "wait_for_task"`. Claude should execute that exact action
  until completion and must not call `run_model` again.
- Do not add a `timeout` field to `claude_desktop_config.json`; Claude Desktop
  versions with a fixed client-side tool timeout may ignore it. Wiro's bounded
  wait flow is designed to remain below that boundary.

### ChatGPT

In ChatGPT, open [Plugins](https://chatgpt.com/plugins), click **+**, choose
**Add custom MCP server**, enter `https://mcp.wiro.ai/v1` and create the
plugin. ChatGPT opens wiro.ai, where you sign in and pick a project.

### VS Code

Click
[Install in VS Code](https://vscode.dev/redirect/mcp/install?name=wiro&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.wiro.ai%2Fv1%22%7D),
or add the server to your `mcp.json`:

```json
{
  "servers": {
    "wiro": {
      "type": "http",
      "url": "https://mcp.wiro.ai/v1"
    }
  }
}
```

VS Code asks you to sign in to Wiro when it starts the server. From a terminal,
`code --add-mcp '{"name":"wiro","type":"http","url":"https://mcp.wiro.ai/v1"}'`
adds the same entry.

### Gemini CLI

#### Sign in with your browser

Run this command in your terminal:

```bash
gemini mcp add --transport http wiro https://mcp.wiro.ai/v1
```

Then run `/mcp auth wiro` inside Gemini CLI and sign in to Wiro in your browser.

#### Or install the extension

Install Wiro as a Gemini CLI extension from the
[wiroai/Wiro-Plugin](https://github.com/wiroai/Wiro-Plugin) repository. Run this
in your terminal:

```bash
gemini extensions install https://github.com/wiroai/Wiro-Plugin
```

Then run `/mcp auth wiro` inside Gemini CLI and sign in to Wiro in your
browser.

The extension also adds slash commands such as `/wiro:image` and
`/wiro:video`, and five agent skills.

### Codex

#### Sign in with your browser

Run this command in your terminal:

```bash
codex mcp add wiro --url https://mcp.wiro.ai/v1
```

Codex adds the server and opens the Wiro sign-in page in your browser. To sign
in again later, run `codex mcp login wiro`.

#### Or install as a plugin

Run these two commands in your terminal:

```bash
codex plugin marketplace add wiroai/Wiro-Plugin
codex plugin add wiro-ai@wiro
```

Then run `codex mcp login wiro` to sign in to Wiro in your browser. The plugin
comes from the [wiroai/Wiro-Plugin](https://github.com/wiroai/Wiro-Plugin)
repository.

The plugin also adds commands you call with `$`, such as `$wiro-ai:image`,
`$wiro-ai:video` and `$wiro-ai:speech`, and five agent skills. Each command
picks a model from the catalog, shows the price and waits for your yes before a
paid run and can save the results into your project.

#### Or add the server with your API key

Keep the key in an environment variable and point Codex at it:

```bash
export WIRO_API_KEY="YOUR_API_KEY:YOUR_API_SECRET"
codex mcp add wiro --url https://mcp.wiro.ai/v1 --bearer-token-env-var WIRO_API_KEY
```

Codex sends the variable as `Authorization: Bearer`, so keep it in your shell
profile. For an API Key Only project, set it to `YOUR_API_KEY` without the
colon or secret. Verify the connection with `codex mcp list`.

### Devin

Install Wiro as a Devin plugin from the
[wiroai/Wiro-Plugin](https://github.com/wiroai/Wiro-Plugin) repository. With
the Devin CLI, run:

```bash
devin plugins install wiroai/Wiro-Plugin
```

In the Devin web app, go to
**Customize > Plugins > Add plugin > From repository** and enter
`wiroai/Wiro-Plugin`. Devin opens Wiro's sign-in page in your browser the first
time it connects.

The plugin also adds commands you call by name, such as `/wiro-ai:image` and
`/wiro-ai:video`, plus five agent skills.

In the Devin web app you can also skip the plugin: open
[Customize, MCPs](https://app.devin.ai/customize?tab=mcps), add a custom MCP
server with the URL `https://mcp.wiro.ai/v1` and sign in to Wiro in your
browser.

### Kiro

#### Sign in with your browser

Click
[Add to Kiro](https://kiro.dev/launch/mcp/add/?name=wiro&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.wiro.ai%2Fv1%22%7D),
or add the server with only its URL to `~/.kiro/settings/mcp.json` (every
workspace) or `.kiro/settings/mcp.json` (this workspace):

```json
{
  "mcpServers": {
    "wiro": {
      "url": "https://mcp.wiro.ai/v1"
    }
  }
}
```

Kiro opens Wiro's sign-in page in your browser the first time it connects.

#### Or use your API key

Send the key in an `Authorization` header instead:

```json
{
  "mcpServers": {
    "wiro": {
      "url": "https://mcp.wiro.ai/v1",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

Use `YOUR_API_KEY:YOUR_API_SECRET` (both values joined with a colon) if the
project uses signature-based auth.

### goose

#### Sign in with your browser

Click
[Add to goose](https://goose-docs.ai/extension/?url=https%3A%2F%2Fmcp.wiro.ai%2Fv1&type=streamable_http&id=wiro&name=Wiro%20AI&description=Run%20image%2C%20video%2C%20audio%20and%20LLM%20models%20on%20Wiro%20AI).
To add it by hand in goose Desktop, open
**Extensions > Add custom extension**, choose the **Streamable HTTP** type and
enter `https://mcp.wiro.ai/v1`. In the goose CLI, run `goose configure`, pick
**Add Extension > Remote Extension (Streamable HTTP)** and enter the same URL.

goose opens Wiro's sign-in page in your browser the first time it connects.

#### Or use your API key

Add Wiro to `~/.config/goose/config.yaml` with an `Authorization` header:

```yaml
extensions:
  wiro:
    name: Wiro AI
    type: streamable_http
    uri: https://mcp.wiro.ai/v1
    headers:
      Authorization: Bearer YOUR_API_KEY
    enabled: true
    timeout: 300
```

Use `YOUR_API_KEY:YOUR_API_SECRET` (both values joined with a colon) if the
project uses signature-based auth.

### Grok

#### On grok.com

Open [grok.com/connectors](https://grok.com/connectors), click
**New Connector**, choose **Custom** and enter `https://mcp.wiro.ai/v1`. Grok
opens Wiro's sign-in page in your browser: sign in, pick the project whose
wallet pays for runs and click **Allow**.

#### In Grok Bot

Ask your Bot to add the MCP server `https://mcp.wiro.ai/v1`. Grok Bot opens
Wiro's sign-in page in your browser the first time it connects.

### Windsurf

Open **Settings → MCP** and add a new server:

```json
{
  "mcpServers": {
    "wiro": {
      "serverUrl": "https://mcp.wiro.ai/v1",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY:YOUR_API_SECRET"
      }
    }
  }
}
```

### OpenClaw

Store your Wiro bearer value in the environment that starts OpenClaw:

```bash
export WIRO_MCP_AUTH="YOUR_API_KEY:YOUR_API_SECRET"
```

Then add this server under `mcp.servers` in your OpenClaw config:

```json
{
  "mcp": {
    "servers": {
      "wiro": {
        "url": "https://mcp.wiro.ai/v1",
        "transport": "streamable-http",
        "connectionTimeoutMs": 10000,
        "headers": {
          "Authorization": "Bearer ${WIRO_MCP_AUTH}"
        }
      }
    }
  }
}
```

Verify the saved definition, the connection and the advertised tools:

```bash
openclaw mcp doctor wiro --probe
```

On older OpenClaw releases without the probe command, run
`openclaw mcp show wiro`, restart OpenClaw, and use `/tools verbose` to confirm
that the Wiro tools loaded.

Use only the API key as `WIRO_MCP_AUTH` for an API Key Only project. Wiro's default bounded wait is 45 seconds; if your client has a configurable tool-call timeout, keep it above that value.

### Hermes

Add the credential to `~/.hermes/.env`:

```bash
WIRO_MCP_AUTH=YOUR_API_KEY:YOUR_API_SECRET
```

Then add Wiro under `mcp_servers` in `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  wiro:
    url: "https://mcp.wiro.ai/v1"
    headers:
      Authorization: "Bearer ${WIRO_MCP_AUTH}"
    timeout: 60
    connect_timeout: 10
```

Reload and inspect the discovered tools:

```text
/reload-mcp
/tools
```

Use only the API key in `WIRO_MCP_AUTH` for an API Key Only project.

### Other MCP Clients

The Wiro MCP server uses the **Streamable HTTP** transport at:

```
https://mcp.wiro.ai/v1
```

A client that supports MCP sign-in needs only this URL: it opens a Wiro sign-in
in your browser (see [Connect with a browser sign-in](#connect-with-a-browser-sign-in)).
Any other client sends your API key in the `Authorization` header:

```
Authorization: Bearer YOUR_API_KEY:YOUR_API_SECRET
```

Or for API Key Only auth: `Bearer YOUR_API_KEY`

Credentials are sent as plain text. No base64 encoding is needed. Any MCP client that supports Streamable HTTP can connect: with a browser sign-in, or **with a custom `Authorization` header**. Refer to your client's documentation for the exact configuration format.

## Authentication

Apps that support MCP sign-in need no credentials here: see [Connect with a browser sign-in](#connect-with-a-browser-sign-in). With an API key in the header, the MCP server supports both Wiro [authentication types](/docs/authentication). Your project's auth type determines what credentials you provide.

### Signature-Based (Recommended)

More secure. Requires both API key and API secret. Pass them as `key:secret` in the Authorization header:

```
Authorization: Bearer YOUR_API_KEY:YOUR_API_SECRET
```

### API Key Only

Simpler. Only requires the API key:

```
Authorization: Bearer YOUR_API_KEY
```

No base64 encoding needed. Your credentials are sent per-request in the Authorization header and are never stored. The server is fully stateless.

### Key Access

The MCP server calls the Wiro API with the connected project's key, whether the key is in your client's settings or you picked the project on the browser sign-in page. So the project's [Key Access](/docs/projects#key-access) applies to every tool:

- **Full Access**: every tool works as this page describes.
- **Run Access**: the assistant can search models, read schemas and prices, run models and saved workflows, follow and cancel its tasks, upload files, and read the balance, the spend limits and the Model Access, Data Retention, PII Protection and Data Storage rules. The tools for projects and for your own agents are refused, even the ones that only read, such as `list_projects`, `list_my_agents` and `get_my_agent`. So are the tools that create, change, clone or delete workflows, and the Studio and Workflow Agent tools. `manage_spend_limit`, `manage_model_access`, `manage_data_retention`, `manage_pii_protection` and `manage_data_storage` change nothing.
- **Read Access**: the assistant can only search models, read schemas and prices, list and read saved workflows (`list_workflows`, `get_workflow`), and read the project's own tasks and the balance. It can't run workflows or follow their runs: `run_workflow`, `wait_for_workflow_run`, `resume_workflow_run` and `list_workflow_runs` are refused, like the tools that create, change, clone or delete workflows. The tools that work at every level, listed below, work too.

A refused tool comes back as a tool error whose text names the key's level and what it can't do, usually in the API's own words. `get_account` and `get_controls` show the key's level in a **Key Access** line; for a Run Access or Read Access key their structured output also carries `keyAccess` (`run` or `read`). With Run Access or Read Access, those five tools come back from a change without an error, headed `Not changed`: they say the project's key can't change them and that only someone signed in to wiro.ai can change its Key Access. Asked for recent transactions, `get_account` says in one line that the key can't list them. With Read Access, `get_account` also says the key can't see the spend limits, and `get_controls` that it can't read the limits or the rules. With Run Access in a team, `get_controls` names the team but can't list its members. `search_docs` and `get_playbook` don't use the key, and the agent catalog tools (`list_agent_templates`, `get_agent_template`, `list_agent_skills`, and `list_agent_connectors` without `agent_guid`) read public data, so they work at every level.

### Authentication errors

A failed tool call comes back as a normal tool result with `isError: true`. Its
text starts with `Wiro API error` and the HTTP status, then a message that says
what to fix. For example, when a project uses signature-based auth and only its
API key was sent:

```json
{
  "isError": true,
  "content": [{
    "type": "text",
    "text": "## Error\n\nWiro API error 401: This project uses signature-based auth. Enter API_KEY:API_SECRET (the key and secret joined with a colon) as the API key."
  }]
}
```

Messages you may see while connecting:

| Message | What to do |
|---------|------------|
| `This project uses signature-based auth. Enter API_KEY:API_SECRET (the key and secret joined with a colon) as the API key.` | Only the API key was sent, but the project uses signature-based auth. Enter `API_KEY:API_SECRET` in the plugin's key field, or send `Authorization: Bearer YOUR_API_KEY:YOUR_API_SECRET`. |
| `Project authorization is not founded.` | No project has this API key. Copy the key again from your project page. |
| `Project authorization is not valid.` | The API secret does not match the API key. Check that both come from the same project. |
| `Requested ip {ip} is not allowed.` | The project has an IP whitelist, and the address in the message is not on it. Check the whitelist in your project settings. |
| `The person who created this API key is no longer in its team. Ask a team admin for a new key.` | The user who created this team project has left the team, so its key no longer works. Use a key from another project, or sign in again and pick another project. |

A request without an `Authorization` header never reaches a tool. The MCP
endpoint answers HTTP `401` with `Missing or invalid Authorization header` in
the body and a `WWW-Authenticate` header that points apps to the sign-in. An
expired or disconnected sign-in gets the same answer with
`error="invalid_token"`, and the app asks you to sign in again. See
[Error Reference](/docs/error-reference) for every Wiro API error.

## Available Tools

The MCP server has 64 tools. Most of them belong to one of four groups, Models, Workflows, Agents and Controls, and three tools for your account, the playbooks and the docs are always available. Your AI assistant picks the right tool for each request, and for longer jobs it reads a playbook first.

**Model slugs:** When a tool requires a model identifier, use the clean/lowercase format `owner/model` (e.g. `klingai/kling-v3`, `wiro/virtual-try-on`). These correspond to the `cleanslugowner/cleanslugproject` values returned by `search_models`.

### Models

| Tool | What it does |
|------|-------------|
| `search_models` | Search and browse AI models by keyword, category, or owner |
| `get_model_schema` | Get the full parameter schema and pricing for any model, or the parameters and output ports of a workflow utility |
| `recommend_model` | Find models for a goal from two or three key words, best matches first |
| `explore` | Browse curated models grouped by category, no parameters needed |
| `list_model_changes` | Scheduled and recent model price changes (each price before and after, and when), and the models being retired, with the model to use instead |
| `list_model_regions` | Where models run: the regions, and the models in one by region, category or search |
| `run_model` | Run any model, waiting up to 45 seconds by default before it returns a recoverable task token |
| `wait_for_task` | Continue waiting for an existing task without submitting or billing a duplicate run |
| `get_task` | Check task status immediately or wait up to 45 seconds with `wait_seconds` |
| `list_tasks` | Browse authenticated task history across conversations, then continue with `get_task` |
| `get_task_price` | Get the cost of a completed task |
| `cancel_task` | Cancel a queued task |
| `kill_task` | Stop a queued or running task |
| `upload_file` | Upload a file from a public http(s) URL (up to about 100 MB) for use as model input |

For long generations, `run_model` returns the existing task ID and token when
its wait ends. The assistant continues with `wait_for_task`; calling
`run_model` again would start a separate billable task.

With `pii_protection` set to `"off"`, `"ai"`, `"client"` or `"live"`, `run_model` and `send_agent_message` keep the personal data in the text away from the model, as [Run](/docs/run-a-model#run-pii-protection) and [agent messages](/docs/agent-chat-integration#pii-protection) do. At `"ai"` the model gets placeholders and the answer you read carries the values. At `"client"` and `"live"` Wiro keeps no value: the answer holds the placeholders, and the result lists the values Wiro found, once. `run_model` takes it for text models and for models whose form has a textarea, and a protected turn that ended with tool calls is continued with the same `pii_protection` again, as its `nextAction` shows. Left out, a model run goes at `"off"` and an agent message at the agent's own default level. When a [PII Protection rule](/docs/pii-protection#pii-protection-rules) covers a run of a text model, the run goes at `"ai"` also when `pii_protection` is left out or `"off"`.

### Workflows

A workflow chains models and built-in utility steps into one graph with its own
inputs and outputs. Every model step is charged like a normal model run when it
finishes. Wiro fills a model input you leave out with the model's default, so
the save result lists what it filled, and a graph can be at most 40 KB of JSON.
The API behind these tools is described on the [Workflows](/docs/workflows) page.

| Tool | What it does |
|------|-------------|
| `list_workflows` | List the workflows in your workspace, or search the public gallery by text, tag or model |
| `get_workflow` | Read a workflow's inputs, outputs and step graph |
| `create_workflow` | Save a new workflow from a step graph. Wiro checks it against the live model catalog and returns every problem it finds at once |
| `update_workflow` | Edit a workflow's title, description, tags or graph without overwriting newer changes; a new graph is saved only after you confirm a summary of the change |
| `clone_workflow` | Copy a public workflow into your workspace |
| `delete_workflow` | Delete a workflow, after your confirmation |
| `run_workflow` | Run a workflow and wait for its outputs; can stop after a chosen step to test the first steps |
| `wait_for_workflow_run` | Keep waiting on a run, read its outputs, or see why a step failed |
| `resume_workflow_run` | Continue a failed or stopped run without paying again for finished steps |
| `list_workflow_runs` | Browse past and current runs, including runs started on wiro.ai |
| `save_workflow_from_agent` | Save a workflow the Workflow Agent proposed, as a new workflow, or onto an existing one after you confirm a summary of the change |

The **Workflow Agent** designs workflows with you in plain language: talk to it
with `send_agent_message` and `agent: "workflow-agent"`, attach an existing
workflow to edit, then save its proposal with `save_workflow_from_agent`.
Conversations started through the MCP server belong to the connected project
and are separate from your Workflow Agent chats on wiro.ai. See
[Workflow Agent](/docs/workflow-agent).

### Agents

One set of tools talks to every Wiro agent. `agent` is `"studio"`,
`"workflow-agent"` or the guid of one of your own agents. Session names use
letters, digits, dots, dashes, underscores and colons, up to 128 characters
(100 for the Workflow Agent), and can't end in `-r` followed by a number, such
as `-r2`. Studio refuses a message under any other name, and nothing is sent. A
Studio session that already has another name can still be read and deleted; to
go on with it, start a new session.

| Tool | What it does |
|------|-------------|
| `send_agent_message` | Send a message and wait for the reply, with any media, workflows or model runs it produced |
| `get_agent_message` | Keep waiting on a reply, or read one again |
| `get_agent_conversation` | List conversations, or read one conversation's history |
| `cancel_agent_message` | Stop a reply that is still being written |
| `delete_agent_session` | Delete a conversation and the agent's memory of it, after your confirmation |
| `list_studio_results` | List the images, videos and other results Studio generated for you |
| `answer_agent_approval` | Answer an action one of your agents asked to run, such as publishing a post: allow it once, always allow it (agent admins), or decline it. Shows the exact request first, then asks for your confirmation |

**Studio** is Wiro's creative agent: it picks and runs models for you and
charges your wallet after each reply (see [Studio](/docs/studio)). Your own
agents run while their monthly plan is active. The plan includes AI usage, and
past it the agent's usage is paid from your Wiro balance; an agent without an
active plan does not run, whatever the balance holds (see
[Agent Overview](/docs/agent-overview)).

| Tool | What it does |
|------|-------------|
| `list_agent_templates` | Browse ready-made agent templates and the three monthly plans |
| `get_agent_template` | Read a template's skills, plans, the connectors it suggests and the keys it needs |
| `list_agent_connectors` | Browse the connectors an agent can connect (ad accounts, stores, social accounts, mailboxes, data sources), what each one needs and the tools it gives the agent; with an agent, its connections |
| `list_agent_skills` | Browse the skills an agent can have, and what each one needs to work |
| `deploy_agent` | Deploy an agent from a template or build one from skills, on the Starter, Pro or Max plan; shows the plan's price and the AI usage it includes, the Wiro balance that pays it and the other plans' prices, and asks before charging; can also choose connectors for the agent, to connect after the deploy, and set its time zone |
| `list_my_agents` | List your agents with their status, plan, AI usage, this month's spending and the connectors chosen when they were built |
| `get_my_agent` | Read one agent's setup, plan, AI usage and the balance it runs on, and the connectors chosen when it was built; can wait until it is running |
| `control_agent` | Start, stop or restart an agent |
| `update_agent` | Change an agent's name, description, time zone, models, chat commands and setup from chat |
| `apply_agent_skills` | Turn skills on or off; every plan includes every skill, so a change costs nothing |
| `set_agent_credentials` | Save an agent's chat channel keys (such as a Telegram bot token), Twilio Voice and settings |
| `connect_agent_connector` | Connect a connector to an agent: save its keys, or start its sign-in, which you approve in your browser. The Wiro AI Models connector (`wiro`) gives the agent Wiro's model, task and file upload tools, plus read-only docs search and playbooks; it shows the project it runs with and its wallet first, and connecting it also sets that project, as `bind_agent_project` does |
| `set_agent_connector_accounts` | Choose the accounts a connected connector may act on, such as its ad accounts, pages or channels |
| `disconnect_agent_connector` | Disconnect a connector from an agent, after your confirmation |
| `get_agent_connector_permissions` | Read what an agent may do with a connector without asking: each group of actions (Read-only, Create and send, Change and delete) and each action in Chat and Autopilot, and the approvals still waiting |
| `set_agent_connector_permissions` | Change a connector's permissions for a group or one action; shows what changes for the agent, then asks for your confirmation |
| `list_projects` | List the projects of the connected project's workspace, to pick one for an agent; no keys are shown |
| `bind_agent_project` | Set the Wiro project an agent's video and voice skills run models with, with no key in the chat; shows the project first, then asks for your confirmation. It gives the agent no model tools: connect the Wiro AI Models connector (`wiro`) for those |
| `manage_agent_custom_skill` | Add, edit, schedule, restore or remove an agent's own instructions and scheduled tasks; turning off its approval policy or changing its rules needs your confirmation |
| `manage_agent_billing` | Subscribe, move to another plan, cancel or renew, paid from your Wiro balance, after your confirmation; `buy_credits` is retired and charges nothing |
| `get_agent_activity` | Read an agent's AI usage, its transactions in dollars and its activity logs, including who changed what on it |
| `delete_agent` | Delete an agent, after your confirmation |

**Setup changes from chat.** A reply from one of your agents can propose a
change to its own setup, such as connecting a connector, adding a skill, or
creating a scheduled task (see
[Setup From Chat](/docs/agent-messaging#setup-from-chat)). The assistant shows
you the proposal and never approves it on its own. When you agree, it sends
your yes as the next message: Wiro answers the first yes with the exact
change, and your next yes (or `yes 2` for the second of several changes)
applies it. Keys never go in a chat message: the assistant connects a
connector with `connect_agent_connector`, and saves a channel's key with
`set_agent_credentials`. This works while the
agent's setup from chat is `all`, the default, which `deploy_agent` and
`update_agent` set with `chat_setup`. With `webchat`, apply the change in the
agent's chat on wiro.ai; with `off`, the agent asks for it on the agent page.

**Connector permissions and approvals.** Each connected connector's actions fall into three groups,
Read-only, Create and send, and Change and delete, and each group or action is Allow, Ask or
Block in Chat and in Autopilot (scheduled tasks and the work before and after a voice call). By
default Create and send and Change and delete ask in chat and run in scheduled tasks. An action
that asks does not run: the reply lists it under `approvals` with its exact request, and
`answer_agent_approval` answers it once you have decided. A card asked in a Telegram, Slack or
Discord chat is answered in that chat. `get_agent_connector_permissions` and
`set_agent_connector_permissions` read and change the values; only the agent's owner or a team
admin can. See [Permissions and Approvals](/docs/agent-connectors#permissions-and-approvals).

### Controls

These tools read and change the workspace's [spend limits](/docs/spend-limits) and its [Model Access](/docs/model-access), [Data Retention](/docs/data-retention), [PII Protection](/docs/pii-protection#pii-protection-rules) and [Data Storage](/docs/data-storage) rules. Reading them is free. They change limits and rules only when the connected project has Full Access and the person who created it can change them: a personal account's owner, or in a team a team admin or the organization owner. Other members' connections and connections to a Run Access project can read them, and a Read Access project can't use these tools (see [Key Access](/docs/wiro-mcp-server#mcp-key-access)).

| Tool | What it does |
|------|-------------|
| `get_controls` | Read the workspace's spend limits, with what each has used and when it resets, a team's departments with who is in them and what each person spent, its Model Access, Data Retention, PII Protection and Data Storage rules, its connected storages and whether they take files, and whether this connection can change them; on request, also this month's or today's spending by surface, member, API key and agent |
| `check_model_access` | Explain whether a model may run here and why, rule by rule. Nothing runs and nothing is charged |
| `manage_spend_limit` | Set or remove a spend limit, or make, change or delete a department, after your confirmation |
| `manage_model_access` | Update, replace or remove a Model Access rule, after your confirmation |
| `manage_data_retention` | Set or remove a Data Retention rule, which says how long the content of runs and chats with agents is kept, after your confirmation |
| `manage_pii_protection` | Set or remove a PII Protection rule, which sets the lowest level for every text model run it covers and hides the personal data in it from the model, after your confirmation |
| `manage_data_storage` | List your Data Storage rules and connected storages, and set or remove a rule, which says where files are stored and which storage of your own gets a copy of them, after your confirmation |

The five manage tools always show a change summary first: what the change covers and the old and new values, for a limit what was spent this period, for a Data Retention rule how many of your earlier runs it could cover too, and for a Data Storage rule for Istanbul how the links to the files begin. For a department it also says who joins and who leaves. Nothing changes until you confirm. If the limit or rule changed in the meantime, nothing is saved and you get a new summary.

### Account and guides

These three tools are always available, whichever groups are loaded.

| Tool | What it does |
|------|-------------|
| `get_account` | Show which workspace the connected project belongs to, its wallet balance, its spend limits and, when you ask, the wallet's recent transactions |
| `get_playbook` | Step-by-step guides: getting started, models, workflows, workflow graphs, the Workflow Agent, Studio, agents, billing and Controls |
| `search_docs` | Search the Wiro documentation for guides and API references |

### Playbooks

A tool description is too short to carry the order of calls, the money rules
and the formats of a multi-step job, so the server keeps them in playbooks. The
server tells the assistant to read the matching playbook with `get_playbook`
before a multi-step job.

| Topic | What it covers |
|------|-------------|
| `getting-started` | Which route fits a request, what costs money, keys and workspaces, errors, long waits and the money rules |
| `models` | Finding and comparing models, schemas and file fields, running, batches, waiting and stopping, prices and limits, earlier tasks and LLM chats |
| `workflows` | Finding and running workflows, costs, breakpoints, failed runs, editing, cloning and deleting |
| `workflow-graph` | The graph `create_workflow` and `update_workflow` take: steps, Start fields, references, utilities and examples |
| `workflow-agent` | Briefing the Workflow Agent, editing a workflow by chat, pricing and saving its proposals, sessions |
| `studio` | When to use Studio, what a turn costs, the brief, collecting the results and slow turns |
| `agents` | Templates and plans, deploying, statuses, setup and sign-ins, an agent that does not answer, messages, plan changes, AI usage and the balance, skills and schedules, removal |
| `billing` | Which wallet pays, what is charged and when, minimums and limits, teams, estimates and where to see past spending |
| `controls` | Spend limits and Model Access, Data Retention, PII Protection and Data Storage rules: who can change them, scopes and surfaces, periods, how rules combine, recipes, and the refusals with codes `92` and `93` |

### Prompts

The server also offers prompts for common jobs. Clients that support MCP
prompts show them as ready-made commands. Each prompt sends the assistant to
the matching playbook first.

| Prompt | What it does |
|------|-------------|
| `build_workflow` | Plan, save and test a multi-step workflow for a goal, confirming costs before any run |
| `deploy_agent` | Choose a template or skills, quote and deploy an agent, then set it up and test it |
| `create_with_studio` | Ask Studio to create images, video or audio, after showing what a turn can cost and getting your yes |
| `talk_to_my_agent` | Find one of your agents, make sure it is running, send it a message and show the reply |

### Paid and irreversible actions

Running a model or a workflow, sending a message to Studio or the Workflow
Agent, and messages to your own agents (which use the AI usage the agent's plan
includes, then your Wiro balance) cost money. Before a run or a Studio or Workflow Agent turn, the assistant tells you the expected cost in one line and waits for your yes. A message to your own agent goes out once the assistant has said that it uses the agent's AI usage.

Agent plans and moves to a larger plan are paid from your Wiro balance, so
`deploy_agent` and `manage_agent_billing` first return the price
(for a move inside a billing period, the amount Wiro works out for the time
left). They act only when they are called again with `confirm: true` and
`confirm_charge_usd`, the approved amount, after you agree. If the price
changed in between, nothing is charged and you get a new quote. Turning an
agent's skills on or off with `apply_agent_skills` costs nothing, and so does
connecting its connectors, since every plan includes every skill and
connector, and a move to a smaller plan starts with the next renewal, with
nothing charged or refunded. When the balance can't pay a plan, the quote says
how much to add on wiro.ai and nothing is charged. `buy_credits` is retired and
charges nothing: past its plan's included usage, an agent uses the Wiro balance.

Deleting a workflow, an agent, a conversation or a connector connection also
waits for `confirm: true`, and so do replacing a working connector connection,
connecting an agent or a connector to a Wiro project with `bind_agent_project`
or `connect_agent_connector`, and replacing a workflow's steps with `update_workflow` or
`save_workflow_from_agent`: you see a summary of the change first, with the old
and new value of each step input that changes. Changing a spend limit or a
rule with `manage_spend_limit`, `manage_model_access`, `manage_data_retention`,
`manage_pii_protection` or `manage_data_storage` also waits for `confirm: true`:
you see the old and new values first and, for a limit, what was spent this period. Answering an
agent's approval card with `answer_agent_approval` and changing a connector's permissions with
`set_agent_connector_permissions` wait for `confirm: true` too: you see the
exact request, or what changes for the agent, first. No tool adds funds or
takes a card payment: funds are added in the Wiro dashboard.

The connected project decides the workspace: a personal project uses your
personal wallet, a team project uses the team wallet. `get_account` shows which
one, its balance and its spend limits, and `get_controls` its spend limits and
its Model Access, Data Retention, PII Protection and Data Storage rules in full.

Calls through the hosted MCP server count toward the workspace's
[spend limits](/docs/spend-limits) on the `mcp` surface, and calls from the Wiro
browser extensions on the `extension` surface. The
[self-hosted](/docs/mcp-self-hosted) package's calls count on the `mcp` surface
too (before 2.0.0: `api`, as calls with its API key). Messages to Studio and the
Workflow Agent count on the `studio` and `workflow-agent` surfaces, and workflow
runs on `workflow`, whichever way they are sent (see
[Surfaces](/docs/tasks#task-surfaces)). The tools of an agent's Wiro AI Models
connector also reach Wiro through this server, but their calls are the agent's
own and count on the `agent` surface, under that agent's spend limits and Model
Access rule (see [Wiro AI Models](/docs/agent-connectors#the-wiro-connector)).
When a limit refuses work (error code `93`), the
tool returns an error with Wiro's message and a note: nothing ran and nothing
was charged, and the work should not be tried again until the limit resets or
someone who manages it raises it. `get_controls` shows the limit and when it
resets, and `manage_spend_limit` changes it after a change summary. Limits are
also managed under
[Controls > Spend Limits](https://wiro.ai/panel/controls/spend-limits).

The workspace's [Model Access](/docs/model-access) rules apply to these calls
too, on the same surfaces. A model a rule blocks is refused before anything runs
(error code `92`), and the tool returns an error with Wiro's message, which names
the rule. A message to Studio or the Workflow Agent is refused the same way when
a rule blocks its chat model, the one it names or the default. Nothing ran and
nothing was charged. `check_model_access` shows why
the model is blocked, and `manage_model_access` changes the rule after a change
summary. Rules are also managed under
[Controls > Model Access](https://wiro.ai/panel/controls/model-access).

The workspace's [Data Retention](/docs/data-retention) rules cover the runs these
tools start too. A result says how long its content stays. When the time is
up, the prompt, the answer and the files are deleted, and `get_task` then says so:
the run did its work, so it doesn't have to run again. In the structured output
of `run_model`, `get_task` and `wait_for_task`, `dataRetention` has `keepSeconds`
and, once the content is deleted, `contentDeletedAt`. With a short rule, download
the files you want to keep as soon as the assistant shows them.
`manage_data_retention` changes a rule after a change summary. Rules are also
managed under
[Controls > Data Retention](https://wiro.ai/panel/controls/data-retention).

A [PII Protection rule](/docs/pii-protection#pii-protection-rules) hides personal
data from the model in the text model runs these tools start too, also when the
assistant sends no `pii_protection`. `manage_pii_protection` changes a rule after
a change summary. Rules are also
managed under
[Controls > PII Protection](https://wiro.ai/panel/controls/pii-protection).

A [Data Storage](/docs/data-storage) rule says where the files of these runs are
stored, and which storage of your own gets a copy of them. The tools show each
file's link as it is: it begins with `https://cdn1.wiro.ai/`, or with
`https://api.wiro.ai/v1/File/` for a file stored in Istanbul.
`manage_data_storage` lists the rules and your connected storages, and changes a
rule after a change summary. You connect, change and disconnect a storage
yourself, under
[Controls > Data Storage](https://wiro.ai/panel/controls/data-storage). No tool
does that, and none asks for an access key, a password or a private key, so
don't paste one into a chat. A copy in a storage of your own stays there until
you delete it, also when a Data Retention rule deletes the file at Wiro.

## MCP Request and Response Contract

Every tool advertises typed MCP `inputSchema` and `outputSchema` values. Successful calls return both:

- `structuredContent` for reliable LLM tool chaining,
- concise text `content` for clients that only render text,
- MCP resource links when a result contains generated media.

Every tool that takes arguments refuses an argument it does not know, and
nothing is run. The answer lists the arguments the tool takes and names the
right one where it can, such as `taskid` for `task_id`; `run_model` adds that
model parameters go inside `params`, and `run_workflow` that input values go
inside `input`. The one exception is a call that carries `toolCallId`, a key
some clients add on their own: the tool then reads only the arguments it takes.

When a task completes with media, Wiro also returns an assistant-audience
delivery instruction. MCP clients do not all preview `resource_link` blocks
inside tool cards, so the assistant is explicitly told to render image URLs and
preserve clickable video, audio, and file links in its user-facing response.
The standard resource link and full-resolution URL remain available without
embedding a large base64 payload.

In the text of a result, an agent's reply, the file and link addresses taken
from it and a model's answer sit in fenced blocks under fixed labels. The
server's own guidance, its **Next:** lines and notes, stays outside them, so the
assistant can treat that text as content and act only on the guidance and
`nextAction`. A workflow run's text outputs and step errors show the same way.
A saved workflow's title, description and input list are shown as data too, in
every result, since an agent or another person can have written them.
`structuredContent` keeps each text unchanged in its own field.

For example, an LLM submits one generation:

```json
{
  "name": "run_model",
  "arguments": {
    "model": "owner/model",
    "params": { "prompt": "A mountain lake at sunset" },
    "wait": true,
    "timeout_seconds": 45
  }
}
```

If the generation outlives that bounded wait, `run_model` returns the existing task instead of failing or submitting it again:

```json
{
  "state": "running",
  "task": {
    "id": "123",
    "token": "task-token",
    "status": "task_start"
  },
  "outputs": [],
  "nextAction": {
    "tool": "wait_for_task",
    "arguments": { "tasktoken": "task-token" },
    "reason": "Continue this exact task. Do not call run_model again."
  }
}
```

Task states are `submitted`, `running`, `completed`, `failed`, or `cancelled`. A task's `status` is Wiro's status code, such as `task_postprocess_end`, for programs, and `statusText` is the same status in words, such as `Completed`, `Failed` or `Running: producing output`, as the result's Status line says it: the assistant tells a person the words. The LLM should execute `nextAction` when present. A two- or three-minute video can therefore use several bounded `wait_for_task` calls without creating another billable generation.

Workflow runs, agent replies and agent start-up follow the same pattern: when a
wait ends before the job does, the result names the tool and arguments that
keep waiting on that same job, such as `wait_for_workflow_run` or
`get_agent_message`.

An LLM model can continue a chat only when its schema lists `session_id`. Send
the same `session_id` on every turn, the first one included, with the next
`prompt`. A turn that ended with tool calls is continued with
`previousTaskToken`, that turn's task token, and `toolOutputs`, as the turn's
`nextAction` template shows.

## Examples

### Generate an image

> "Generate a photorealistic image of a mountain lake at golden hour"

The assistant will:
1. Use `search_models` to find image generation models
2. Use `get_model_schema` to check the parameters
3. Use `run_model` to generate the image
4. Return the image URL

### Generate a video

> "Create a 5-second cinematic video of a drone shot over mountains using Kling V3"

The assistant will:
1. Use `get_model_schema` to check parameters for `klingai/kling-v3`
2. Use `run_model` to submit the generation and wait for the first result window
3. If it is still running, continue with `wait_for_task` using the returned token

### Find the right model

> "What models are available for text-to-video?"

The assistant will call `search_models` with `categories: ["text-to-video"]` and return a list of available models.

### Check task status

> "Check the status of my last task"

The assistant will call `get_task` with the task token from the previous run.

### Resume a production from another conversation

> "Show my latest productions and open the newest result"

The assistant will call `list_tasks`, select the matching task, and call `get_task` with its task ID. Task history covers the authenticated project's workspace, personal or team: model tasks from every project in it and from wiro.ai. Steps of workflow runs are not listed: `list_workflow_runs` has those. The model runs Studio starts for you are your own tasks and are listed with the rest; `list_studio_results` lists only Studio's. The LLM never sends a user UUID.

### Build and run a workflow

> "Build a workflow that turns a product photo into a short ad video, then run it on this photo"

The assistant reads the `workflows` and `workflow-graph` playbooks, picks a
model for each step with `search_models` and `get_model_schema`, and saves the
graph with `create_workflow`. It tells you the expected cost and waits for your yes, then calls
`run_workflow` and follows `wait_for_workflow_run` until the video is ready.

### Edit a workflow with the Workflow Agent

> "Ask the Workflow Agent to add an upscale step to my product ad workflow and save it"

The assistant finds the workflow with `list_workflows` and sends your request
with `send_agent_message` (`agent: "workflow-agent"`) with the workflow
attached. It shows you the proposal and the models it uses, and saves it with
`save_workflow_from_agent` once you agree to the change.

### Fix a failed run

> "Why did my last workflow run fail? Resume it if it can be resumed"

The assistant calls `list_workflow_runs` with status `failed`, reads the failed
step with `wait_for_workflow_run`, and continues the run with
`resume_workflow_run`. Steps that already finished are not charged again.

### Create with Studio

> "Ask Studio for three logo ideas for a coffee shop"

The assistant checks the balance with `get_account`, tells you what a Studio
turn costs, sends the brief with `send_agent_message` (`agent: "studio"`) and
shows the images from the reply.

### Deploy an agent

> "Deploy an agent that posts to our Instagram account and tell me what it still needs"

The assistant compares templates with `list_agent_templates` and
`get_agent_template`, gets the price from `deploy_agent` with Instagram among
the chosen `connectors`, and deploys only after you confirm the amount. Then
it lists the missing setup with
`get_my_agent` and connects the Instagram connector with
`connect_agent_connector`. If the agent should run Wiro models itself, it
connects the Wiro AI Models connector (`wiro`) with `connect_agent_connector`
once you agree to the project it shows; that also sets the project the agent's
video and voice skills use.

### Talk to your agent

> "Tell my support agent to summarise today's tickets"

The assistant finds the agent with `list_my_agents`, checks that it is running
with `get_my_agent`, and sends the message with `send_agent_message`. The
message uses the agent's AI usage. If the reply proposes a setup change, the
assistant shows it and sends your yes only after you agree.

### Cap your spending

> "Cap this team's spending at $200 a month"

The assistant calls `manage_spend_limit` to set a $200 monthly limit on the
whole team (`scope: "account"`). Nothing changes yet: it shows you the change
summary, with what was already spent this month, and saves the limit with
`confirm: true` once you agree.

### Give a department a shared budget

> "Give Jane and John $300 a month to share, as the department Design"

The assistant finds the two in the team with `get_controls`, then calls
`manage_spend_limit` to make the [department](/docs/spend-limits#departments)
(`scope: "group"`, `group: "Design"`, with both in `add_members`). It shows you
the change summary and makes the department with `confirm: true` once you agree.
Later you can ask it to put someone in, take someone out, or change the name or
the amount.

### Find out why a model is blocked

> "Why can't I run this video model here?"

The assistant calls `check_model_access` with the model and shows each rule
that applies and the one that blocks it. It changes a rule with
`manage_model_access` only when you ask, after you agree to the change
summary.

### Delete the content of runs sooner

> "Delete everything from this API key's runs one hour after they end"

The assistant calls `manage_data_retention` for this connection's API key
(`scope: "project"`). Nothing changes yet: it shows you the change summary, with
how many of the key's earlier runs the rule could cover too, and saves the rule
with `confirm: true` once you agree.

### Choose where files are stored

> "Keep this API key's files in Istanbul and send a copy to Studio archive"

The assistant calls `manage_data_storage` for this connection's API key
(`scope: "project"`, `location: "istanbul"`, `storage: "Studio archive"`).
Nothing changes yet: it shows you the change summary, which also says how the
links to the files will begin, and saves the rule with `confirm: true` once you
agree. Studio archive is a storage you have
[connected on wiro.ai](/docs/data-storage#data-storage-connect) before.

## How It Works

The MCP server is stateless and hosted on Wiro infrastructure. Each request is fully isolated:

1. Your AI assistant sends a request to `mcp.wiro.ai/v1` with your credentials
2. The server calls the [Wiro API](https://wiro.ai/docs) on your behalf
3. Results are returned to your assistant

Your credentials are sent per-request in the `Authorization` header and are never stored. The server has no sessions and no state.

All tools are dynamic: they fetch model data from the Wiro API at runtime. When a new model is added to Wiro, it's instantly available through MCP.

## Tool Reference

The model tools are described one by one below. The workflow, conversation,
agent and Controls tools follow in tables of their main arguments.

### search_models

Search Wiro's model catalog by keyword, category, owner, or any combination. Calls `POST /Tool/List` on the Wiro API.

| Parameter | Type | Description |
|-----------|------|-------------|
| `search` | string (optional) | Free-text search, e.g. `"flux"`, `"video generation"` |
| `categories` | string[] (optional) | Filter by category: `text-to-image`, `text-to-video`, `image-to-video`, `llm`, `text-to-speech`, `image-editing`, etc. |
| `slugowner` | string (optional) | Filter by model owner slug, e.g. `"openai"`, `"google"`, `"klingai"` |
| `sort` | string (optional) | Sort by: `relevance`, `time`, `ratedusercount`, `commentcount`, `averagepoint` |
| `start` | number (optional) | Pagination offset (default 0) |
| `limit` | number (optional) | Max results (default 20, max 100) |

Returns a list of models with their `cleanslugowner/cleanslugproject` (the slug you pass to other tools), title, description, categories, and pricing.

### get_model_schema

Get the full parameter schema for a specific model. Calls `POST /Tool/Detail` on the Wiro API.

| Parameter | Type | Description |
|-----------|------|-------------|
| `model` | string | Model slug using clean/lowercase format: `"owner/model"`. Use `cleanslugowner/cleanslugproject` from `search_models`. Examples: `"klingai/kling-v3"`, `"black-forest-labs/flux-2-pro"`, `"wiro/virtual-try-on"` |

Returns the model's parameter groups, each containing items with `id`, `type` (text, textarea, select, range, fileinput, etc.), `label`, `required`, `options`, `default`, and `note`. Also includes pricing information. Use these to construct the `params` object for `run_model`.

A file field (`fileinput`, `multifileinput`, `multifileinputdrop` or `combinefileinput`) that has a limit carries `maxFiles`: the most files a run or a workflow step takes in it, which is the field's `maxinputlength` in `Tool/Detail`. The text says it under the field: "At most 3 files. More is refused." When a choice in another field lets a run take more, such as an effect that takes a second image, `maxFilesByOption` lists that choice as `{ parameter, value, maxFiles }`, and the text says "a run takes 2 files when `effectType` is `product-360`". The raise is for a run only: a workflow step takes `maxFiles` whatever the choice. A field with no limit gets neither.

A program that prices each setting itself, such as the Wiro browser extension, can also get the model's price rows as Wiro bills them. It asks for them with `_meta: { "ai.wiro/priceList": true }` in the `tools/call` params:

```json
{
  "name": "get_model_schema",
  "arguments": { "model": "google/veo3-1" },
  "_meta": { "ai.wiro/priceList": true }
}
```

The result's `_meta` then holds the rows under the same key. Two of Veo 3.1's nine rows:

```json
{
  "_meta": {
    "ai.wiro/priceList": [
      {
        "inputs": { "durationSeconds": "4", "resolution": "720p" },
        "price": 1.6,
        "priceMethod": "per-run"
      },
      {
        "inputs": { "durationSeconds": "8", "resolution": "4k" },
        "price": 4.8,
        "priceMethod": "per-run"
      }
    ]
  }
}
```

Each row has `inputs`, `price` and `priceMethod`, plus `note`, `priceExtra`, `priceInput` and `maxSeconds` where the row has them; [Pricing](/docs/pricing) explains each method. A run is billed by the first row whose `inputs` match its settings, and the rows come in that order, at list price: your discount on the model stays in `discountPercent`. Veo 3.1 at 4K and 8 seconds is $4.80, for example, where the `pricing` text says "$1.6 to $4.8 / per run". The rows come only on that ask, since some clients show a result's `_meta` to the model and a price list can run to 300 rows. With the ask or without it, the text and the structured output are the same, and a model without a price list gets no `_meta`. A program that embeds the server imports the key as `PRICE_LIST_META_KEY` and the row type as `PriceListRow` from `@wiro-ai/wiro-mcp`.

### recommend_model

Describe what you want to create and get model recommendations ranked by relevance. Calls `POST /Tool/List` on the Wiro API with relevance sorting.

| Parameter | Type | Description |
|-----------|------|-------------|
| `task` | string | What you want to do, e.g. `"generate a photorealistic portrait"`, `"upscale an image to 4K"`, `"transcribe audio to text"` |

Returns a list of recommended models with slugs, descriptions, categories, and pricing, sorted by relevance to your task.

### explore

Browse curated AI models on Wiro, organized by category. Calls `POST /Tool/Explore` on the Wiro API. No parameters required.

Returns models grouped into curated sections like "Recently Added", "Image Generation", "Video", etc. Each model includes its slug, description, categories, and rating. Use this to discover what's available without searching.

### list_model_changes

List the price changes scheduled on Wiro models and those of the last 90 days, with each price before and after and the time it takes effect, and the models being retired, with the time new runs stop and the model to use instead. Calls `POST /Tool/Changes` on the Wiro API. Times are UTC, and a run that starts before a change's time pays the old price.

| Parameter | Type | Description |
|-----------|------|-------------|
| `model` | string | Optional. Only this model's changes, as owner/model, such as `"google/veo3-1"`. Leave it out for every model. |

Returns the upcoming price changes, the models being retired and the price changes of the last 90 days. Free: it runs nothing.

### list_model_regions

List where Wiro's models run. Without a parameter it lists the regions, with how many models each has. With `region`, `category` or `search` it lists the models that match, each with its regions. Calls `POST /Tool/Regions` on the Wiro API. For a model provider's model, the region is the one of the provider's API that Wiro calls, and the provider may run a request elsewhere. The same list is on [wiro.ai/product/model-regions](https://wiro.ai/product/model-regions). [Model Region](/docs/model-region) says what each region means.

| Parameter | Type | Description |
|-----------|------|-------------|
| `region` | string | Optional. A region's id as the tool lists it, such as `"eu-south1"`, or a word of its name or place, such as `"Istanbul"` or `"US"`. |
| `category` | string | Optional. Only models with this category, such as `"text-to-video"`. |
| `search` | string | Optional. Only models with these words in their name, title or categories, such as `"flux"` or `"google/veo3-1"`. |
| `start` | number | Optional. Pagination offset (default 0). |
| `limit` | number | Optional. Maximum models to return (default 50, max 200). |

Returns the regions with their counts, and the models that match. Free: it runs nothing.

### run_model

Run any AI model on Wiro. Calls `POST /Run/{owner}/{model}` on the Wiro API.

| Parameter | Type | Description |
|-----------|------|-------------|
| `model` | string | Model slug in clean/lowercase format. Same as `get_model_schema`. Examples: `"klingai/kling-v3"`, `"bytedance/seedance-2-0"` |
| `params` | object | Model-specific parameters as key-value pairs. Use `get_model_schema` to discover accepted fields. Common: `prompt`, `negativePrompt`, `width`, `height`, `aspectRatio` |
| `wait` | boolean (optional) | If `true` (default), polls `POST /Task/Detail` until the task completes or the wait budget expires. If `false`, returns the task token immediately for `wait_for_task` or one-time `get_task` checks. |
| `timeout_seconds` | number (optional) | Max seconds to wait, counted from the start of the call (default 45, max 3600). Only applies when `wait=true`. The default suits clients with a 60-second tool timeout; wait longer, such as 300 seconds for a video, when the client allows longer tool calls. |

When `wait=true`, the tool returns the final task result including `pexit` (exit code, `"0"` = success), `outputs` (clickable links to the generated files), and `debugoutput` (LLM text responses).

If the wait budget expires, the tool returns a normal **Task Still Running**
result containing `taskid`, `tasktoken`, and the last observed status. The
generation continues. Call `wait_for_task` with that identifier; do not call
`run_model` again, because that would create a second billable task.

When `wait=false`, returns `taskid` and `tasktoken` immediately. Use
`wait_for_task` to wait or `get_task` for a one-time status check.

### wait_for_task

Wait for an existing task without submitting another model run. Calls
`POST /Task/Detail` repeatedly for a bounded interval.

| Parameter | Type | Description |
|-----------|------|-------------|
| `tasktoken` | string (optional) | The task token returned from `run_model` |
| `taskid` | string (optional) | The task ID (alternative to `tasktoken`) |
| `timeout_seconds` | number (optional) | Max seconds for this wait window (default 45, max 3600) |

If the task completes, this tool returns the final text and file outputs. If it
is still active, it returns the same identifier so the assistant can call
`wait_for_task` again in the same conversation. This continuation does not
create or bill another model run.

### get_task

Check task status and get results. It performs one immediate check by default,
or a short bounded wait when `wait_seconds` is set. Calls `POST /Task/Detail`
on the Wiro API.

| Parameter | Type | Description |
|-----------|------|-------------|
| `tasktoken` | string (optional) | The task token returned from `run_model` |
| `taskid` | string (optional) | The task ID (alternative to tasktoken) |
| `wait_seconds` | number (optional) | Short bounded wait before returning (default 0, max 45). Use `wait_for_task` for resumable long generations. |

Returns the task's current `status`, `pexit` (process exit code), `outputs` (file URLs), `debugoutput` (LLM responses), `elapsedseconds`, and its cost: the list price (`costUsd`) and, once Wiro has booked it, what the run was charged (`chargedUsd`).

**Determining success:** Check `pexit`, where `"0"` means success and any other value means failure. For LLM models, the response is available as structured content in `outputs` (with `contenttype: "raw"`) and as merged plain text in `debugoutput`. See [Tasks](/docs/tasks) for the full task lifecycle.

`task_error` needs context: a live WebSocket event with that name is an interim
stderr log, while `status: "task_error"` returned by Task/Detail marks a
pre-execution recovery state. Neither closes the task; `wait_for_task` continues
until `task_postprocess_end` or `task_cancel`.

### list_tasks

List recent model-generation tasks in the authenticated project's workspace (personal or team), from every project in it and from wiro.ai. Steps of workflow runs are not listed: `list_workflow_runs` has those. The model runs Studio starts for you are your own tasks and are listed with the rest; `list_studio_results` lists only Studio's. Calls `POST /Task/List` without a `uuid`; Wiro derives the workspace from the API credential.

| Parameter | Type | Description |
|-----------|------|-------------|
| `start` | number (optional) | Pagination offset (default 0) |
| `limit` | number (optional) | Maximum tasks to return (default 20, max 100) |
| `model` | string (optional) | Model slug or partial model-name filter |

Returns newest-first task summaries with stable state, model, task ID, timestamps, duration, cost, and limited output links. Call `get_task` with a returned `taskid` for the complete result.

### get_task_price

Get the cost of a completed task. Calls `POST /Task/Detail` on the Wiro API and returns billing information.

| Parameter | Type | Description |
|-----------|------|-------------|
| `tasktoken` | string (optional) | The task token returned from `run_model` |
| `taskid` | string (optional) | The task ID (alternative to tasktoken) |

Returns the task's billing status, total cost, and duration. Only successful tasks (`pexit: "0"`) are billed, and a Wiro-hosted LLM run stopped with `kill_task`, for the seconds it ran. Failed tasks show `$0` with a clear explanation. Useful for checking costs after a run completes.

### cancel_task

Cancel a task that is still queued (before worker assignment). Calls `POST /Task/Cancel` on the Wiro API.

| Parameter | Type | Description |
|-----------|------|-------------|
| `tasktoken` | string (optional) | The task token returned from `run_model` |
| `taskid` | string (optional) | The task ID (alternative to `tasktoken`) |

Tasks that have already been assigned to a worker cannot be cancelled. Use `kill_task` instead.

### kill_task

Kill a task that is currently running (after worker assignment). Calls `POST /Task/Kill` on the Wiro API.

| Parameter | Type | Description |
|-----------|------|-------------|
| `tasktoken` | string (optional) | The task token returned from `run_model` |
| `taskid` | string (optional) | The task ID (alternative to `tasktoken`) |

The worker will stop processing and the task will move to `task_cancel` status.

### upload_file

Upload a file from a URL to Wiro for use as model input. Downloads the file and uploads it to Wiro's file system via `POST /File/Upload`.

> **Tip:** Most models take a public URL instead of an upload, so you don't need to upload first: in the field itself for a `combinefileinput` (e.g. `inputImage` on most image models), or in the `{id}Url` / `UrlMultiple` field for a `fileinput` or `multifileinput` (e.g. `inputImageUrl`). `get_model_schema` shows each parameter's type. Use `upload_file` when you need to reuse the same file across multiple runs or when the model specifically requires a Wiro-hosted file. See [Model Parameters](/docs/model-parameters) for details.

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string | URL of the file to upload (image, audio, video, document) |
| `file_name` | string (optional) | Custom filename for the upload. If not provided, derived from the URL. |

Returns the uploaded file's Wiro URL, which can be passed to any model parameter that accepts a file (e.g. `inputImage`, `inputAudio`).

### search_docs

Search the Wiro documentation for guides, API references, and code examples.

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | What you're looking for, e.g. `"how to upload a file"`, `"websocket"`, `"authentication"`, `"LLM streaming"` |

Returns relevant documentation sections matching your query.

### get_account and get_playbook

`get_account` names the workspace of the connected project, personal or a
team, and shows that wallet's balance. It is also the call that proves the
connection works, since model search, schema reads and `search_docs` answer
without credentials. Without arguments it reads the balance and the
workspace's spend limits, departments included, each with what it has used this
period and whether it is used up. A used-up limit refuses new work with error code `93` even when the
wallet has money. With
`recent_transactions` (1 to 50) it also lists that many of the wallet's latest
transactions, newest first, as the Transactions page of the Wiro dashboard
shows them: each row's time, type, whether it adds to the wallet or takes from
it, the amount in USD and what it was for, such as a model run, a store item or
an agent. That is how to check that a charge or a credit landed. In a team the
wallet is shared, so the list holds the whole team's activity.
`transactions_start` pages back: pass the `nextStart` of the last answer.
`get_playbook` takes `topics`, one or
more of the playbook topics listed under [Available Tools](#available-tools),
such as `["workflows"]` or `["agents", "billing"]`.

### Workflow tools

The workflow, conversation, agent and Controls tools publish their full input
schemas, which your MCP client reads, so the tables below list only their main
arguments. A workflow is named by its full slug, such as `product-shots-a1B2c`,
and a run by its run token. The [Workflows](/docs/workflows) page describes the
API behind these tools.

| Tool | Main arguments |
|------|----------------|
| `list_workflows` | `scope` (`mine` or `public`), `search`, `tags`, `model`, `sort`, `start`, `limit` |
| `get_workflow` | `slug`, `include_graph` |
| `create_workflow` | `title`, `contents` (the graph), `description`, `tags` |
| `update_workflow` | `slug`, `loaded_updatetime`, `title`, `description`, `tags`, `contents`, `confirm` |
| `clone_workflow` | `slug` |
| `delete_workflow` | `slug`, `confirm` |
| `run_workflow` | `slug`, `input` (values keyed by the workflow's input names), `breakpoint_node_id`, `wait_seconds` |
| `wait_for_workflow_run` | `workflowtoken`, `wait_seconds`, `debug_node_id` (shows what a step's model received) |
| `resume_workflow_run` | `workflowtoken`, `breakpoint_node_id`, `wait_seconds` |
| `list_workflow_runs` | `status`, `search`, `start`, `limit` |
| `save_workflow_from_agent` | `message_id`, `session`, `artifact_hash` (which proposal), `workflow` and `loaded_updatetime` to save onto an existing workflow, `confirm` |

### Conversation tools

These tools work the same for Studio, the Workflow Agent and your own agents.
`agent` is `"studio"`, `"workflow-agent"` or the guid of one of your agents,
and `session` names the conversation, following the session name rule under
[Available Tools](#available-tools). See [Studio](/docs/studio),
[Workflow Agent](/docs/workflow-agent) and
[Agent Messaging](/docs/agent-messaging).

| Tool | Main arguments |
|------|----------------|
| `send_agent_message` | `agent`, `message`, `session`, `model` (Studio and the Workflow Agent), `attachment_urls`, `workflow` (the workflow to edit, Workflow Agent only), `wait_seconds` |
| `get_agent_message` | `agent`, `message_id`, `session`, `wait_seconds` |
| `get_agent_conversation` | `agent`, `session` (leave it out to list the conversations, newest first), `limit`, `before` (older messages: pass `nextBefore`), `start` (older conversations: pass `nextStart`; a list longer than one page also returns `total`) |
| `cancel_agent_message` | `agent`, `message_id`, `session` |
| `delete_agent_session` | `agent`, `session`, `confirm` |
| `list_studio_results` | `limit` (up to 100 recent runs), `state`, `since` |
| `answer_agent_approval` | `agent` (the agent's guid), `messageguid`, `cardid`, `answer` (`allow`, `always` or `decline`), `confirm` |

### Agent tools

An agent is named by its guid, which `list_my_agents` returns. See
[Agent Overview](/docs/agent-overview), [Agent Builder](/docs/agent-builder),
[Agent Connectors](/docs/agent-connectors), [Agent Credentials](/docs/agent-credentials) and
[Agent Skills](/docs/agent-skills) for the API behind these tools.

| Tool | Main arguments |
|------|----------------|
| `list_agent_templates` | `search`, `category`, `sort` (`newest`, `popular` or `title`), `start`, `limit` |
| `get_agent_template` | `template`, `include_tasks` |
| `list_agent_connectors` | `name`, `search`, `category`, `agent_guid` (its connections too) |
| `list_agent_skills` | `name`, `capability` |
| `deploy_agent` | `template`, or `custom: true` with `skills`; `tier` (`starter`, `pro` or `max`), `title`, `credentials`, `connectors` (slugs from `list_agent_connectors`, at most 50 different ones), `chat_setup` (`all`, `webchat` or `off`), `timezone` (an IANA name such as `"Europe/Istanbul"`), `confirm`, `confirm_charge_usd` |
| `list_my_agents` | `sort`, `start`, `limit` |
| `get_my_agent` | `agent_guid`, `wait_seconds` (wait until it is running) |
| `control_agent` | `agent_guid`, `action` (`start`, `stop` or `restart`) |
| `update_agent` | `agent_guid`, `title`, `description`, `timezone`, `team_session_mode`, `chat_model`, `cron_model`, `enabled_commands`, `chat_setup` (`all`, `webchat` or `off`; `null` goes back to `all`) |
| `apply_agent_skills` | `agent_guid`, `skills`, `add_dependencies`, `idempotency_key` (only to repeat a change whose answer did not arrive) |
| `set_agent_credentials` | `agent_guid`, `credential`, `fields` |
| `connect_agent_connector` | `agent_guid`, `connector`, `action` (`connect` or `status`), `values`, `mode` (`sign_in` or `key`), `region` (only for a connector with regions), `project_id`, `redirect_url`, `wait_seconds`, `confirm` |
| `set_agent_connector_accounts` | `agent_guid`, `connector`, `accounts` (leave it out to see the choices) |
| `disconnect_agent_connector` | `agent_guid`, `connector`, `confirm` |
| `get_agent_connector_permissions` | `agent_guid`, `connector` |
| `set_agent_connector_permissions` | `agent_guid`, `connector`, `categories` (`read`, `create` or `change`, each with `chat` and `autopilot`), `tools` (values by action name), `reset`, `confirm`, `summary_id` |
| `list_projects` | `agent_guid` (optional: also says which listed project that agent uses) |
| `bind_agent_project` | `agent_guid`, `project_id` (from `list_projects`; leave it out for the connection's own project), `confirm` |
| `manage_agent_custom_skill` | `agent_guid`, `action` (`upsert`, `rename`, `delete`, `history` or `revert`), `key`, `kind`, `value`, `interval`, `enabled`, `confirm` |
| `manage_agent_billing` | `agent_guid`, `action` (`subscribe`, `change_plan`, `cancel` or `renew`; `buy_credits` is retired and charges nothing), `plan` (`starter`, `pro` or `max`, for `subscribe` and `change_plan`), `confirm`, `confirm_charge_usd` |
| `get_agent_activity` | `agent_guid`, `kind` (`usage`, `logs` or `log_dates`), `entries` (for `usage`: `all`, `ai-usage`, `model-run`, `plan` or `funds`), `date` |
| `delete_agent` | `agent_guid`, `confirm` |

`connectors` on `deploy_agent` chooses connectors for the agent, as the
Connectors step of the [agent builder](https://wiro.ai/agents/build) does: at
most 50 different ones, a repeated slug counting once. They are checked against
the connector catalog before the quote: a slug the catalog doesn't offer is
refused with nothing quoted or charged, and a chat channel such as `telegram` is
not a connector (`credentials` sets it). The quote names them in
`connectorsChosen`. If they are refused at the confirmed deploy, because the
catalog stopped offering one after the quote or couldn't be read, nothing is
created or charged, and for a connector the catalog no longer offers the result
asks for a new quote without it. Choosing connects nothing and asks for no key:
the agent keeps them, its Connectors tab on wiro.ai lists them first among the
ones not connected, and you connect each one after the deploy with
`connect_agent_connector`. The deploy's result, `list_my_agents` and
`get_my_agent` return them as `chosenConnectors` (an empty list when none were
chosen). `get_my_agent` also names the ones that aren't connected yet, which is
not a fault in the setup, and any the catalog no longer offers, which can't be
connected. See [Chosen connectors](/docs/agent-overview#chosen-connectors) for
the API behind it.

`timezone` on `deploy_agent` is the agent's time zone from its first start: its
scheduled tasks run on it, and the agent reads and gives times in it. The
assistant sends yours when it knows it, and doesn't ask for it. Left out, the
agent starts in UTC. The quote names the time zone before anything is paid, and
`update_agent` changes it later. A name that isn't a time zone, or an offset
such as `+03:00`, is refused with nothing quoted or charged. See
[`POST /UserAgent/Deploy`](/docs/agent-overview#post-useragentdeploy) for the
API behind it.

`region` on `connect_agent_connector` is the region your account is in, for a
connector whose vendor keeps each account in one of several, such as Amplitude.
The assistant asks you for it before a new connection: without it nothing is
sent, and the result names the regions to choose from. A connection keeps its
region when you connect it again. Another region starts over, with the values
and accounts given again. See
[Connectors with regions](/docs/agent-connectors#connectors-with-regions) for
the API behind it.

`list_projects` lists the projects of the connected project's workspace by id
and name. It marks the connection's own project, the projects this connection
can connect to an agent (the ones you created, or any project of a team you are
an admin of) and the projects with an IP whitelist, and it shows no keys.
`bind_agent_project` sets the Wiro project an agent's video and voice skills
run models with. It does not connect the Wiro AI Models connector (`wiro`),
which gives the agent Wiro's model tools and always runs with this same
project. Called without `confirm`, it changes nothing: it shows the project, the one it
replaces, whether a running agent restarts and which wallet pays for the
agent's model runs (the wallet of the workspace that owns the project). After
you agree, the assistant repeats the call with `confirm: true`, as its
`nextAction` shows. Connecting the project an agent already has changes
nothing and restarts nothing. On a team agent, a team admin can connect any
project of the team, and the person who deployed the agent the projects they
created. The API behind it is
[`POST /UserAgent/CredentialProjectBind`](/docs/agent-overview#post-useragentcredentialprojectbind).

### Controls tools

A limit or a rule is for one scope: `account`, `member` (a team member, by
e-mail or user uuid), `project` (an API key, by its project's id or name; left
out, the key of this connection), `surface` or `agent` (by guid or name). A
limit can also be a department's: `group` (some of a team's members, by the
department's name or guid), and a PII Protection rule is never for an `agent`. See
[Spend Limits](/docs/spend-limits), [Model Access](/docs/model-access),
[Data Retention](/docs/data-retention),
[PII Protection](/docs/pii-protection#pii-protection-rules) and
[Data Storage](/docs/data-storage) for the API behind these tools.

| Tool | Main arguments |
|------|----------------|
| `get_controls` | `usage` (`month` or `day`: also that period's spending by surface, member, API key and agent) |
| `check_model_access` | `model` (`owner/slug` or id), `member`, `project`, `surface`, `agent` |
| `manage_spend_limit` | `action` (`set` or `remove`), `scope` and its target (`member`, `group`, `project`, `surface` or `agent`), `period` (`month` or `day`), `amount_usd`, `alert_percent` (`50`, `80`, `90` or `null`), for a department `add_members`, `remove_members` (e-mails or user uuids) and `new_name`, `limit_guid` (in place of `scope` and its target), `confirm` |
| `manage_model_access` | `action` (`update`, `replace` or `remove`), `scope` and its target, `everything_else` (`allow` or `block`), `categories`, `models`, `rule_guid` (to remove), `confirm` |
| `manage_data_retention` | `action` (`set` or `remove`), `scope` and its target, `keep_seconds` (how long the content is kept after a run ends; `0` is right away), `earlier` (`true` also covers runs that have already ended), `rule_guid` (in place of `scope` and its target), `confirm` |
| `manage_pii_protection` | `action` (`set` or `remove`), `scope` and its target, `level` (`ai`, `client` or `live`), `rule_guid` (in place of `scope` and its target), `confirm` |
| `manage_data_storage` | `action` (`list`, `set` or `remove`), `scope` and its target, `location` (`paris` or `istanbul`), `storage` (the name or guid of a connected storage that gets a copy, `null` for no copy), `copies` (`all` or `outputs`), `rule_guid` (in place of `scope` and its target), `confirm` |

Called without `confirm`, the five manage tools change nothing: they return the
change summary. After you agree, the assistant repeats the call with
`confirm: true`, as its `nextAction` shows. In `manage_model_access`, `update`
keeps the entries of a rule that you don't name, and `replace` writes the whole
rule again. In `manage_data_storage`, `set` keeps what you leave out as the rule
has it.

`set` with a `group` the team doesn't have makes a new department, which needs
`amount_usd` and `add_members`. With one it has, `set` changes only what you
give, so the amount, the name and the people you leave out stay. `remove`
deletes the department, and its people stay in the team. In their structured
output, `get_controls` and `get_account` list departments under `departments`,
apart from the other limits.

## FAQ

### What models can I use?

All models in the [Wiro catalog](https://wiro.ai/models): image generation, video, audio, LLMs, 3D, and more. Use `search_models` to discover what's available.

### Is my API key stored?

No. The server is fully stateless. Your credentials are sent per-request and never stored or logged.

### Does it cost extra?

No. The MCP server itself is free. You pay the normal [Wiro prices](https://wiro.ai/pricing) for the work the tools start: model runs, the model steps of workflow runs, Studio and Workflow Agent turns, and agent plans and the AI usage agents pay from the balance.

### What about rate limits?

The hosted MCP endpoint counts requests for each Bearer token, or for each
caller IP when a request has none, in a fixed 60-second window. Each window
allows 60 tool calls and prompt reads, where every message of a batch counts,
and 300 other requests, such as `initialize`, notifications, listings and
`ping`. Responses carry `RateLimit-Limit`, `RateLimit-Remaining` and
`RateLimit-Reset` (seconds) for the 60-call budget.

A request over the limit gets HTTP `429` with `Retry-After`, the same RateLimit
headers for the limit it hit, and a JSON-RPC error (code `-32000`) that says it
was not run and when to try again. A batch larger than one window allows gets
HTTP `400` (code `-32600`): it was not run, and it has to be split. These
limits come on top of Wiro API project limits. Long generations do not require
rapid polling: follow the returned bounded `wait_for_task` action.

### Can I self-host?

Yes. See the [Self-Hosted MCP](/docs/mcp-self-hosted) page for instructions on running the MCP server locally or on your own infrastructure.
