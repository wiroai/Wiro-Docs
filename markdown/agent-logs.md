# Agent Logs

Per-instance activity feed (tool calls, Scheduled Task runs, message exchanges, and turn boundaries) for any deployed agent.

## Overview

Every Wiro agent appends one structured `ActivityEvent` JSON line per tool call, LLM turn boundary, scheduled task run and billed turn, plus each message that arrives on a connected Telegram, Slack or Discord channel. Secrets (matched by field name and by high-entropy value), internal tool-call IDs and API credentials are redacted before an event is written, so what shows up in `Logs` is safe to show end users.

A daily JSONL file is written for each calendar day; files older than 7 days are gzipped, files older than 180 days are deleted by the agent's daily maintenance, and sooner when a [Data Retention rule](/docs/agent-overview#how-long-chats-are-kept) keeps them for fewer days.

The feed also lists what people and API keys did to the agent: starts and stops, renames, skill, connector and billing changes, connections, Screen views and Take Control sessions, browser resets, and deleted log days, each with who did it. These [who-did-what rows](#who-did-what-rows) don't depend on the agent running.

The endpoints below are **owner-or-team-admin** scoped. Plain members of the agent's team get code `97` (`Only a team admin can perform this action on a team-owned agent.`); outside callers get code `96` (`You don't have access to this user agent`).

| Endpoint | Purpose |
|----------|---------|
| `POST /UserAgent/Logs` | Live tail (last N events for today, or a specific date). Poll it every 30 seconds or more. |
| `POST /UserAgent/LogsList` | List the days (`YYYY-MM-DD`) that have activity, with the size of each day's log. |
| `POST /UserAgent/LogsFile` | Read the **full** log of a specific date. |
| `POST /UserAgent/LogsDelete` | Delete the agent's own turns and tool calls for one date. Idempotent. |
| `POST /UserAgent/RunStreamToken` | Get a token for following the agent's Scheduled Tasks, background runs and model runs live on the [Agent WebSocket](/docs/agent-websocket#following-an-agents-background-runs), instead of polling `Logs`. |

> **Activity feed vs `Message/History`.** `Message/History` is a chat-bubble-level read of the conversation. `Logs` is a **runtime** view: every tool call, every turn and every scheduled task run. It also lists the agent's own housekeeping steps that the message `timeline` leaves out, such as looking up a tool or reading a skill. They serve different audiences (`Message/History` for end users, `Logs` for operators / power users).

## ActivityEvent Shape

Every event is a JSON object with this base shape:

```json
{
  "ts": "2026-05-03T14:00:10.234Z",
  "kind": "tool_completed",
  "tool": "web_fetch",
  "title": "Fetched URL: blog.example.com",
  "summary": { "host": "blog.example.com" },
  "durationMs": 1840,
  "ok": true,
  "userUuid": "ada-uuid",
  "user": {
    "uuid": "ada-uuid",
    "firstname": "Ada",
    "lastname": "Lovelace",
    "email": "ada@example.com",
    "username": "ada",
    "avatar": "https://cdn.wiro.ai/avatars/ada.webp",
    "avatarinitials": "AL"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `ts` | `string` | ISO-8601 UTC datetime when the event was recorded (e.g. `"2026-05-03T14:00:10.234Z"`). Parse with `Date.parse(ts)` for arithmetic. |
| `kind` | `string` | Fine-grained event class. One of: `"turn_started"`, `"turn_ended"` (an LLM turn boundary); `"tool_started"`, `"tool_completed"` (one pair per tool call); `"tool_blocked"` (a tool call the agent's safety rules refused); `"cron_finished"` (a scheduled task finished); `"user_message"` (a message received on a connected Telegram, Slack or Discord channel, not web chat); `"token_usage"` (a billed turn's token usage: chat / Scheduled Task / voice post-call); `"token_usage_idempotent"` (a replayed usage report, already billed, informational only); `"media_relay"` (files from a reply were delivered); `"background_reply"` (a result that finished in the background was delivered to the chat). Rows about what was done to the agent have [`AGENT_*` and `CONNECTOR_*` kinds](#who-did-what-rows), and two note rows, `"runtime_log_unavailable"` and `"runtime_log_deleted"`, say what part of a day is missing. Show any kind you don't recognize by its `title`. |
| `tool` | `string?` | Present on `tool_started` / `tool_completed` / `tool_blocked`. The name of the tool the agent used. |
| `toolintegration` | `string?` | On `tool_started` and `tool_completed` when the step works in a connector: the connector's `slug` from `POST /AgentConnector/List`, for example `"wordpress"`, or `"wiro"` for Wiro AI Models. Same closed list as on [timeline tool blocks](/docs/agent-messaging#tool-integration-and-action-values). |
| `toolaction` | `string?` | On `tool_started` and `tool_completed` when a word fits the step: what it does, for example `"click"`. Same closed list as on [timeline tool blocks](/docs/agent-messaging#tool-integration-and-action-values). Never set together with `toolintegration`. |
| `title` | `string` | Human-readable one-line description of what happened (e.g. `"Fetched URL: blog.example.com"`, `"wordpress__create_post"`, `"Token Usage"`). Always present. |
| `summary` | `object?` | Structured event-specific payload. Opaque on the wire, so render it as JSON when expanding the row. Secret values (`apikey`, `apppassword`, `clientsecret`, `bearer`, `token`, …) are masked before the event is written. Common keys: `file`, `method`, `host`, `path`, `preview`, `messageCount`, `code`, `jobId`, `status`, `reason`. |
| `durationMs` | `number?` | Wall-clock duration in milliseconds. Populated on `tool_completed`, `turn_ended`, `cron_finished` and `token_usage` events. |
| `ok` | `boolean?` | `true` for a successful completion, `false` for a failure. Populated on `tool_completed`, `turn_ended` and `cron_finished` events, and `false` on `tool_blocked`. The rows of a held, paused or blocked tool call carry `status` in place of `ok` and `error`. Pair with `error` for failure rows. It is always `true` on `AGENT_*` and `CONNECTOR_*` rows. A `turn_ended` for a turn the caller cancelled has no `ok`, and its title reads `Agent turn cancelled`. One for a turn that failed, such as a turn whose model calls were refused, has `ok: false` and the title `Agent turn failed`. A `cron_finished` for a Scheduled Task run that was paused has no `ok` either. Its title starts with `Paused without an active plan:` when the agent has no active plan, else with `Paused by a spend limit:` when the agent's spend limit is reached, else with `Paused by a Model Access rule:` when its Model Access rule blocks the task's model. |
| `error` | `string?` | On a failure row (`ok: false`): a fixed sentence, whatever failed. The failure's own reason never reaches the log. A failed tool call's `tool_completed` row reads `The operation could not be completed.`, or `The external request could not be completed.` for a Reddit call. A failed turn whose failure has a code reads, on its `turn_ended` row, that code in brackets, the one `summary.code` holds, and the sentence the agent says for it in Telegram, Slack and Discord (see [Failed turns](/docs/agent-messaging#failed-turns)), such as `[NO_ACTIVE_PLAN] This agent has no active plan, so it paused.` Match the code, never the sentence. Any other `error` reads `Agent is temporarily unavailable. Please try again shortly.` |
| `status` | `string?` | On `tool_blocked` and `tool_completed` rows of a tool call that neither ran nor failed, in place of `ok` and `error`. `"held"`: a connector call held for a person's approval (see [Permissions and Approvals](/docs/agent-connectors#permissions-and-approvals)), on its `tool_blocked` row and, when it has one, its `tool_completed` row. `"paused"`: a browser or desktop call refused during Take Control (see [While You Have Control](/docs/agent-overview#while-you-have-control)), on its `tool_completed` row. `"blocked"`: a connector call refused because its tool is set to `block` (see [Permissions and Approvals](/docs/agent-connectors#permissions-and-approvals)), on its `tool_blocked` row and, when it has one, its `tool_completed` row. It is also what a page on a site the agent may not open reads (see [Allowed Sites](/docs/agent-overview#allowed-sites)), on either row, with `site_not_allowed` as the `reason` in `summary`. Show none of them as a failure. Rows written before `status` existed don't carry it, and a blocked call's rows written before `"blocked"` existed read `ok: false`. |
| `cost` | `object?` | Legacy per-action charge, `{ credits, skill, action }`. Only events recorded before agents switched to per-turn token billing can carry it; current events never do. See the `token_usage` event for what a turn cost. |
| `userUuid` | `string?` | UUID of the actor who triggered the event. `"system"` for Scheduled Task runs and other automatic events. May be missing on older rows, in which case the server falls back to the agent owner. |
| `user` | `object\|null` | Resolved actor: `{ uuid, firstname, lastname, email, username, avatar, avatarinitials }`. `null` when `userUuid` is `"system"` (automation, Scheduled Tasks) or when the user record was deleted. |

> **What is `summary` for?** Tool events carry a short summary of the call: for example the file path for file tools, the program for `exec`, or the method, host and path for web requests. Turn events carry a short `preview` (plus `messageCount` on `turn_ended`, and `code` on a failed turn whose failure has one: the code of [Failed turns](/docs/agent-messaging#failed-turns) without its brackets, such as `NO_ACTIVE_PLAN`); `cron_finished` carries `{ jobId, status }`, plus `reason` (`plan`, `spend_limit` or `model_access`) when `status` is `paused`; `user_message` carries `{ preview }`; `tool_blocked` carries the `reason`, and for a site the agent may not open the `site` too. A connector's tool is named `<slug>__<tool>`, such as `wordpress__create_post`: its `tool` and `title` are that name, `toolintegration` is the connector's `slug`, and `summary` is `{}`, because a connector call's arguments and results never reach the log. A Reddit (`reddit`) call is titled `Reddit API operation`, and its `summary` is `{ "service": "reddit", "retentionRedacted": true }`. Treat the object as opaque and render-on-expand, since its shape depends on the tool and may change without a docs revision.

To tell what a tool call is doing, read `toolintegration` and `toolaction` instead of parsing `title` or `summary`. Both are missing when no word fits the step, and `tool_blocked` events don't carry them.

### Token-usage events

A `token_usage` event records the tokens and the AI usage of one billed turn: a chat reply, a Scheduled Task run, or a voice post-call. A `token_usage_idempotent` event carries the **same shape** for a replayed usage callback that was already billed (informational; it does not deduct again). On top of the base `ActivityEvent` fields, these events add:

| Field | Type | Description |
|-------|------|-------------|
| `model` | `string` | Canonical model slug that served the turn (e.g. `"openai/gpt-5.4"`). |
| `tokens` | `object` | Nested token counts in **camelCase**: `{ input, output, cacheRead, cacheWrite, total }` (each an integer). |
| `tokencost` | `number` | The turn's AI usage, in cents (`5` is $0.05). |
| `tokencostestimate` | `boolean?` | `true` when Wiro measures the agent's model calls itself (see [Rows that cover several model calls](/docs/agent-transactions#metered-token-rows)): `tokencost` is then an estimate, the turn's calls priced at the agent's rates. What was billed is in the agent's `ai-usage` rows in [Transactions](/docs/agent-transactions), which add calls up across turns, carry what is left under a cent to the next row and can include calls the turn's row doesn't count. Missing when the turn was billed exactly its `tokencost`. |
| `durationMs` | `number` | Wall-clock duration of the turn in milliseconds. |
| `calls` | `number` | Number of LLM calls made during the turn. |
| `remainingcredits` | `number` | Deprecated: kept for older readers and will be removed. Read the agent's AI usage and balance from `usage` on [`UserAgent/Detail`](/docs/agent-overview#usage-object). |

```json
{
  "ts": "2026-05-03T14:02:55.310Z",
  "kind": "token_usage",
  "title": "Token Usage",
  "model": "openai/gpt-5.4",
  "tokens": { "input": 3450, "output": 820, "cacheRead": 2400, "cacheWrite": 0, "total": 6670 },
  "tokencost": 5,
  "durationMs": 4200,
  "calls": 2,
  "userUuid": "system",
  "user": null
}
```

> **Nested vs flat token fields.** The activity-log `token_usage` event nests its counts in **camelCase** under `tokens.{input, output, cacheRead, cacheWrite, total}`. `input` is uncached input and `total` is the exact sum of all four components. This is distinct from the **flat, lowercase** columns on message rows (`inputtokens`, `outputtokens`, `cachereadtokens`, …). Same underlying data, different shape.

> **AI usage vs. model runs.** An agent's own AI usage is counted once per LLM turn: each `token_usage` event is one billed turn, and its `tokencost` is in cents (`tokencost / 100` is the amount in USD). It comes from the plan's included usage first, then from the Wiro balance. A Wiro model the agent runs, for example for its video skill or through the Wiro AI Models connector (`wiro`), is billed separately: Wiro charges it to the wallet of the workspace that owns the agent's Wiro API key at the model's usual price, passed through unchanged. That run shows up as an ordinary `tool_completed` event with no cost figure; its cost is the task's `chargedcost` (see [Billing & Cost](/docs/tasks#task-billing)), and it is a `model-run` row in the agent's [Transactions](/docs/agent-transactions).

### Who-did-what rows

`Logs` and `LogsFile` also return what people and API keys did **to** the agent, and `LogsList` lists the days that have such rows. These rows sit in the same `events` list, in time order, with an `AGENT_*` or `CONNECTOR_*` value in `kind`. They come on top of the kinds above, which keep their meaning.

```json
{
  "ts": "2026-05-03T09:12:44.000Z",
  "kind": "AGENT_RENAMED",
  "title": "Agent renamed from \"Inbox Bot\" to \"Inbox Watcher\"",
  "ok": true,
  "summary": { "title": "Inbox Watcher", "previoustitle": "Inbox Bot", "fields": ["title"] },
  "userUuid": "ada-uuid",
  "user": {
    "uuid": "ada-uuid",
    "firstname": "Ada",
    "lastname": "Lovelace",
    "email": "ada@example.com",
    "username": "ada",
    "avatar": "https://cdn.wiro.ai/avatars/ada.webp",
    "avatarinitials": "AL"
  }
}
```

`title` is the line to show. `summary` holds the names and amounts behind it, never a connector value. `userUuid` and `user` name who did it. When an API key made the change, the title ends with `, via API key "<project name>"` or `, via API key`. A date in a title, such as the day a plan ends or a plan change starts, is the day in UTC and says so: `2026-06-01 (UTC)`. With both, the key comes last: `Plan cancelled, ends 2026-06-01 (UTC), via API key "Acme App"`.

A title names what changed as the agent's page does: a Skill by its title, a setting by its label with the new value in parentheses, a saved field by its label, and a connector by its catalog `title`. A custom skill or Scheduled Task goes by its title, as the chat names it: its `description` on one line, cut to 80 characters. A rename still names its keys in words (`cs-brand-voice` reads `Brand Voice`). `summary` keeps the keys, such as `util-weather`, `cs-brand-voice`, `timezone Europe/Istanbul` or `wiro.apikey`, and a connector's `slug` as `summary.connector`. A row that adds, updates, reverts or deletes a custom skill or Scheduled Task also keeps the title it had then, when it had one, as `summary.skilltitle` (up to 120 characters). Rows written before that name the task by its title now, or by its key in words once the task is gone. A name that has no title stays as it is, and a connector row written before connectors were named by title names its `slug`.

| `kind` | Example `title` |
|--------|-----------------|
| `AGENT_STARTED`, `AGENT_STOPPED`, `AGENT_RESTARTED` | `Agent started`, `Agent stopped`, `Agent restarted` |
| `AGENT_RUNNING` | `Agent running: started in 32 seconds` (written by Wiro once a start has the agent running, whatever started it: the first start after a deploy, a restart to load a change or a `Start`; `summary.seconds` is how long the start took, and without it the title reads `Agent running`) |
| `AGENT_RENAMED` | `Agent renamed from "Inbox Bot" to "Inbox Watcher"` |
| `AGENT_UPDATED` | `Agent details updated: description, cover` |
| `AGENT_SETTINGS_UPDATED` | `Agent settings updated: Time Zone (Europe/Istanbul)`, `Agent settings updated: Screen (off)`, `Agent settings updated: Allowed Sites (only 3 sites)` |
| `AGENT_TRANSFERRED` | `Agent moved to a team workspace`, `Agent moved to the personal workspace`; the system's rows when the agent's team or organization is deleted read `Agent moved to the personal workspace: its team was deleted` and `Agent moved to the personal workspace: its organization was deleted` |
| `AGENT_INSTRUCTION_ADDED`, `AGENT_INSTRUCTION_UPDATED`, `AGENT_INSTRUCTION_RENAMED`, `AGENT_INSTRUCTION_DELETED`, `AGENT_INSTRUCTION_REVERTED` | `Custom skill added: Brand voice for social posts`, `Scheduled task updated: Weekly inbox health check (text, schedule 0 9 * * 1)`, `Custom skill renamed: Brand Voice to House Style`, `Scheduled task deleted: Weekly inbox health check`, `Custom skill reverted to its preset: Brand voice for social posts` |
| `AGENT_SKILLS_UPDATED` | `Skills updated: Diagrams on, Weather off` |
| `AGENT_CREDENTIAL_SAVED` | `Setting saved: Wiro Project`, `Settings saved: Telegram Bot Token, Allowed Telegram DM User IDs` (a channel, the agent's Wiro project or another setting of the agent; connecting a connector writes `CONNECTOR_CONNECTED`, and connecting Wiro AI Models with a project writes only that) |
| `AGENT_CREDENTIAL_REVEALED` | `Setting revealed: Telegram Bot Token` (someone showed a saved key in full in the Wiro panel; the row never holds the key) |
| `AGENT_CREDENTIAL_REMOVED` | `Disconnected: wiro` (the agent's Wiro project was disconnected because the agent moved to a workspace the project isn't in, or because the project's team or organization was deleted) |
| `CONNECTOR_CONNECTED`, `CONNECTOR_DISCONNECTED` | `Connector connected: Serper`, `Connector disconnected: Serper` (see [Agent Connectors](/docs/agent-connectors)). When the agent moves to a workspace its Wiro project isn't in, or its Wiro project's team or organization is deleted, Wiro writes `Connector disconnected: Wiro AI Models` with `summary.reason` `"workspace"` next to the `AGENT_CREDENTIAL_REMOVED` row (see [Moving the agent to another workspace](/docs/agent-connectors#moving-the-agent-to-another-workspace)) |
| `CONNECTOR_ACCOUNTS_SET` | `Connector accounts set: Facebook Pages` |
| `CONNECTOR_REAUTH` | `Connector needs to be connected again: Facebook Pages` (written by Wiro when a sign-in expired or was revoked) |
| `CONNECTOR_PERMISSIONS_SET` | `Connector permissions changed: Serper web_search, Chat Ask to Block`: up to three of the cells the change moved, then how many more, or `Connector permissions changed: Serper reset to the defaults`, with each cell in `summary.changes` (see [ConnectorSetPermissions](/docs/agent-connectors#post-useragentconnectorsetpermissions)); `Connector permissions changed: WordPress (update_post), from chat` when Always allow on an approval card changed a tool's values |
| `CONNECTOR_APPROVAL_ANSWERED` | `Approval allow: WordPress update_post` (`allow`, `always` or `decline`: the answer that took effect, so an Always allow that allowed the call once reads `allow`; see [ApprovalCardAct](/docs/agent-connectors#post-useragentmessageapprovalcardact)). A card answered in its Telegram, Slack or Discord conversation reads `Approval allow: WordPress create_post in Telegram` |
| `AGENT_PLAN_STARTED`, `AGENT_PLAN_RENEWED`, `AGENT_PLAN_CANCELLED`, `AGENT_PLAN_RESUMED` | `Starter plan started: $5.00 charged`, `Starter plan renewed: $5.00 charged`, `Plan cancelled, ends 2026-06-01 (UTC)`, `Plan cancellation undone` |
| `AGENT_PLAN_ENDED` | `Starter plan ended: the wallet could not pay the renewal`, `Pro plan ended: it was set to cancel` (written by Wiro; the agent stops when its plan ends) |
| `AGENT_PLAN_NOT_SAVED` | `Pro plan renewal did not finish: $24.00 charged`, `Max plan start did not finish: $100.00 charged` (the wallet paid and the plan could not be saved; see [Plan payments that did not finish](/docs/agent-transactions#plan-not-saved)) |
| `AGENT_TIER_UPGRADED` | `Plan upgraded from Starter to Pro; $12.50 charged` |
| `AGENT_PLAN_CHANGE_SCHEDULED`, `AGENT_PLAN_CHANGE_CANCELLED` | `Plan change scheduled: Pro to Starter on 2026-06-01 (UTC)`, `Scheduled plan change cancelled: stays on Pro` |
| `AGENT_PLAN_MOVE_SCHEDULED` | `Moves to the Starter plan ($5.00 a month) on 2026-06-01 (UTC)` (an agent subscribed before the three plans) |
| `AGENT_CREDITS_PURCHASED` | Older rows only: a pack bought before packs were retired, with what it cost |
| `AGENT_CHECKOUT_CREATED` | Older rows only: a card checkout link for a plan, from before plans moved to the balance |
| `AGENT_LOG_DAY_DELETED` | `Activity log day deleted: 2026-05-02` |
| `AGENT_SCREEN_VIEWED`, `AGENT_SCREEN_CONTROLLED` | `Watched the agent's screen`, `Took control of the agent's screen` |
| `AGENT_SCREEN_CONTROL_ENDED` | `Control of the agent's screen ended after 4 minutes 10 seconds: handed back` (`summary: { seconds, reason }`; see [Screen in the Activity Log](/docs/agent-overview#screen-in-the-activity-log)) |
| `AGENT_BROWSER_RESET` | `Agent browser reset` (see [Resetting the Browser](/docs/agent-overview#resetting-the-browser)) |
| `AGENT_DISK_ALMOST_FULL`, `AGENT_DISK_FULL` | `Disk almost full: 210 MB of 250 MB used.`, `Disk full: 260 MB of 250 MB used. The agent can't save new files until some are deleted.` (see [Disk Space](/docs/agent-overview#disk-space)) |
| `AGENT_DISK_TEMP_CLEARED`, `AGENT_DISK_HOST_RESTART` | `Temporary files passed 1 GB, so the agent restarted and cleared them.`, `The agent restarted to clear its temporary files.` (see [Disk Space](/docs/agent-overview#disk-space)) |
| `AGENT_CHANGE_APPLIED`, `AGENT_CHANGE_RESTARTED` | `Change applied without a restart: Connectors`, `Agent restarted to load a change` (written by Wiro: a change reached the running agent with no restart, naming what it touched, or the agent restarted to load one; see [Live Changes and Restarts](/docs/agent-overview#live-changes-and-restarts)) |

#### Note rows

Two more kinds say what part of a day is missing. They are notes, so they carry a `title` and no `ok`.

| `kind` | `title` | When |
|--------|---------|------|
| `runtime_log_unavailable` | `The agent's own turns and tool calls can be read while it runs` | The agent isn't running, so only its who-did-what rows are listed. |
| `runtime_log_unavailable` | `The agent's own turns and tool calls could not be read just now` | The agent's host did not answer. Read the day again later. |
| `runtime_log_deleted` | `The agent's own turns and tool calls for this day were deleted on 2026-05-04` | The day's log was deleted on a later day with `LogsDelete`. The day's who-did-what rows follow it. |

## **POST** /UserAgent/Logs

Live tail of the agent's activity feed. Returns the last N events for the requested date (defaults to today).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `useragentguid` | string | Yes | Your UserAgent instance guid. |
| `date` | string | No | `YYYY-MM-DD` to read a specific day's file. Default: today (UTC). |
| `lines` | number | No | Max events to return (max 5000). Default: `200`. |

**Polling:** leave 30 seconds or more between repeated polls.

##### Request

```bash
curl -X POST "https://api.wiro.ai/v1/UserAgent/Logs" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "useragentguid": "f8e7d6c5-b4a3-2190-fedc-ba0987654321", "lines": 200 }'
```

##### Response

```json
{
  "result": true,
  "errors": [],
  "date": "2026-05-03",
  "totalLines": 1428,
  "events": [
    {
      "ts": "2026-05-03T14:02:55.310Z",
      "kind": "token_usage",
      "title": "Token Usage",
      "model": "openai/gpt-5.4",
      "tokens": { "input": 3450, "output": 820, "cacheRead": 2400, "cacheWrite": 0, "total": 6670 },
      "tokencost": 5,
      "durationMs": 4200,
      "calls": 2,
      "userUuid": "system",
      "user": null
    },
    {
      "ts": "2026-05-03T14:02:54.902Z",
      "kind": "tool_completed",
      "tool": "wiro__run_model",
      "toolintegration": "wiro",
      "title": "wiro__run_model",
      "summary": {},
      "durationMs": 640,
      "ok": true,
      "userUuid": "system",
      "user": null
    },
    {
      "ts": "2026-05-03T14:00:10.305Z",
      "kind": "tool_completed",
      "tool": "wordpress__create_post",
      "toolintegration": "wordpress",
      "title": "wordpress__create_post",
      "summary": {},
      "durationMs": 1840,
      "ok": true,
      "userUuid": "system",
      "user": null
    },
    {
      "ts": "2026-05-03T13:30:00.000Z",
      "kind": "cron_finished",
      "title": "Cron ran: Scheduled Skill (cs-cron-blog-scanner)",
      "summary": { "jobId": "0f3c2a1b-7d4e-4c8f-9a6b-2e5d1c7f8a90", "status": "ok" },
      "durationMs": 4210,
      "ok": true,
      "userUuid": "system",
      "user": null
    },
    {
      "ts": "2026-05-03T13:14:42.118Z",
      "kind": "turn_ended",
      "title": "Agent turn completed",
      "summary": {
        "preview": "Here is this week's roundup draft…",
        "messageCount": 6
      },
      "durationMs": 8104,
      "ok": true,
      "userUuid": "ada-uuid",
      "user": {
        "uuid": "ada-uuid",
        "firstname": "Ada",
        "lastname": "Lovelace",
        "email": "ada@example.com",
        "username": "ada",
        "avatar": "https://cdn.wiro.ai/avatars/ada.webp",
        "avatarinitials": "AL"
      }
    }
  ]
}
```

> **About the `user` field.** Every event is decorated with the resolved actor: `{ uuid, firstname, lastname, email, username, avatar, avatarinitials }`.
>
> - An event with a user's `userUuid` carries that user's profile, or `null` when the user record was deleted.
> - An event triggered by **automation** has `userUuid: "system"` and `user: null`. That covers Scheduled Task runs, the token usage of scheduled turns, and similar non-interactive writes (the system rows above).
> - An event without a `userUuid` (an incoming channel message, or a row older than user attribution) carries the agent owner's profile, so the row never shows an empty placeholder.

| Field | Type | Description |
|-------|------|-------------|
| `date` | `string\|null` | The actual date the events were read from (`YYYY-MM-DD`). |
| `totalLines` | `number` | Total rows for the day, who-did-what rows and notes included, whatever the `lines` cap. |
| `events` | `array<ActivityEvent>` | Newest first (descending by `ts`): `events[0]` is the most recent event; do not re-reverse. |

With a `lines` cap, older who-did-what rows of the day can take the place of the oldest agent events, up to half of the answer, so a stop from this morning stays in reach on a busy day. The answer stays within `lines`.

**Reading a stopped agent.** When the agent isn't running, or its host doesn't answer, `Logs` still answers `result: true` for a day with who-did-what rows. `events` starts with a `runtime_log_unavailable` note, followed by those rows, and `totalLines` counts the note:

```json
{
  "result": true,
  "errors": [],
  "date": "2026-05-03",
  "totalLines": 3,
  "events": [
    {
      "ts": "2026-05-03T16:20:11.000Z",
      "kind": "runtime_log_unavailable",
      "title": "The agent's own turns and tool calls can be read while it runs",
      "userUuid": "system",
      "user": null
    },
    {
      "ts": "2026-05-03T16:20:11.000Z",
      "kind": "AGENT_STOPPED",
      "title": "Agent stopped",
      "ok": true,
      "userUuid": "ada-uuid",
      "user": { "uuid": "ada-uuid", "firstname": "Ada", "lastname": "Lovelace" }
    },
    {
      "ts": "2026-05-03T09:12:44.000Z",
      "kind": "AGENT_CREDENTIAL_SAVED",
      "title": "Setting saved: Wiro Project",
      "ok": true,
      "summary": { "fields": ["wiro.apikey"] },
      "userUuid": "ada-uuid",
      "user": { "uuid": "ada-uuid", "firstname": "Ada", "lastname": "Lovelace" }
    }
  ]
}
```

A day without such rows answers with one of the errors below.

## **POST** /UserAgent/LogsList

Returns the dates that have activity for this agent: days with a log file and days that only have who-did-what rows. Useful for rendering a date-picker.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `useragentguid` | string | Yes | Your UserAgent instance guid. |

##### Response

```json
{
  "result": true,
  "errors": [],
  "dates": [
    { "date": "2026-05-03", "sizeBytes": 184220, "compressed": false },
    { "date": "2026-05-02", "sizeBytes": 41280,  "compressed": true  },
    { "date": "2026-05-01", "sizeBytes": 0,      "compressed": false }
  ]
}
```

Each entry exposes `date` (`YYYY-MM-DD`, sorted newest-first), `sizeBytes` (raw byte size on disk; compressed size when `compressed: true`), and `compressed` (`true` once the day's log has been compressed to `<date>.jsonl.gz`; `false` for the active day's plain `.jsonl`). `sizeBytes` is `0` on a day with who-did-what rows and no log file, for example a day whose log was deleted. Reading either form via `LogsFile` returns the same decoded events. The host retains activity files for 180 days (rolling), or for fewer when a [Data Retention rule](/docs/agent-overview#how-long-chats-are-kept) deletes them sooner; older dates are removed and won't appear here.

**Reading a stopped agent.** When the agent isn't running, or its host doesn't answer, and it has who-did-what days, `LogsList` still answers `result: true` with those days and two more fields:

```json
{
  "result": true,
  "errors": [],
  "runtimeUnavailable": "not_running",
  "note": "The agent's own log days can be read while it runs, so this list may be missing days.",
  "dates": [
    { "date": "2026-05-03", "sizeBytes": null, "compressed": false },
    { "date": "2026-05-01", "sizeBytes": null, "compressed": false }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `runtimeUnavailable` | `string` | `"not_running"` or `"no_answer"`. Present only on this answer. |
| `note` | `string` | `The agent's own log days can be read while it runs, so this list may be missing days.` for `not_running`, `The agent's own log days could not be read just now, so this list may be missing days.` for `no_answer`. |
| `dates[].sizeBytes` | `null` | On this answer the size of a day isn't known. |

An agent with no who-did-what days answers with one of the errors below.

## **POST** /UserAgent/LogsFile

Reads the **full** log of a specific date and returns every event in it, who-did-what rows included. A stopped agent and a deleted day read as on `Logs`. Use this for "Download today's activity" buttons or for off-band analysis.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `useragentguid` | string | Yes | Your UserAgent instance guid. |
| `date` | string | Yes | `YYYY-MM-DD` of the file to read. |

##### Response

```json
{
  "result": true,
  "errors": [],
  "date": "2026-05-02",
  "truncated": false,
  "events": [
    {
      "ts": "2026-05-02T08:00:20.142Z",
      "kind": "turn_started",
      "title": "Agent turn started",
      "summary": { "preview": "Hi, can you draft a roundup post?" },
      "userUuid": "ada-uuid",
      "user": {
        "uuid": "ada-uuid",
        "firstname": "Ada",
        "lastname": "Lovelace",
        "email": "ada@example.com",
        "username": "ada",
        "avatar": "https://cdn.wiro.ai/avatars/ada.webp",
        "avatarinitials": "AL"
      }
    },
    {
      "ts": "2026-05-02T08:00:19.870Z",
      "kind": "user_message",
      "title": "User: Hi, can you draft a roundup post?",
      "summary": { "preview": "Hi, can you draft a roundup post?" },
      "user": {
        "uuid": "ada-uuid",
        "firstname": "Ada",
        "lastname": "Lovelace",
        "email": "ada@example.com",
        "username": "ada",
        "avatar": "https://cdn.wiro.ai/avatars/ada.webp",
        "avatarinitials": "AL"
      }
    }
  ]
}
```

Events are returned **newest first** (descending by `ts`), same as the live tail, so `events[0]` is the most recent; do not re-reverse. The `user` field follows the same resolution rules as the live tail above (see the `Logs` section's "About the `user` field" callout).

> **`truncated`** is `true` when the day's file is larger than 10 MiB. Only its newest 10 MiB of events are returned; older events of that day are not retrievable through this endpoint.

## **POST** /UserAgent/LogsDelete

Deletes the agent's own turns and tool calls for one date: its activity file and the gzipped sibling, if present. Who-did-what rows stay, so the date can stay in `LogsList` with `sizeBytes: 0`. The deletion adds an `AGENT_LOG_DAY_DELETED` row on the day you make it, and reads of an earlier day you deleted start with a `runtime_log_deleted` note that says when. Idempotent: deleting an already-gone date is a success no-op.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `useragentguid` | string | Yes | Your UserAgent instance guid. |
| `date` | string | Yes | `YYYY-MM-DD` of the day to delete. |

##### Response

```json
{
  "result": true,
  "errors": [],
  "date": "2026-05-01",
  "removed": { "plain": false, "gz": true }
}
```

`removed.{plain,gz}` reports which physical files were actually deleted. Both `false` is also a success (file was already gone).

## **POST** /UserAgent/RunStreamToken

Returns a token for following the agent's Scheduled Tasks, background runs and model runs live on the Agent WebSocket, so you see a run while it happens instead of polling `Logs`. Same access as `Logs`: the agent's owner and, on a team agent, the team's admins. A stopped agent gets a token too.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `useragentguid` | string | Yes | The guid of your deployed agent. |

##### Request

```bash
curl -X POST "https://api.wiro.ai/v1/UserAgent/RunStreamToken" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "useragentguid": "f8e7d6c5-b4a3-2190-fedc-ba0987654321" }'
```

##### Response

```json
{
  "result": true,
  "runstreamtoken": "Zr8Qm2Kx7VbN4tLpW1sYc9HdF6gJaE3uTo5iRk0nXqM",
  "expiresat": 1793664000,
  "errors": []
}
```

| Field | Type | Description |
|-------|------|-------------|
| `runstreamtoken` | string \| null | An opaque token valid until `expiresat`, 24 to 48 hours after it is issued. Send it in an `agent_run_subscribe` frame. `null` when the call fails. |
| `expiresat` | number \| null | Unix seconds when the token stops working, for example `1793664000`. `null` when the call fails. |

Keep the token private: whoever holds it can follow the agent's runs until `expiresat`. When less than 12 hours remain, call `RunStreamToken` again and subscribe with the new token. How to subscribe, the events, and the client rules are in [Following an agent's background runs](/docs/agent-websocket#following-an-agents-background-runs).

A failed call has one entry in `errors`:

```json
{
  "result": false,
  "runstreamtoken": null,
  "expiresat": null,
  "errors": [
    {
      "code": 97,
      "message": "Only a team admin can perform this action on a team-owned agent.",
      "time": 1793491800
    }
  ]
}
```

| Error | Code | When |
|-------|------|------|
| `useragentguid is required` | 0 | `useragentguid` is missing or blank |
| `User agent not found` | 95 | Unknown guid, or the agent has been deleted |
| `You don't have access to this user agent` | 96 | The caller is neither the agent's owner nor on its team |
| `Only a team admin can perform this action on a team-owned agent.` | 97 | The caller is a plain member of the agent's team |
| `runstream-unavailable` | 0 | Following runs live is not available right now. Try again later |

## Usage Patterns

### Live polling for an in-app activity feed

Polling `Logs` every 30 seconds is the recommended cadence:

```javascript
async function pollActivity(useragentguid, onEvents) {
  let lastTs = 0;

  setInterval(async () => {
    const { data } = await axios.post(
      'https://api.wiro.ai/v1/UserAgent/Logs',
      { useragentguid, lines: 200 },
      { headers: { 'x-api-key': 'YOUR_API_KEY', 'Content-Type': 'application/json' } }
    );

    const fresh = data.events.filter(e => Date.parse(e.ts) > lastTs);
    if (fresh.length === 0) return;

    onEvents(fresh);
    lastTs = Date.parse(fresh[0].ts);
  }, 30_000);
}
```

To show a Scheduled Task or another background run while it happens, follow the agent's [run stream](/docs/agent-websocket#following-an-agents-background-runs) and read `Logs` again when `agent_run_end` arrives.

### Daily download for off-band analysis

```bash
# 1) discover available dates
curl -X POST "https://api.wiro.ai/v1/UserAgent/LogsList" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "useragentguid": "f8e7d6c5-b4a3-2190-fedc-ba0987654321" }'

# 2) download a specific date's full file
curl -X POST "https://api.wiro.ai/v1/UserAgent/LogsFile" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "useragentguid": "f8e7d6c5-b4a3-2190-fedc-ba0987654321", "date": "2026-05-02" }' \
  > logs-2026-05-02.json
```

### Filtering server-side by `kind`

The endpoints don't support server-side filtering, so apply filters client-side:

```python
import requests

resp = requests.post(
    "https://api.wiro.ai/v1/UserAgent/LogsFile",
    headers={"x-api-key": "YOUR_API_KEY", "Content-Type": "application/json"},
    json={"useragentguid": "f8e7d6c5-b4a3-2190-fedc-ba0987654321", "date": "2026-05-02"}
).json()

cron_runs = [e for e in resp["events"] if e["kind"] == "cron_finished"]
print(f"{len(cron_runs)} cron runs on 2026-05-02")
for e in cron_runs:
    summary = e.get("summary") or {}
    print(f"  {e['title']} status={summary.get('status')}")
```

### Delete a day

`LogsDelete` removes the agent's own turns and tool calls for one day without waiting for the 180-day rotation. Who did what to the agent that day stays in the log:

```bash
curl -X POST "https://api.wiro.ai/v1/UserAgent/LogsDelete" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "useragentguid": "f8e7d6c5-b4a3-2190-fedc-ba0987654321", "date": "2026-05-02" }'
```

## Errors

| Error | Code | When |
|-------|------|------|
| `useragentguid is required` | 0 | Missing required parameter |
| `date is required` | 0 | `LogsFile` / `LogsDelete` without `date` |
| `User agent not found` | 95 | Unknown guid, or the agent has been deleted |
| `You don't have access to this user agent` | 96 | The caller is neither the agent's owner nor on its team |
| `Only a team admin can perform this action on a team-owned agent.` | 97 | The caller is a plain member of the agent's team |
| `Agent is not assigned to a worker. It may not be running.` | 0 | The agent isn't running on a host (never started, stopped or being moved). Start it and retry |
| `Worker not found` | 0 | The agent's host is not available right now. Retry later |
| `Agent is temporarily unavailable. Please try again shortly.` | 0 | The agent's host did not answer (offline, network blip). Retry |
| `runstream-unavailable` | 0 | `RunStreamToken` only: following runs live is not available right now. Try again later |

`Logs`, `LogsFile` and `LogsList` answer with the three errors about the agent's host only when there are no who-did-what rows to show. `LogsDelete` needs the agent on a host every time. `RunStreamToken` needs no host: a stopped agent gets a token too.

## Retention & Rotation

| Period | What happens |
|--------|--------------|
| Day 0-6 | File is plain JSONL (`YYYY-MM-DD.jsonl`). Live tail + LogsFile read it directly. |
| Day 7-180 | File is gzipped (`YYYY-MM-DD.jsonl.gz`). Reads are transparently decompressed; size in `LogsList` reports the on-disk compressed bytes. |
| Day 181+ | File is deleted by the agent's daily maintenance. `LogsList` no longer surfaces the date. |

When a [Data Retention rule](/docs/agent-overview#how-long-chats-are-kept) keeps the log for fewer days, a day's file goes once it is that old. Who-did-what rows are kept for the same 180 days, whatever the rule says.

> **Persistence is per-agent.** If Wiro re-allocates the agent's runtime (rare; happens during platform maintenance), the activity history starts fresh from that point. For long-term audit trails, schedule a daily `LogsFile` download to your own storage.

## What's Next

- [Agent Transactions](/docs/agent-transactions): What the same useragent cost, in dollars: AI usage, model runs, plan payments and funds added
- [Agent Messaging](/docs/agent-messaging): User-facing message exchanges (with full prompts and responses)
- [Agent WebSocket](/docs/agent-websocket#following-an-agents-background-runs): Follow the agent's Scheduled Tasks, background runs and model runs live
- [Agent Overview](/docs/agent-overview): Full agent endpoint catalog
