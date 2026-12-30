# Spend Limits

Cap what a personal account or a team can spend in a month or a day: the whole wallet, one team member, a department of a team, one API key, a surface such as the LLM gateway, or one agent.

## How Spend Limits Work

A spend limit caps what a wallet can spend in a month or a day. Limits work the same way for a personal account's wallet and for a team's wallet. The limits of the workspace a call runs in apply: a team project's API key runs in its team, a personal project's key in your personal account, and the dashboard in the workspace you have selected.

Manage limits in the dashboard under [Controls > Spend Limits](https://wiro.ai/panel/controls/spend-limits), for your personal account or for the team workspace you have selected, or with the `/SpendLimit` endpoints below. Team and member limits set before this system were moved into it as monthly limits of the same amount.

### What a Limit Caps

Each limit caps one scope of the wallet's spending:

| Scope | `target` | What it caps |
|-------|----------|--------------|
| `account` | None | The whole wallet. In a team, the whole team's spending |
| `member` | The member's `useruuid` from `/Team/Member/List` | One team member's spending in the team (team wallets only). A member's spending includes their dashboard runs in the team workspace and every run made with the API key of a team project they created |
| `group` | The department's `guid`, its limit's own. Leave it out to make a new department | A department: some of a team's members, under a name, who share one monthly amount (team wallets only). See [Departments](#departments) |
| `project` | The project's `id` from `/Project/List` | One API key: what is spent with that project's key |
| `surface` | `web`, `api`, `mcp`, `llm-gateway`, `extension`, `apps`, `agent`, `studio`, `workflow-agent` or `workflow` | One way in (see Surfaces below) |
| `agent` | The agent's `guid` (its `useragentguid`) | One deployed agent: all of its AI usage, both what its plan includes and what the balance pays, and its own model runs. Its plan payments count toward the wallet's other limits, not this one |

A `project` limit covers everything its key starts, its saved-workflow runs included, while a `surface` limit does not follow the key: the key's saved-workflow runs count as the `workflow` surface, not the `api` surface.

### Departments

A department is a spend limit with a name and people: some of a team's members share one monthly amount. To make one, send [`/SpendLimit/Set`](#spend-limit-set) the `scope` `group` with a `name`, its `members` and the amount.

- It has spent what its members have spent in the team this month, each of them counted as a `member` limit counts one person. Someone who joins brings along what they spent earlier in the month, and someone who leaves takes theirs out of it.
- Once it is used up, new work of each of its members is refused. The rest of the team goes on.
- A person can be in more than one department and can have a member limit too. Each of those limits applies to their work.
- An agent's AI usage belongs to no member, so it counts toward no department. The payment for an agent's plan counts toward the departments of the member who bought it.
- Only active members of the team can join. Someone who has left the team stays in the department, with a `null` `label`, until you send `members` without them.
- A team can have up to 100 departments with up to 1,000 people each, and no two with the same name.

### Surfaces

| Surface | Label | Covers |
|---------|-------|--------|
| `web` | the dashboard | The Wiro dashboard, and calls with a signed-in user's Bearer token |
| `api` | the API | Calls with an API key, including [`/sync`](/docs/run-a-model#run-sync), and the [Wiro MCP package](/docs/mcp-self-hosted) you run yourself, before 2.0.0 |
| `mcp` | MCP | The hosted [Wiro MCP server](/docs/wiro-mcp-server) at `mcp.wiro.ai`, and the Wiro MCP package you run yourself, 2.0.0 and later (see [Surfaces](/docs/tasks#task-surfaces)) |
| `llm-gateway` | the LLM gateway | The OpenAI and Anthropic compatible [LLM gateway](/docs/completions-api) at `llm.wiro.ai` |
| `extension` | the browser extensions | Only the Wiro browser extensions |
| `apps` | Wiro's apps | Wiro's own apps, such as Wiro Translate |
| `agent` | agents | Your deployed agents: their plan payments, the AI usage their balance pays and the models they run |
| `studio` | Studio | [Studio](/docs/studio): the messages you send it and the models it runs for you |
| `workflow-agent` | the Workflow Agent | The [Workflow Agent](/docs/workflow-agent): the messages you send it |
| `workflow` | workflows | [Workflow](/docs/workflows) runs and resumes, and every step they run |

When work fits more than one surface, the first match in this order decides: who does it (Studio, the Workflow Agent or a deployed agent), what it is (a workflow run or resume and the steps it runs, unless one of your deployed agents sends it), which client sends it (the LLM gateway, a browser extension, one of Wiro's own apps or MCP), and last which credential it uses (an API key, else a signed-in session). So a message to Studio sent with an API key counts on `studio`, and a workflow run started with an API key or through MCP on `workflow`. Each task records the surface it counted on: see [Surfaces](/docs/tasks#task-surfaces). Refusal messages and `/SpendLimit/Usage` name a surface by its label.

Studio, the Workflow Agent and workflows used to have no surface of their own. Studio and Workflow Agent work counted on `web`, or on `api` when it was sent with an API key, and a workflow run counted on the surface that started it. Limits that were already set were not changed, so a limit on `web` or `api` no longer covers this work: to cap it by surface, set a limit on `studio`, `workflow-agent` or `workflow`.

### Periods and Amounts

A limit's `period` is `month` (the default), which resets on the 1st of each month at 00:00 UTC, or `day`, which resets every day at 00:00 UTC. A scope and target can have one monthly limit and one daily limit. A department has a monthly limit only.

`amountusd` is the limit in USD, rounded to cents. Once rounded, it must be at least `0.01`. A limit counts everything spent in its current period, also what was spent before the limit was added, so a new limit below that amount is used up at once.

### What Counts

Every charge to the wallet for usage counts: model runs, workflow runs, realtime sessions, Studio, the Workflow Agent, agent plans and upgrades, and the AI usage of an agent that the balance pays. Deposits are not spending.

The models Studio runs for you are checked and counted like the runs you start yourself: against the account's or the team's limits, in a team your member limit and your departments' limits, the limit of the turn's project (the API key you sent the message with, or the workspace's [Studio project](/docs/studio#costs) for a message sent from wiro.ai) and the limit of the `studio` surface. What the chat of Studio and the Workflow Agent costs counts toward your limits too, on the `studio` and `workflow-agent` surfaces.

An agent's AI usage counts in two ways. What its plan's included usage covers counts only toward the agent's own limit: the plan payment already counted toward the wallet's limits. What the balance pays once the included usage is used up counts toward the agent's own limit, the account's or the team's limit and the limit of the `agent` surface. Member, department and API key limits don't apply to an agent's AI usage. The models an agent runs count like any other model run, and toward the agent's own limit too.

### When Limits Are Checked

Limits are checked before work starts:

- Model runs, workflow runs and workflow resumes, and each step of a workflow run before the step starts
- Studio and Workflow Agent messages, and the models Studio runs for you
- An agent deploy, upgrade or renewal that a person starts
- Messages to an agent, against that agent's own limit and, once its plan's included usage is used up, against the account's or the team's limit and the limit of the `agent` surface

When the price of the work is known before it starts, as for fixed-price models, workflow runs and agent plans, the work is refused if spending so far, plus what work in progress holds, plus that price would go over the limit. Otherwise it is refused once the limit has no room left.

Work that is already running finishes and is charged, with two exceptions. A realtime session ends after the turn that uses up a limit, the same way it ends when the balance runs out: its WebSocket clients get a `task_session_stopped` event with `reason` `spend_limit`, code `93` and the refusal `/Run` would give (see [Realtime Voice](/docs/realtime-voice-conversation#realtime-end-session)). An agent's voice call is a realtime session too and ends the same way: a web voice call then gets `session_end` with `reason` `spend_limit` (see [Web Voice in Your App](/docs/agent-chat-integration#server-browser-frames)), and a caller on the phone hears a short notice before the call ends. An agent pauses at its next model call when a limit that covers it is used up, even in the middle of a reply (see below).

Every agent plan payment, a deploy, a move to a higher plan or a renewal, counts toward the account's or the team's limit and the limit of the `agent` surface, whichever way it was made, and in a team toward the limits of the member who bought the plan and of their departments. A payment made with an API key also counts toward that key's limit. A plan payment never counts toward the agent's own limit. Automatic renewals of agent plans, every 30 days whether or not the agent is running, count the same way, with no API key, and are never refused by a limit.

### Work in Progress

A run that starts holds its expected price against every limit that covers it, until it is charged or ends. Runs on one wallet are checked one at a time, and each check counts what the runs let in before it hold. How far runs started at the same time can go past a limit depends on how much of their price is known before they start (see [Pricing](/docs/pricing) for the billing methods):

| How the run is billed | What it holds when it starts | Runs started at the same time |
|-------|-------|-------|
| Per Run or Per Prompt Character | Its full price | Can't go past the limit together: a run whose price doesn't fit in what is left is refused |
| Per Output File | The price of the files it asks for, with what its input images add. Where the model decides how many files it makes, the price of one | Can't go past the limit together, except where the model decides how many files it makes: those runs can pass it by what their further files cost |
| Per Output Megapixel | The price of the size it asks for, with each input image you upload at its own size and each one sent as a link counted as one megapixel. Where an input image sets the size, the price of one megapixel | Can go past the limit by what larger input images sent as links cost, or a larger output that takes its size from an input image |
| Per Second of Input Audio or Per Second of Input Video | The price of the length of the files you upload. With a file sent as a link, about what runs of that model cost | Can't go past the limit together when every file is uploaded. Runs with a file sent as a link start while the limit has room, and each can cost more than it holds |
| Per Second of Output Video or Set When the Run Ends | What its settings come to, where the model has a way to count that. Otherwise about what runs of that model cost | A run is refused when the least its settings can cost doesn't fit in what is left. Each can cost more than it holds |
| Per Second of Run Time, Per Input and Output Token, Per Conversation Turn, a run that matches none of the model's `dynamicprice` options, and a model with no `dynamicprice` (see [Fallback Pricing](/docs/pricing#pricing-fallback)) | About what runs of that model cost, once it has had enough of them | They start while the limit has room. What they hold leaves less room for the runs after them, but no run is refused on that estimate, and each can cost more than it |

A workflow run is checked when it starts against the price of the steps whose price is known in advance, and holds nothing itself. Each step is then checked again, and holds its price, when it fires, the same way as a run of its model.

Refusal messages show what is held, and so does `heldusd` on the limits of `/SpendLimit/List` and in `/SpendLimit/Usage`.

### When a Limit Is Reached

New work the limit covers is refused with HTTP `200`, `result: false` and error code `93`. The message names the limit and says when it resets:

```json
{
  "result": false,
  "errors": [
    {
      "code": 93,
      "message": "This API key's monthly spend limit is reached ($50.20 of $50.00). It resets on December 1, 2026 at 00:00 UTC."
    }
  ]
}
```

When the price of the work is known before it starts, the message says what is left instead, for example `This team's monthly spend limit has $3.10 left of $500.00, and this run costs $4.00. It resets on December 1, 2026 at 00:00 UTC.` A daily limit says `daily` instead of `monthly`, and its message ends with `It resets at 00:00 UTC.` When work in progress holds part of the limit, the message also says how much.

| Limit | The message starts with |
|-------|-------------------------|
| A personal account's `account` limit | `Your monthly spend limit` |
| A team's `account` limit | `This team's monthly spend limit` |
| `member` | `Your monthly spend limit in this team` |
| `group` | `Your department's monthly spend limit` and the department's name in brackets, for example `Your department's monthly spend limit (Design)` |
| `project` | `This API key's monthly spend limit` |
| `surface` | `The monthly spend limit for` and the surface's label, for example `The monthly spend limit for the LLM gateway` or `The monthly spend limit for the Workflow Agent` |
| `agent` | `This agent's monthly spend limit` |

Nothing runs and nothing is charged. Retrying does not help until the limit resets or someone who manages it raises it. Through the [LLM gateway](/docs/completions-api#gateway-errors) the refusal is an HTTP `402` error with code `spend_limit_reached`, and the [MCP server](/docs/wiro-mcp-server) returns it as a tool error.

When a limit that covers an agent is used up, the agent pauses: its own limit at any time, and the account's or the team's limit or the `agent` surface's limit once its plan's included usage is used up. While included usage is left, those wallet limits don't stop it. A turn that is running stops at its next model call (see [Failed turns](/docs/agent-messaging#failed-turns)), new messages to the agent are refused, and its Scheduled Tasks are paused rather than failed. Its [`usage`](/docs/agent-overview#usage-object) on `UserAgent/Detail`, `MyAgents` and `PinnedAgents` reads `paused: true` with `pausedreason: "spendlimit"`. In Telegram, Slack and Discord it tells people so in a plain sentence, with the time the limit resets when that is known. Once the limit resets, is raised or is removed, the agent answers again and each Scheduled Task runs at its next scheduled time, with no restart.

### Alert Emails

A limit sends an alert email when spending reaches its `alertpct`: 50, 80 (the default) or 90 percent of the limit, or `null` for no alert email. It sends a used-up email when the limit is reached. Each email goes out once per limit and period, and changing the limit re-arms both for the current period. So does changing who is in a department; giving it a new name does not. The emails link to the Spend Limits page of the workspace the limit belongs to.

A personal account's limits email the account. A team's limits email the team's admins and the organization owner, and also the member a member limit is for, the person who created the API key a key limit is for, and the owner of the agent an agent limit is for. A department's limit emails the team's admins and the organization owner, not the department's members.

### Who Can Change Limits

- **Personal account**: its owner
- **Team**: a team admin or the organization owner. The person who created the team is one of its admins

Every team member can read the team's limits and spending with `/SpendLimit/List` and `/SpendLimit/Usage`. Where another member's spending went, and the whole team's spending by model, take a team admin or the organization owner (see [`/SpendLimit/Usage`](#spend-limit-usage)). A member who is not an admin can't change any limit: not their own member limit or their department's, and not the limits of the API keys they created or the agents they deployed. A deployed agent's own calls to the `/SpendLimit` endpoints are refused with HTTP `403`, reads included. A Run Access key can read limits and spending but can't change any limit, in a personal account too, and a Read Access key can't call the `/SpendLimit` endpoints (see [Key Access](/docs/projects#key-access)).

### Changing Limits With the API

`/SpendLimit/Set`, `/SpendLimit/Remove` and `/SpendLimit/Preview` work in the dashboard, with a signed-in user's Bearer token and with a Full Access API key:

- **With an API key**, the key's project needs Full Access (see [Key Access](/docs/projects#key-access)), and the call acts as the person who created the key's project, in that project's workspace: the creator's personal account for a personal project, the team for a team project. The key follows its creator's current role: while the creator is a team member who is not an admin, the key can read limits but not change them. A Run Access or Read Access key gets HTTP `403` from these three endpoints, in a personal account too; a Run Access key can still read limits with `/SpendLimit/List` and `/SpendLimit/Usage`.
- **With a Bearer token**, the call acts as you, in your personal account. To work in a team, send the team's guid in the `x-team-guid` header. A call whose `x-team-guid` names a team you are not a member of, and whose organization you don't own, is refused with `You are not a member of this team.` Calls with an API key ignore this header.

`/SpendLimit/List` and `/SpendLimit/Preview` return the `workspace` they work in, so you can check where a change lands before you make it. Changes made with API keys are limited to 60 per workspace in any hour, counting spend limits and Model Access, Data Retention, PII Protection and Data Storage rules together. Preview does not count. Each change is recorded with who made it and how.

## Client and Project Codes

A team can mark each piece of work with the client or project it is for, and see what each of them cost. The team's admins and its organization owner keep the list of codes, such as `ACME-2026`, on the [Controls > Spend Limits](https://wiro.ai/panel/controls/spend-limits) page or with `codes` on [`/Team/Update`](/docs/organizations-billing#team-update). A personal account has no codes.

A call that starts paid work names its code in the `x-wiro-code` header:

```bash
curl -X POST "https://api.wiro.ai/v1/Run/google/nano-banana-pro" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "x-wiro-code: ACME-2026" \
  -H "Content-Type: application/json" \
  -d '{ "prompt": "Square banner for a bakery weekend sale" }'
```

| Call | What counts on the code |
|------|------|
| [`/Run`](/docs/run-a-model) and its [`/sync`](/docs/run-a-model#run-sync) form | The run |
| [`/Workflow/Run`](/docs/workflows#post-workflowrun) | Every step of the run, also after a resume |
| [`/UserAgent/Message/Send`](/docs/agent-messaging#post-useragentmessagesend) | The turn's AI usage and the model runs the agent starts for it. The code is one of the agent's team |
| [`/Studio/Message/Send`](/docs/studio#post-studiomessagesend) and `SendForm` | The turn and the models Studio runs for it |
| [`/StudioWorkflow/Message/Send`](/docs/workflow-agent#post-studioworkflowmessagesend) and `SendForm` | The turn |

- Capitals make no difference in the header, and answers spell a code as the list does.
- A code the list doesn't have is refused with error code `90`, and so is any code in a workspace that has none: `ACME-2027 is not one of your team's client or project codes.` Nothing starts and nothing is charged.
- Work started without the header has no code. A team can ask people for one each time they start work in the dashboard (`required`); calls with an API key are never refused for having none.
- Scheduled Tasks, voice calls, and calls through the LLM gateway or the MCP server have no code.
- What was spent on a code stays when the code is taken off the list.

A task returns its code as `code` in [Task/Detail](/docs/tasks#task-detail), [Task/List](/docs/tasks#task-list) and the [webhook](/docs/model-parameters#callback-url), and a message in its `metadata.code`. To offer the list in your own app, call `/Wallet/List` with `{ "uuid": "me" }`: `workspace.settings.codes` in the answer holds `list` and `required`. What each code cost comes from [`/SpendLimit/Codes`](#spend-limit-codes).

## **POST** /SpendLimit/List

Returns the spend limits of the call's workspace, each with what has been spent in its current period, and how the call itself counts. A team project's API key reads its team, a personal project's key your personal account, and the dashboard the workspace you have selected (see [Changing Limits With the API](#changing-limits-with-the-api)). Any team member can call it, and it works with a Full Access or Run Access API key. Send an empty body: `{}`.

```json
// Response
{
  "result": true,
  "errors": [],
  "workspace": {
    "type": "team",
    "teamguid": "0d9aade4-d31b-4b97-88f3-a90482f080ea",
    "canmanage": false
  },
  "caller": {
    "surface": "api",
    "projectid": "48211",
    "keyaccess": "full"
  },
  "limits": [
    {
      "guid": "e93fc393-aedd-4828-a6be-fbc2853d3202",
      "scope": "account",
      "target": "",
      "targetlabel": null,
      "period": "month",
      "amountusd": 500,
      "alertpct": 90,
      "periodstart": 1793491200,
      "resetsat": 1796083200,
      "createdat": 1793805600,
      "updatedat": 1793805600,
      "updatedby": { "useruuid": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f", "label": "the organization owner" },
      "spentusd": 248.7,
      "heldusd": 3.5
    },
    {
      "guid": "f4134ddb-e837-44a9-9b36-0af44241f3ef",
      "scope": "member",
      "target": "3f5a9c20-6d41-4b8e-a1c7-5e9d0f2b4c61",
      "targetlabel": "Jane Doe",
      "period": "month",
      "amountusd": 150,
      "alertpct": 80,
      "periodstart": 1793491200,
      "resetsat": 1796083200,
      "createdat": 1793805600,
      "updatedat": 1793805600,
      "updatedby": null,
      "spentusd": 120.5
    },
    {
      "guid": "8c1f7d52-0b3e-4f6a-9d27-41e6a5c08b93",
      "scope": "group",
      "target": "8c1f7d52-0b3e-4f6a-9d27-41e6a5c08b93",
      "targetlabel": "Design",
      "members": [
        { "useruuid": "3f5a9c20-6d41-4b8e-a1c7-5e9d0f2b4c61", "label": "Jane Doe", "spentusd": 120.5 },
        { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe", "spentusd": 108.2 }
      ],
      "period": "month",
      "amountusd": 300,
      "alertpct": 80,
      "periodstart": 1793491200,
      "resetsat": 1796083200,
      "createdat": 1794474300,
      "updatedat": 1794474300,
      "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" },
      "spentusd": 228.7,
      "heldusd": 3.5
    },
    {
      "guid": "15be7fb3-c602-4ff1-a3f1-3afaa3996974",
      "scope": "project",
      "target": "48211",
      "targetlabel": "Production",
      "period": "month",
      "amountusd": 100,
      "alertpct": 80,
      "periodstart": 1793491200,
      "resetsat": 1796083200,
      "createdat": 1794474300,
      "updatedat": 1794474300,
      "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" },
      "spentusd": 88.2
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `workspace.type` | `team` or `personal` |
| `workspace.teamguid` | The team's guid, or `null` for a personal account |
| `workspace.canmanage` | Whether the caller can change limits in this workspace: `true` for a personal account's owner, a team admin and the organization owner, also with the Full Access API key of a project they created; `false` for other team members and their keys, and for a Run Access key |
| `caller.surface` | The surface this call counts on, such as `api` for a call with an API key (see [Surfaces](#how-spend-limits-work)) |
| `caller.projectid` | The project id of the API key the call used, or `null` without a key |
| `caller.keyaccess` | The [Key Access](/docs/projects#key-access) of the API key the call used: `full` or `run`; `null` for a signed-in call without a key |
| `limits[].guid` | The limit's guid, for `/SpendLimit/Remove` |
| `limits[].scope` | `account`, `member`, `group`, `project`, `surface` or `agent` |
| `limits[].target` | The member's `useruuid`, the department's guid (its limit's own), the project id, the surface or the agent's guid; `""` for `account` |
| `limits[].targetlabel` | The member's name, the department's name, the project's name, the agent's title or the surface's label; `null` for `account` |
| `limits[].members` | Only on a department: its people, each with `useruuid`, `label` (their name, or `null` once they have left the team) and `spentusd`, what they have spent in the current period |
| `limits[].period` | `month` or `day` |
| `limits[].amountusd` | The limit in USD |
| `limits[].alertpct` | `50`, `80` or `90`, or `null` for no alert email |
| `limits[].periodstart` | Start of the current period, in Unix seconds |
| `limits[].resetsat` | When the current period ends and the limit resets, in Unix seconds |
| `limits[].createdat`, `limits[].updatedat` | When the limit was added and last changed, in Unix seconds |
| `limits[].updatedby` | Who changed the limit last: `useruuid` and `label`, the person's name, or their email when they have no name. In a team, the owner of its organization who is not a member of the team is labeled `the organization owner`, and someone who has left the team has a `null` label. A change made with an API key names the person who created the key's project. `updatedby` is `null` when Wiro changed the limit last, as for the team and member limits moved into this system |
| `limits[].spentusd` | What has been spent in the current period, in USD |
| `limits[].heldusd` | When work in progress holds part of the limit: how much it holds, in USD (see [Work in Progress](#work-in-progress)) |

## **POST** /SpendLimit/Set

Adds a spend limit to the call's workspace, or changes the existing limit with the same `scope`, `target` and `period`. For a department, `target` names the one to change, and a call without it makes a new one. Changing a limit re-arms its emails for the current period. Only the people who can change limits can call it (see [Who Can Change Limits](#who-can-change-limits)), in the dashboard, with a Bearer token or with a Full Access API key. To check a change first, send the same body to [`/SpendLimit/Preview`](#spend-limit-preview).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `scope` | string | Yes | `"account"`, `"member"`, `"group"`, `"project"`, `"surface"` or `"agent"`. See [Spend Limits](#how-spend-limits-work) |
| `target` | string | For every scope but `account` and `group` | The member's `useruuid`, the project's `id`, the surface (`web`, `api`, `mcp`, `llm-gateway`, `extension`, `apps`, `agent`, `studio`, `workflow-agent` or `workflow`) or the agent's guid; for `group`, the guid of the department to change. Leave it out for `account`, and to make a new department |
| `period` | string | No | `"month"` or `"day"`. Default: `"month"`, the only one for `group` |
| `amountusd` | number | Yes | The limit in USD, rounded to cents. Once rounded, it must be at least `0.01` |
| `alertpct` | number | No | When the alert email goes out: `50`, `80` or `90` percent of the limit, or `null` for no alert email. Default: `80` |
| `name` | string | To make a department | Only for `group`: the department's name, up to 60 characters. Left out of a change, the name stays |
| `members` | array | To make a department | Only for `group`: the `useruuid` of each of its people. The list replaces the one before, so send everyone who stays. Left out of a change, the members stay |

### Examples

**Cap the whole wallet at $500 a month, with the alert at 90%:**

```json
{
  "scope": "account",
  "amountusd": 500,
  "alertpct": 90
}
```

**Cap one API key at $100 a month:**

```json
{
  "scope": "project",
  "target": "48211",
  "period": "month",
  "amountusd": 100
}
```

**Cap the LLM gateway at $25 a day, with no alert email:**

```json
{
  "scope": "surface",
  "target": "llm-gateway",
  "period": "day",
  "amountusd": 25,
  "alertpct": null
}
```

**Give two members of the team $300 a month to share, as the department Design:**

```json
{
  "scope": "group",
  "name": "Design",
  "members": [
    "3f5a9c20-6d41-4b8e-a1c7-5e9d0f2b4c61",
    "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d"
  ],
  "amountusd": 300
}
```

**Take one of them out again, and keep the name and the amount:**

```json
{
  "scope": "group",
  "target": "8c1f7d52-0b3e-4f6a-9d27-41e6a5c08b93",
  "members": ["3f5a9c20-6d41-4b8e-a1c7-5e9d0f2b4c61"],
  "amountusd": 300
}
```

`limit` is the limit as saved, shaped like a row of `/SpendLimit/List`:

```json
// Response
{
  "result": true,
  "errors": [],
  "limit": {
    "guid": "15be7fb3-c602-4ff1-a3f1-3afaa3996974",
    "scope": "project",
    "target": "48211",
    "targetlabel": "Production",
    "period": "month",
    "amountusd": 100,
    "alertpct": 80,
    "periodstart": 1793491200,
    "resetsat": 1796083200,
    "createdat": 1794474300,
    "updatedat": 1794474300,
    "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" },
    "spentusd": 61.4
  }
}
```

### Errors

| Error | Cause |
|-------|-------|
| `scope must be one of account, member, project, surface, agent, group.` | `scope` is missing or not one of the six scopes |
| `Member limits exist only in a team workspace.` | A `member` limit in a personal account |
| `Departments exist only in a team workspace.` | A `group` limit in a personal account |
| `target is required for this scope.` | No `target` for a `member`, `project`, `surface` or `agent` limit |
| `A surface is one of web, api, mcp, llm-gateway, extension, apps, agent, studio, workflow-agent, workflow.` | A `surface` limit with another `target` |
| `target must be a project id.` | A `project` limit whose `target` is not a project id |
| `target must be a department's guid.` | A `group` limit whose `target` is not a guid |
| `period must be month or day.` | Another `period` |
| `A department's limit is by the month.` | A `group` limit with `period` `day` |
| `amountusd must be a positive number.` | `amountusd` is missing, zero or negative |
| `amountusd is too large.` | `amountusd` is over 10,000,000 |
| `amountusd must be at least 0.01.` | `amountusd` is above zero but rounds to less than one cent |
| `alertpct must be 50, 80 or 90, or null for no alert.` | Another `alertpct` |
| `name is required for a department.` | A new department has no `name`, or `name` is empty |
| `name can have at most 60 characters.` | A longer `name` |
| `members is required for a department.` | A new department has no `members` |
| `members must be a list of people's uuids.` | `members` is not a list of uuids |
| `A department needs at least one member.` | `members` is an empty list |
| `A department can have at most 1000 members.` | `members` names more than 1,000 people |
| `You are not a member of this team.` | With a Bearer token, `x-team-guid` names a team you are not a member of, and whose organization you don't own |
| `Only a team admin or the organization owner can change this limit.` | In a team, a signed-in caller is not a team admin or the organization owner |
| `This API key acts as the person who created it, who is a member of this team. Only a team admin or the organization owner can change this limit.` | With an API key, the person who created the key's project is a team member who is not an admin |
| `This project's API key has Run access: it can find and run models and track its tasks, but it can't call /SpendLimit/Set. A signed-in owner or admin can change the project's Key Access.` | HTTP `403`. The key's project has Run Access, which reads limits but can't change them. A Read Access key gets the Read Access message (see [Key Access](/docs/projects#key-access-refusal)) |
| `That person is not an active member of this team.` | A `member` limit for someone who is not an active member of the team |
| `That department is not in this workspace.` | The `target` of a `group` limit is not a department of the team |
| `This team already has a department called Design.` | Another department of the team has this `name`, in capitals or not |
| `Only active members of this team can join a department.` | `members` adds someone who is not an active member of the team |
| `A team can have at most 100 departments.` | A new department in a team that already has 100 |
| `That API key's project is not in this workspace.` | A `project` limit for a project of another workspace |
| `That agent is not in this workspace.` | An `agent` limit for an agent of another workspace |
| `Too many changes to Controls in the last hour. Try again later.` | API keys have changed this workspace's Controls 60 times in the last hour: spend limits and the rules of Model Access, Data Retention, PII Protection and Data Storage count together |

<a id="spend-limit-preview"></a>

## **POST** /SpendLimit/Preview

Shows what `/SpendLimit/Set` would do, and changes nothing. It takes the same body as `/SpendLimit/Set` and checks it the same way, so only the people who can change limits can call it. Use it to see which workspace a change lands in, the limit as it would be saved and the limit it would replace.

### Example

**Raise the Production API key's monthly limit to $150:**

```json
{
  "scope": "project",
  "target": "48211",
  "period": "month",
  "amountusd": 150
}
```

```json
// Response
{
  "result": true,
  "errors": [],
  "preview": true,
  "workspace": {
    "type": "team",
    "teamguid": "0d9aade4-d31b-4b97-88f3-a90482f080ea",
    "canmanage": true
  },
  "limit": {
    "guid": "15be7fb3-c602-4ff1-a3f1-3afaa3996974",
    "scope": "project",
    "target": "48211",
    "targetlabel": "Production",
    "period": "month",
    "amountusd": 150,
    "alertpct": 80,
    "periodstart": 1793491200,
    "resetsat": 1796083200,
    "createdat": 1794474300,
    "updatedat": null,
    "updatedby": null,
    "spentusd": 88.2
  },
  "existing": {
    "guid": "15be7fb3-c602-4ff1-a3f1-3afaa3996974",
    "scope": "project",
    "target": "48211",
    "targetlabel": "Production",
    "period": "month",
    "amountusd": 100,
    "alertpct": 80,
    "periodstart": 1793491200,
    "resetsat": 1796083200,
    "createdat": 1794474300,
    "updatedat": 1794474300,
    "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" },
    "spentusd": 88.2
  }
}
```

| Field | Description |
|-------|-------------|
| `preview` | Always `true`: nothing was changed |
| `workspace` | The workspace the change would be made in, as in `/SpendLimit/List`: `type`, `teamguid` and `canmanage`, which is always `true` here |
| `limit` | The limit as `/SpendLimit/Set` would save it, shaped like a row of `/SpendLimit/List`, with what has been spent in its current period. Its `guid` and `createdat` are those of the limit it would replace, or `null` for a new limit, and its `updatedat` and `updatedby` are `null`. A new department's `target` is `""` |
| `existing` | The current limit with the same `scope`, `target` and `period`, which the change would replace, or `null` when there is none |

When `limit.spentusd` is already at or above the new amount, the limit is used up as soon as it is saved. The errors are those of `/SpendLimit/Set`, except that Preview does not count toward the hourly cap on changes made with API keys.

## **POST** /SpendLimit/Remove

Removes a spend limit from the call's workspace. Removing a department's limit deletes the department, and its people stay in the team. The people who can change limits can remove one, in the dashboard, with a Bearer token or with a Full Access API key.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `guid` | string | Yes | The limit's `guid` from `/SpendLimit/List` |

```json
// Response
{
  "result": true,
  "errors": []
}
```

| Error | Cause |
|-------|-------|
| `guid is required.` | No `guid` was sent |
| `Limit not found in this workspace.` | The guid is not a limit of the call's workspace, or it was already removed |
| `You are not a member of this team.` | With a Bearer token, `x-team-guid` names a team you are not a member of, and whose organization you don't own |
| `Only a team admin or the organization owner can change this limit.` | In a team, a signed-in caller is not a team admin or the organization owner |
| `This API key acts as the person who created it, who is a member of this team. Only a team admin or the organization owner can change this limit.` | With an API key, the person who created the key's project is a team member who is not an admin |
| `This project's API key has Run access: it can find and run models and track its tasks, but it can't call /SpendLimit/Remove. A signed-in owner or admin can change the project's Key Access.` | HTTP `403`. The key's project has Run Access, which reads limits but can't change them. A Read Access key gets the Read Access message (see [Key Access](/docs/projects#key-access-refusal)) |
| `Too many changes to Controls in the last hour. Try again later.` | API keys have changed this workspace's Controls 60 times in the last hour: spend limits and the rules of Model Access, Data Retention, PII Protection and Data Storage count together |

## **POST** /SpendLimit/Usage

Returns what the call's workspace has spent this month or today, in total and by surface, member, API key and agent, and on request where it went by model, for the whole workspace or one team member. A team project's API key reads its team, a personal project's key your personal account, and the dashboard the workspace you have selected. Any team member can call it, and it works with a Full Access or Run Access API key.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `period` | string | No | `"month"` or `"day"`. Default: `"month"` |
| `breakdown` | boolean | No | `true` adds `usage.breakdown`: where the period's spending went, by surface and by model. In a team, the whole team's needs a team admin or the organization owner: anyone else gets `breakdown: null`, and reads their own with `member` |
| `member` | string | No | A team member's uuid: `usage.breakdown` is that member's (`breakdown` is then not needed). A member can read their own; another member's needs a team admin or the organization owner. On a personal account, only your own uuid, which means the whole account |

```json
// Response
{
  "result": true,
  "errors": [],
  "usage": {
    "period": "month",
    "periodstart": 1793491200,
    "resetsat": 1796083200,
    "totalusd": 248.7,
    "heldusd": 3.5,
    "surfaces": [
      { "surface": "web", "label": "the dashboard", "spentusd": 21.4 },
      { "surface": "api", "label": "the API", "spentusd": 168.2, "heldusd": 3.5 },
      { "surface": "mcp", "label": "MCP", "spentusd": 12.5 },
      { "surface": "llm-gateway", "label": "the LLM gateway", "spentusd": 7.9 },
      { "surface": "extension", "label": "the browser extensions", "spentusd": 0 },
      { "surface": "apps", "label": "Wiro's apps", "spentusd": 0 },
      { "surface": "agent", "label": "agents", "spentusd": 20 },
      { "surface": "studio", "label": "Studio", "spentusd": 14.5 },
      { "surface": "workflow-agent", "label": "the Workflow Agent", "spentusd": 0.8 },
      { "surface": "workflow", "label": "workflows", "spentusd": 3.4 }
    ],
    "members": [
      { "useruuid": "3f5a9c20-6d41-4b8e-a1c7-5e9d0f2b4c61", "label": "Jane Doe", "spentusd": 120.5 },
      { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe", "spentusd": 108.2, "heldusd": 3.5 }
    ],
    "projects": [
      { "projectid": "48211", "label": "Production", "spentusd": 88.2 },
      { "projectid": "48377", "label": "Staging", "spentusd": 80, "heldusd": 3.5 }
    ],
    "agents": [
      { "useragentguid": "6e4bbd6f-6b73-4421-adae-e9599ba2e317", "label": "Support Agent", "spentusd": 20 }
    ]
  }
}
```

| Field | Description |
|-------|-------------|
| `usage.period` | `month` or `day` |
| `usage.periodstart`, `usage.resetsat` | Start and end of the period, in Unix seconds |
| `usage.totalusd` | What the wallet has spent in the period, in USD |
| `usage.heldusd` | What work in progress holds, in USD. Present only when it holds something (see [Work in Progress](#work-in-progress)) |
| `usage.surfaces` | One row per surface, always all ten in the order `web`, `api`, `mcp`, `llm-gateway`, `extension`, `apps`, `agent`, `studio`, `workflow-agent`, `workflow`, with its label |
| `usage.members` | Spending per team member, with the member's name as `label`. Empty for a personal account |
| `usage.projects` | Spending per API key, with the project's name as `label` |
| `usage.agents` | Spending per deployed agent, with the agent's title as `label` |
| `heldusd` in a row of `usage.surfaces`, `usage.members`, `usage.projects` or `usage.agents` | What work in progress holds for that row, present only when it holds something. A member, API key or agent whose only spending so far is held work is listed with `spentusd` `0` |

### Where the Spending Went

With `breakdown: true` the answer also says where the period's spending went, by surface and by model, and with `member` where one team member's went. A member reads their own. Another member's, and the whole team's, take a team admin or the organization owner: in a team of two, the team's by model would show the other member's. The breakdown can be up to five minutes old, so it can trail the totals by that much.

```json
// Request: where one member's spending went this month
{ "period": "month", "member": "3f5a9c20-6d41-4b8e-a1c7-5e9d0f2b4c61" }
```

```json
// Response: usage.breakdown, beside the fields above
{
  "useruuid": "3f5a9c20-6d41-4b8e-a1c7-5e9d0f2b4c61",
  "label": "Jane Doe",
  "spentusd": 120.5,
  "surfaces": [
    { "surface": "api", "label": "the API", "spentusd": 96.1 },
    { "surface": "agent", "label": "agents", "spentusd": 20 },
    { "surface": "web", "label": "the dashboard", "spentusd": 4.4 }
  ],
  "models": [
    {
      "modelid": "1681",
      "title": "GPT-5.2 AI Model",
      "slugowner": "openai",
      "slugproject": "gpt-5.2",
      "cleanslugowner": "openai",
      "cleanslugproject": "gpt-5-2",
      "spentusd": 61.3
    },
    {
      "modelid": "1562",
      "title": "Nano Banana API: Create Mobile & Web Apps with Nano Banana",
      "slugowner": "google",
      "slugproject": "nano-banana",
      "cleanslugowner": "google",
      "cleanslugproject": "nano-banana",
      "spentusd": 39.2
    }
  ],
  "nomodelusd": 20,
  "restusd": 0
}
```

| Field | Description |
|-------|-------------|
| `usage.breakdown` | Present when `breakdown` or `member` is sent. `null` when a team member who is not a team admin or the organization owner asks for the whole team's |
| `usage.breakdown.useruuid`, `usage.breakdown.label` | The member and their name; both `null` for the whole workspace. `label` is also `null` for someone no longer in the team |
| `usage.breakdown.spentusd` | What was spent in the period, in USD. What work in progress holds is not in the breakdown |
| `usage.breakdown.surfaces` | The surfaces that spent something, biggest first, with their label |
| `usage.breakdown.models` | The models that spent something, biggest first: the first 50, with the model's id, title and slugs. The names are `null` when they could not be read |
| `usage.breakdown.nomodelusd` | What was spent on no model, such as agent plans |
| `usage.breakdown.restusd` | What the models after the first 50 spent |

| Error | When |
|-------|------|
| `member must be a person's uuid.` | `member` is not a uuid |
| `Only a team admin or the organization owner can see where another member's spending went.` | In a team, `member` names someone else and the caller is not a team admin or the organization owner |
| `A personal account has no members.` | On a personal account, `member` is not your own uuid |

An agent plan's automatic renewal counts in `totalusd`, in the `agent` row of `usage.surfaces` and, in a team, in the row of the member who bought the plan, but in no row of `usage.projects` or `usage.agents`, so those rows can add up to less than `totalusd`. An agent's row counts what its own limit counts, so it also holds the AI usage its plan covered, which is not in `totalusd`: the plan payment already is.

What a department has spent, with each of its people, is on its row in [`/SpendLimit/List`](#spend-limit-list). For other breakdowns, `/Project/UsageSummary` gives usage per project and `/Task/Stat` gives time-series task execution data. Both filter by the active workspace.

`/Project/UsageSummary` counts only charges made with one of the workspace's projects, so an agent's plan payments and AI usage are not in it. `/Wallet/TransactionList` lists all of the wallet's rows, agents' charges included; AI usage an agent's plan covered is listed there as a `USAGE (AGENT PLAN)` row that took nothing from the balance (see [Wallet Billing Flow](/docs/organizations-api-access#billing-flow)). `/Project/UsageSummary` and `/Wallet/TransactionList` take an optional `surface` (`web`, `api`, `mcp`, `llm-gateway`, `extension`, `apps`, `agent`, `studio`, `workflow-agent` or `workflow`; see [Surfaces](/docs/tasks#task-surfaces)) to show only what one surface charged. `/Wallet/TransactionList` also takes `useragentguid` to list one agent's rows. Any other `surface` is refused with `surface must be one of web, api, mcp, llm-gateway, extension, apps, agent, studio, workflow-agent, workflow.` Rows from before surfaces were recorded have no surface, so a `surface` filter leaves them out.

## **POST** /SpendLimit/Codes

Returns what the team spent on each of its [client and project codes](#codes) in a range of days, the most first: model runs, workflows, Studio, the Workflow Agent, what agents cost for messages sent with a code, and the chats in Wiro's own apps that have one. A team admin and the organization owner read the whole team's, everyone else their own by sending their uuid as `member`. Work without a code isn't in the answer, and a personal account gets an empty list.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `from` | string | No | The first day, in UTC, such as `"2026-12-01"`. Default: the first day of this month |
| `to` | string | No | The last day, included. Default: today |
| `member` | string | No | A team member's uuid: only what that person's work cost. A member can read their own; another member's needs a team admin or the organization owner |
| `daily` | boolean | No | `true` gives a row for each day, person and code, in the order of the days, up to 31 days in one answer. Default: `false` |

### Response

```json
{
  "result": true,
  "errors": [],
  "codes": [
    { "code": "ACME-2026", "name": "Acme website", "runs": 214, "spentusd": 86.42 },
    { "code": "NORTH-7", "name": "North campaign", "runs": 31, "spentusd": 9.15 }
  ],
  "next": null
}
```

| Field | Description |
|-------|-------------|
| `codes[].code`, `codes[].name` | The code and its name. `name` is `null` once the code is off the list |
| `codes[].runs` | How many model runs there were, plus the replies of Studio, the Workflow Agent and agents that used AI |
| `codes[].spentusd` | What they cost, in USD. An agent's AI usage counts here at its price, also when the agent's plan covered it |
| `codes[].day`, `codes[].useruuid`, `codes[].label` | With `daily`: the day, and the person whose work it was, with their name. `label` is `null` for someone no longer in the team |
| `next` | With `daily`: the day to send as `from` to read on, or `null` when that was all |

| Error | When |
|-------|------|
| `from and to must be days, like 2026-12-28.` | `from` or `to` is not a day |
| `to must not be before from.` | The days are the wrong way round |
| `Only a team admin or the organization owner can see what the whole team spent. Send your own uuid as member to see yours.` | A member who is not a team admin left `member` out |
| `Only a team admin or the organization owner can see where another member's spending went.` | `member` names someone else and the caller is not a team admin or the organization owner |
| `member must be a person's uuid.` | `member` is not a uuid |
