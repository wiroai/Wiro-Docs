# Data Retention

Choose how long Wiro keeps what your runs were given and what they made, and your chats with agents: for a whole account or team, one team member, one API key, a surface such as the LLM gateway, or one agent.

## How Data Retention Works

A Data Retention rule says how long Wiro keeps the content of a run after the run ends. When the time is up, Wiro deletes what the run was given and what it made: the prompt, the settings, the files and the answer. The run itself stays in your history with its model, time, status and price, so your usage and spending still add up. The same rules cover your [chats with agents, Studio and the Workflow Agent](#data-retention-chats).

Rules work the same way for a personal account's wallet and for a team's wallet. The rules of the workspace a run starts in apply: a team project's API key runs in its team, a personal project's key in your personal account, and the dashboard in the workspace you have selected.

Manage rules in the dashboard under [Controls > Data Retention](https://wiro.ai/panel/controls/data-retention), for your personal account or for the team workspace you have selected, or with the `/DataRetention` endpoints below. Without a rule nothing changes: Wiro keeps [files for 1 month](/docs/files#files-retention), the earlier turns of an [LLM session for 30 days](/docs/llm-chat-streaming#llm-session), and chats with agents, Studio and the Workflow Agent until you delete them. A rule can make these times shorter, not longer: with a rule of 90 days, files still go after 1 month.

<a id="data-retention-what"></a>

### What Goes and What Stays

**Deleted when the time is up:**

- The prompt, the settings and every other value the run was given
- The files the run was given: files sent with the run, files you uploaded with [`/File/Upload`](/docs/files), files you picked from Uploaded Files in the dashboard, and Wiro's copy of a file you gave as a link
- The run's answer, any other text it wrote, and the files it made
- The values that [PII Protection](/docs/pii-protection) kept to put back in the results
- Your [chats with agents, Studio and the Workflow Agent](#data-retention-chats), the files you gave them, and the files an agent made

**A rule does not delete:**

- The run's line in your history, with its model, time, status and price
- Files you uploaded and never used in a run
- Saved [workflows](/docs/workflows) and their files
- Training runs and the models you trained
- What you published
- Copies in a [storage of your own](/docs/data-storage#data-storage-own)

> **Your own copies stay.** Data Retention deletes files from Wiro's servers and CDN. A copy in a storage of your own stays there until you delete it. See [Data Storage](/docs/data-storage#data-storage-retention).

A file you used in a run goes from Uploaded Files too, so keep your own copy of a file you want to use again later. Deleted content can't be brought back. For a while, a technical log can still hold words of runs and messages from before you added the rule.

<a id="data-retention-when"></a>

### When It Happens

The time counts from the end of the run:

| What | When it is deleted |
|------|--------------------|
| A run whose time is `0`, right away | About half a minute after the run ended |
| A run with a [`callbackUrl`](/docs/model-parameters#callback-url) | Not before Wiro has sent the webhook |
| A file you uploaded | With the last run that used it, and at the earliest 15 minutes after that run ended, so that you can use one upload in several runs in a row |
| A run or an upload whose copy is still on its way to a [storage of your own](/docs/data-storage#data-storage-own) | When the copy is there, and an hour after its time is up at the latest |
| The steps of a [workflow](/docs/workflows) run, and the runs of one comparison on wiro.ai | All together. The time counts from the end of the whole workflow run, or of the comparison's last run, so a later step can still read what an earlier step made |
| An LLM turn that ended with [tool calls](/docs/run-a-model#run-llm-tools), and the turns before it in the conversation | Not before the turn that answers the tool calls, for an hour at most, so that your tools have time to finish |
| A message in a [chat with an agent, Studio or the Workflow Agent](#data-retention-chats) | After at least 1 day, counted from when it was sent, because an agent answers from what was said before. A shorter rule counts as 1 day there |
| The runs of your agents, of [Studio](/docs/studio) and of the [Workflow Agent](/docs/workflow-agent) | After at least 1 day too, so that they can finish their work |
| A file you gave an agent, Studio or the [Workflow Agent](/docs/workflow-agent), or a file an agent made | After at least 1 day too, counted from the last time it was used: the message it came with, or the last run that used it |

A link to a file that was opened shortly before the file was deleted can work for a few more minutes.

<a id="data-retention-scopes"></a>

### What a Rule Covers

Each rule covers one scope, the same scopes as [Model Access](/docs/model-access). A scope and target can have one rule:

| Scope | `target` | What it covers |
|-------|----------|----------------|
| `account` | None | Every run the wallet pays for, and every [chat](#data-retention-chats) with its agents, with Studio and with the Workflow Agent. In a team, every run and every one of these chats in the team |
| `member` | The member's `useruuid` from `/Team/Member/List` | One team member's runs in the team (team wallets only): their dashboard runs in the team workspace and every run made with the API key of a team project they created. The [chats](#data-retention-chats) they write in too |
| `project` | The project's `id` from `/Project/List` | One API key: the runs made with that project's key, and the [chats](#data-retention-chats) it writes in |
| `surface` | `web`, `api`, `mcp`, `llm-gateway`, `extension`, `apps`, `agent`, `studio`, `workflow-agent` or `workflow` | One way in, such as MCP or the LLM gateway (see [Surfaces](/docs/tasks#task-surfaces)). [Chats](#data-retention-chats) count on `agent`, `studio` or `workflow-agent`, whichever way they were written |
| `agent` | The agent's `guid` (its `useragentguid`) | One deployed agent: its [chats](#data-retention-chats), the models it runs through Wiro, the files you give it, the files it makes and its [activity log](#data-retention-records) |

A `project` rule covers everything its key starts, its saved-workflow runs included, while a `surface` rule does not follow the key: the key's saved-workflow runs count as the `workflow` surface, not the `api` surface.

When an API key's project or an agent moves to another workspace, its own rule is turned off, and from then on the rules of the new workspace apply. Give it a new rule there if it needs one.

<a id="data-retention-shortest"></a>

### When Several Rules Apply

A run can meet several rules of its wallet: the whole account's, the member's in a team, the API key's, the surface's and the agent's. Every rule that applies counts, and the shortest time wins:

| The rules | A run with the Production key is kept for |
|-----------|-------------------------------------------|
| Whole account: 30 days | 30 days |
| Whole account: 30 days. Production key: 5 minutes | 5 minutes |
| Whole account: 5 minutes. Production key: 30 days | 5 minutes |

So a rule can shorten what a wider rule allows, but never lengthen it. "5 minutes for everything, but keep this one project" is not possible: leave out the account's rule, and give a rule of its own to each API key whose runs should go.

<a id="data-retention-changes"></a>

### Changing a Rule

A run gets its time when it starts. When you change the rules:

- **A new rule or a shorter time** counts for the runs that start after it. To use it for your earlier runs too, send `earlier: true` with [`/DataRetention/Set`](#data-retention-set), or choose it in the dashboard before you save. Their time also counts from the end of each run, so the content of a run that ended longer ago than that is deleted soon after you save. With many earlier runs this takes a while. [`/DataRetention/Preview`](#data-retention-preview) counts these runs first. Most runs from before November 2026 don't say which surface they came from, so a rule for a `surface` leaves them alone. A rule for the `account` or a `project` covers them.
- **A longer time** counts at once, also for the runs whose content is still there.
- **Removing a rule** keeps the content of the runs that were still waiting, unless another rule covers them.
- **Chats with agents, Studio and the Workflow Agent** go by the rules there are now, whenever they were written. When you add a rule or shorten its time, what is already older goes within minutes, with or without `earlier`. A longer time and a removed rule count at once too. Messages from before January 2027 don't say which API key sent them, so a rule for a `project` leaves those alone.

A run's [`keepseconds`](#data-retention-fields) follows these changes: it shows the time that counts now, and `null` when the rule was removed and its content stays.

<a id="data-retention-providers"></a>

### Model Providers

Some models run at the company that made them, such as OpenAI or Google. That company gets your prompt and your files to run the model, and it keeps its own copy by its own rules. A Data Retention rule deletes what Wiro keeps, not the copy at the provider. [Model Region](/docs/model-region) shows which models run on Wiro's servers and which run at a provider.

<a id="data-retention-chats"></a>

### Chats With Agents, Studio and the Workflow Agent

Every rule covers these chats as it covers runs, and the shortest time wins. A rule for the whole account or team covers all of them, a rule for an agent the chats with that agent, and a rule for the surface `agent`, `studio` or `workflow-agent` the chats there. A rule for another surface, such as `api`, covers none, whichever way a message was sent.

A rule for a member or an API key covers each chat they write in, up to their last message there: the agent read all of that to answer them. In a chat that a team shares, what others wrote before that message goes too. What an agent posts by itself, such as the report of a Scheduled Task, goes by the rules for the agent, for the surface `agent` and for the whole account or team.

- **When**: a message goes once it is older than the rule says, 1 day after it was sent at the earliest. An agent answers from what was said before, so without that day it would lose track in the middle of a chat. What is past its time goes within minutes, and in a chat you still use within about an hour.
- **What goes with it**: everything before it in the chat, the answers, the runs the agent started for it, the files in it and the values that [PII Protection](/docs/pii-protection) hid in it. When no message is left, the chat leaves your list with its name.
- **What the agent forgets**: its own copy of the chat goes too, with the lines of its [activity log](/docs/agent-logs) about it. An agent that is stopped forgets them once it runs again. In a long chat it can keep a short summary of its own, which goes once that is past its time too.
- **What stays**: your newer messages, the agent's memory and the files in its own [workspace](/docs/agent-overview#disk-space). To have an agent forget something it saved in its memory, tell it so.

A chat you delete yourself goes from the agent the same way, with or without a rule.

<a id="data-retention-records"></a>

### Activity Logs and Other Records

Some rules cover more than runs and chats:

| What | Covered by a rule for | Kept for at least |
|------|-----------------------|-------------------|
| Your agents' [activity logs](/docs/agent-logs), and their chats in Telegram, Slack, Discord and other channels | The whole account or team, the `agent` surface or one agent | 1 day |
| What Wiro's own apps keep for a team: copies of its members' chats, the apps' log, requests and group chats | The whole team or the `apps` surface | 7 days |

A shorter rule counts as 1 or 7 days there. These records go by their own age: what is older than the rule's time is deleted within a day, with or without `earlier`. An activity log goes after 180 days in any case, as it does without a rule. A rule doesn't delete the [who-did-what rows](/docs/agent-logs#who-did-what-rows) of an activity log. The values that [PII Protection](/docs/pii-protection) hid in an agent's Telegram, Slack and Discord chats stay until the agent is deleted.

[`/DataRetention/Preview`](#data-retention-preview) counts the messages, chats and team records a rule would delete, before you save it.

<a id="data-retention-who"></a>

### Who Can Change Rules

- **Personal account**: its owner
- **Team**: a team admin or the organization owner. The person who created the team is one of its admins

Every team member can read the team's rules with `/DataRetention/List`. A member who is not an admin can't change any rule: not their own member rule, and not the rules of the API keys they created or the agents they deployed. A deployed agent's own calls to the `/DataRetention` endpoints are refused with HTTP `403`, reads included. A Run Access key can read rules but can't change any rule, in a personal account too, and a Read Access key can't call the `/DataRetention` endpoints (see [Key Access](/docs/projects#key-access)).

<a id="data-retention-api"></a>

### Changing Rules With the API

`/DataRetention/Set`, `/DataRetention/Remove` and `/DataRetention/Preview` work in the dashboard, with a signed-in user's Bearer token and with a Full Access API key:

- **With an API key**, the key's project needs Full Access (see [Key Access](/docs/projects#key-access)), and the call acts as the person who created the key's project, in that project's workspace: the creator's personal account for a personal project, the team for a team project. The key follows its creator's current role: while the creator is a team member who is not an admin, the key can read rules but not change them. A Run Access or Read Access key gets HTTP `403` from these three endpoints, in a personal account too; a Run Access key can still read rules with `/DataRetention/List`.
- **With a Bearer token**, the call acts as you, in your personal account. To work in a team, send the team's guid in the `x-team-guid` header. A call whose `x-team-guid` names a team you are not a member of, and whose organization you don't own, is refused with `You are not a member of this team.` Calls with an API key ignore this header.

`/DataRetention/List` returns the `workspace` it works in, so you can check where a change lands before you make it. Changes made with API keys are limited to 60 per workspace in any hour, counting spend limits and Model Access, Data Retention, PII Protection and Data Storage rules together. Preview does not count. Each change is recorded with who made it and how.

<a id="data-retention-read-in-time"></a>

## Read a Result in Time

With a short rule, read each result before it is deleted. These ways give you the whole result as soon as the run ends:

- **Webhook**: send a [`callbackUrl`](/docs/model-parameters#callback-url) with the run. Wiro sends the finished run to it and deletes nothing before that. When all [3 tries](/docs/model-parameters#callback-url) fail, the content still goes when its time is up, so choose a time that leaves you room to read it another way.
- **Wait for the run**: [`/sync`](/docs/run-a-model#run-sync) answers with the finished run, and the [LLM gateway](/docs/completions-api) answers in the same request.
- **WebSocket**: the last event of a run, [`task_postprocess_end`](/docs/websocket), carries its outputs.
- **MCP**: `run_model` and `wait_for_task` wait for the run and return its result (see [Wiro MCP Server](/docs/wiro-mcp-server)).

If you read results with [`/Task/Detail`](/docs/tasks#task-detail) instead, ask more often than the rule's time. After the content is deleted it answers with an empty result.

All of these give you links to the files a run made, not the files. Download a file as soon as you have its link. With the time `0` you have only about half a minute for that, so give the API keys whose runs make files 5 minutes or more.

<a id="data-retention-fields"></a>

## What a Run Shows

[`/Task/Detail`](/docs/tasks#task-detail), [`/Task/List`](/docs/tasks#task-list) and the `start` event of [`/sync`](/docs/run-a-model#run-sync) have two fields for this on every run:

| Field | Type | Description |
|-------|------|-------------|
| `keepseconds` | `number \| null` | How long this run's content is kept after the run ends, in seconds. `null` when no rule covers the run. It says what really happens: an agent's run under a rule of 5 minutes shows `86400`, which is 1 day |
| `erasetime` | `number \| null` | When the content was deleted, in Unix seconds. `null` while the content is still there |

A [workflow run](/docs/workflows#post-workflowrundetail), each of [its steps](/docs/workflows#post-workflowrunnodedetail) and the tasks of [`/Studio/Tasks`](/docs/studio#post-studiotasks) have the same two fields.

After the content is deleted, `parameters` is `{}`, `debugoutput` is `""` and `outputs` is `[]`. The rest of the run stays, and `/Task/Detail` answers for example:

```json
{
  "result": true,
  "errors": [],
  "total": "1",
  "tasklist": [{
    "id": "534574",
    "socketaccesstoken": "eDcCm5yyUfIvMFspTwww49OUfgXkQt",
    "parameters": {},
    "status": "task_postprocess_end",
    "pexit": "0",
    "debugoutput": "",
    "starttime": "1798502409",
    "endtime": "1798502415",
    "elapsedseconds": "6.0000",
    "totalcost": "0.003510000000",
    "modelslugowner": "wiro",
    "modelslugproject": "flux-2-dev",
    "surface": "api",
    "code": null,
    "keepseconds": 300,
    "erasetime": 1798502718,
    "outputs": []
  }]
}
```

A run whose content was deleted is not a failed run: its `status` and `pexit` stay as they were. Look at `erasetime` before you read an empty `outputs` as a failure.

<a id="data-retention-conversations"></a>

## Conversations With an LLM

Each turn of a conversation is a run with its own time: under a rule of 5 minutes, a turn is deleted 5 minutes after it ended, also while the conversation goes on. A later turn can't continue a deleted one:

| You continue with | When an earlier turn is deleted |
|-------------------|---------------------------------|
| `session_id` on [Run](/docs/llm-chat-streaming#llm-session) | The next turn runs, but the model no longer knows the deleted turns. There is no error |
| `previousTaskToken` on [Run](/docs/run-a-model#run-llm-tools) | The run is refused with code `122` |
| `previous_response_id` on [`/v1/responses`](/docs/completions-api#gateway-responses) of the LLM gateway | The request is refused with `response_not_found`. `GET /v1/responses/{response_id}` answers the same for a deleted response |
| `messages` on [`/v1/chat/completions`](/docs/completions-api#gateway-chat) and [`/v1/messages`](/docs/completions-api#gateway-anthropic) of the LLM gateway | Nothing changes: every request carries the whole conversation itself. A `session_id` there doesn't bring deleted turns back |

A turn that ended with tool calls waits for the turn that answers them, for an hour at most, and the turns before it wait with it, so a tool-call round trip works under a short rule too.

On `/v1/responses`, a response never stays longer than the response it continues, so a conversation there ends when its first response is deleted. With a time of `0`, right away, a response is not stored at all: it says `store: false`, also when the request asked for `store: true`.

To go on with a conversation under a short rule, keep its messages on your side and send them all with every turn: in `messages`, or in `input` on `/v1/responses`. Or choose a time that is longer than your conversations last.

## **POST** /DataRetention/List

Returns the Data Retention rules of the call's workspace, the times the dashboard offers, and how the call itself counts. A team project's API key reads its team, a personal project's key your personal account, and the dashboard the workspace you have selected (see [Changing Rules With the API](#data-retention-api)). Any team member can call it, and it works with a Full Access or Run Access API key. Send an empty body: `{}`.

### Response

```json
{
  "result": true,
  "errors": [],
  "workspace": {
    "type": "team",
    "teamguid": "0d9aade4-d31b-4b97-88f3-a90482f080ea",
    "canmanage": true
  },
  "caller": {
    "surface": "api",
    "projectid": "48211",
    "keyaccess": "full"
  },
  "rules": [
    {
      "guid": "5d0f7c1e-93a2-4b6c-8f15-2e7a9c4b1d30",
      "scope": "account",
      "target": "",
      "targetlabel": null,
      "keepseconds": 2592000,
      "createdat": 1798502400,
      "updatedat": 1798502400,
      "updatedby": { "useruuid": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f", "label": "the organization owner" }
    },
    {
      "guid": "b82e4f60-1c7d-4a95-a3e8-6f0d9b2c5714",
      "scope": "project",
      "target": "48211",
      "targetlabel": "Production",
      "keepseconds": 300,
      "createdat": 1798506000,
      "updatedat": 1798509600,
      "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" }
    },
    {
      "guid": "e6a13b97-48d0-4f2e-9c71-d05b8e3f6a42",
      "scope": "surface",
      "target": "llm-gateway",
      "targetlabel": "the LLM gateway",
      "keepseconds": 0,
      "createdat": 1798513200,
      "updatedat": 1798513200,
      "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" }
    }
  ],
  "choices": [
    { "keepseconds": 0, "label": "right away" },
    { "keepseconds": 60, "label": "1 minute" },
    { "keepseconds": 300, "label": "5 minutes" },
    { "keepseconds": 3600, "label": "1 hour" },
    { "keepseconds": 86400, "label": "1 day" },
    { "keepseconds": 604800, "label": "7 days" },
    { "keepseconds": 2592000, "label": "30 days" },
    { "keepseconds": 7776000, "label": "90 days" },
    { "keepseconds": 31536000, "label": "1 year" }
  ],
  "agentkeepseconds": 86400
}
```

| Field | Description |
|-------|-------------|
| `workspace.type` | `team` or `personal` |
| `workspace.teamguid` | The team's guid, or `null` for a personal account |
| `workspace.canmanage` | Whether the caller can change rules in this workspace: `true` for a personal account's owner, a team admin and the organization owner, also with the Full Access API key of a project they created; `false` for other team members and their keys, and for a Run Access key |
| `caller.surface` | The surface this call counts on, such as `api` for a call with an API key (see [Surfaces](/docs/tasks#task-surfaces)) |
| `caller.projectid` | The project id of the API key the call used, or `null` without a key |
| `caller.keyaccess` | The [Key Access](/docs/projects#key-access) of the API key the call used: `full` or `run`; `null` for a signed-in call without a key |
| `rules[].guid` | The rule's guid, for `/DataRetention/Remove` |
| `rules[].scope` | `account`, `member`, `project`, `surface` or `agent` |
| `rules[].target` | The member's `useruuid`, the project id, the surface or the agent's guid; `""` for `account` |
| `rules[].targetlabel` | The member's name, the project's name, the agent's title or the surface's label; `null` for `account` |
| `rules[].keepseconds` | How long the content is kept after a run ends, in seconds. `0` is right away |
| `rules[].createdat`, `rules[].updatedat` | When the rule was added and last changed, in Unix seconds |
| `rules[].updatedby` | Who changed the rule last: `useruuid` and `label`, the person's name, or their email when they have no name. In a team, the owner of its organization who is not a member of the team is labeled `the organization owner`, and someone who has left the team has a `null` label. A change made with an API key names the person who created the key's project |
| `choices` | The times the dashboard offers, each with its `keepseconds` and `label`. With the API a rule can have any whole number of seconds up to 10 years |
| `agentkeepseconds` | The shortest time for the chats, runs and files of agents, Studio and the Workflow Agent, in seconds: `86400`, which is 1 day |

<a id="data-retention-set"></a>

## **POST** /DataRetention/Set

Adds a rule to the call's workspace, or replaces the rule with the same `scope` and `target`. Only the people who can change rules can call it (see [Who Can Change Rules](#data-retention-who)), in the dashboard, with a Bearer token or with a Full Access API key. To check a change first, send it to [`/DataRetention/Preview`](#data-retention-preview).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `scope` | string | Yes | `"account"`, `"member"`, `"project"`, `"surface"` or `"agent"`. See [What a Rule Covers](#data-retention-scopes) |
| `target` | string | For every scope but `account` | The member's `useruuid`, the project's `id`, the surface (`web`, `api`, `mcp`, `llm-gateway`, `extension`, `apps`, `agent`, `studio`, `workflow-agent` or `workflow`) or the agent's guid. Leave it out for `account` |
| `keepseconds` | number | Yes | How long the content is kept after a run ends: a whole number of seconds from `0`, right away, to `315360000`, which is 10 years. What belongs to an agent, Studio or the Workflow Agent, its chats and its runs, is kept for at least `86400`, which is 1 day |
| `earlier` | boolean | No | `true` uses the rule for earlier runs too: every run it covers that has ended and still has its content. Default: `false`. Earlier chats go by the rule either way |

### Examples

**Keep the whole account or team's content for 30 days:**

```json
{
  "scope": "account",
  "keepseconds": 2592000
}
```

**Delete the content of one API key's runs 5 minutes after they end:**

```json
{
  "scope": "project",
  "target": "48211",
  "keepseconds": 300
}
```

**Delete the content of LLM gateway requests right away:**

```json
{
  "scope": "surface",
  "target": "llm-gateway",
  "keepseconds": 0
}
```

**Keep one agent's content for 7 days, its earlier runs included:**

```json
{
  "scope": "agent",
  "target": "6e4bbd6f-6b73-4421-adae-e9599ba2e317",
  "keepseconds": 604800,
  "earlier": true
}
```

### Response

`rule` is the rule as saved, shaped like a row of `/DataRetention/List`. `earlier.runs` is the number of earlier runs the change also covers: `0` without `earlier: true`. `earlier.capped` is `true` when there are more than that, because Wiro stops counting at that number.

```json
{
  "result": true,
  "errors": [],
  "rule": {
    "guid": "b82e4f60-1c7d-4a95-a3e8-6f0d9b2c5714",
    "scope": "project",
    "target": "48211",
    "targetlabel": "Production",
    "keepseconds": 300,
    "createdat": 1798506000,
    "updatedat": 1798509600,
    "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" }
  },
  "earlier": {
    "runs": 0,
    "capped": false
  }
}
```

### Errors

| Error | Cause |
|-------|-------|
| `scope must be one of account, member, project, surface, agent.` | `scope` is missing or not one of the five scopes |
| `Member rules exist only in a team workspace.` | A `member` rule in a personal account |
| `target is required for this scope.` | No `target` for a `member`, `project`, `surface` or `agent` rule |
| `A surface is one of web, api, mcp, llm-gateway, extension, apps, agent, studio, workflow-agent, workflow.` | A `surface` rule with another `target` |
| `target must be a project id.` | A `project` rule whose `target` is not a project id |
| `target is too long.` | A `target` of more than 200 characters |
| `keepseconds is how long a run's content is kept after the run ends, in whole seconds: 0 deletes it right away, 315360000 (10 years) is the most.` | `keepseconds` is missing, not a whole number, below `0` or above `315360000` |
| `earlier must be true or false.` | Another `earlier` |
| `You are not a member of this team.` | With a Bearer token, `x-team-guid` names a team you are not a member of, and whose organization you don't own |
| `Only a team admin or the organization owner can change this rule.` | In a team, a signed-in caller is not a team admin or the organization owner |
| `This API key acts as the person who created it, who is a member of this team. Only a team admin or the organization owner can change this rule.` | With an API key, the person who created the key's project is a team member who is not an admin |
| `This project's API key has Run access: it can find and run models and track its tasks, but it can't call /DataRetention/Set. A signed-in owner or admin can change the project's Key Access.` | HTTP `403`. The key's project has Run Access, which reads rules but can't change them. A Read Access key gets the Read Access message (see [Key Access](/docs/projects#key-access-refusal)) |
| `That person is not an active member of this team.` | A `member` rule for someone who is not an active member of the team |
| `That API key's project is not in this workspace.` | A `project` rule for a project of another workspace |
| `That agent is not in this workspace.` | An `agent` rule for an agent of another workspace |
| `Too many changes to Controls in the last hour. Try again later.` | API keys have changed this workspace's Controls 60 times in the last hour: spend limits and the rules of Model Access, Data Retention, PII Protection and Data Storage count together |
| `The rule is saved, but it could not be applied to earlier runs. Save it again.` | The rule counts from now on. Send the same call again to finish the change for runs that have already ended |

Every error comes with `result: false` and code `0`, and with HTTP `200` unless its row says otherwise. A message that ends in `Try again in a moment.`, such as `The rule could not be saved. Try again in a moment.`, means that Wiro could not do it just then and nothing changed: send the call again.

<a id="data-retention-preview"></a>

## **POST** /DataRetention/Preview

Shows what `/DataRetention/Set` would do, and changes nothing. It takes `scope`, `target` and `keepseconds` and checks them the same way, so only the people who can change rules can call it. Use it to see the rule the change would replace, how many of your earlier runs it could also cover, and how many [messages](#data-retention-chats) and other [records](#data-retention-records) it would delete.

### Example

**Delete the content of one API key's runs 5 minutes after they end:**

```json
{
  "scope": "project",
  "target": "48211",
  "keepseconds": 300
}
```

### Response

```json
{
  "result": true,
  "errors": [],
  "replaces": {
    "guid": "b82e4f60-1c7d-4a95-a3e8-6f0d9b2c5714",
    "scope": "project",
    "target": "48211",
    "targetlabel": "Production",
    "keepseconds": 604800,
    "createdat": 1798506000,
    "updatedat": 1798506000,
    "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" }
  },
  "earlier": {
    "runs": 1284,
    "capped": false
  },
  "records": {
    "agentmessages": 212,
    "agentchats": 9,
    "teamactivity": 0,
    "capped": false
  }
}
```

| Field | Description |
|-------|-------------|
| `replaces` | The current rule with the same `scope` and `target`, shaped like a row of `/DataRetention/List`, or `null` when there is none |
| `earlier.runs` | How many runs the rule covers that have ended and still have their content. With `earlier: true`, `/DataRetention/Set` uses the rule for these runs too |
| `earlier.capped` | `true` when there are more such runs than `earlier.runs`: Wiro stops counting at that number. `earlier: true` covers all of them |
| `records.agentmessages`, `records.agentchats` | How many messages in [chats with agents, Studio and the Workflow Agent](#data-retention-chats), and in how many chats, the change would delete because they are already older than the rule keeps them. They go within minutes after you save the rule, with or without `earlier`. A chat that has newer messages too stays, with those. What the rules you have now delete anyway is not counted, and neither are the days of an activity log or an agent's chats in Telegram, Slack and other channels. `0` for a rule for a surface that covers no chats, such as `api` |
| `records.teamactivity` | The same for what Wiro's own apps keep for a team: its chats, messages, log lines and requests, counted together. They go within a day. `0` in a personal account |
| `records.capped` | `true` when there can be more than these numbers: Wiro stops counting at 10,000 of a kind, or when counting takes too long |

The errors are those of `/DataRetention/Set`, except that Preview does not count toward the hourly cap on changes made with API keys.

## **POST** /DataRetention/Remove

Removes a rule from the call's workspace. The content of runs that were still waiting for their deletion is then kept, unless another rule covers them. Content that is already deleted can't be brought back. The people who can change rules can remove one, in the dashboard, with a Bearer token or with a Full Access API key.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `guid` | string | Yes | The rule's `guid` from `/DataRetention/List` |

### Response

```json
{
  "result": true,
  "errors": []
}
```

### Errors

| Error | Cause |
|-------|-------|
| `guid is required.` | No `guid` was sent |
| `Rule not found in this workspace.` | The guid is not a rule of the call's workspace, or it was already removed |
| `You are not a member of this team.` | With a Bearer token, `x-team-guid` names a team you are not a member of, and whose organization you don't own |
| `Only a team admin or the organization owner can change this rule.` | In a team, a signed-in caller is not a team admin or the organization owner |
| `This API key acts as the person who created it, who is a member of this team. Only a team admin or the organization owner can change this rule.` | With an API key, the person who created the key's project is a team member who is not an admin |
| `This project's API key has Run access: it can find and run models and track its tasks, but it can't call /DataRetention/Remove. A signed-in owner or admin can change the project's Key Access.` | HTTP `403`. The key's project has Run Access, which reads rules but can't change them. A Read Access key gets the Read Access message (see [Key Access](/docs/projects#key-access-refusal)) |
| `Too many changes to Controls in the last hour. Try again later.` | API keys have changed this workspace's Controls 60 times in the last hour: spend limits and the rules of Model Access, Data Retention, PII Protection and Data Storage count together |
| `The rule is removed, but it could not be taken off the runs that still wait for their time. Set the rule again and remove it once more.` | The rule is gone, but runs that ended under it may still lose their content at the time it set |

## Code Examples

Each example checks a rule that deletes the content of one API key's runs 5 minutes after they end, saves it and lists the rules of the workspace. The last call removes the rule again.

### curl

```bash
#!/bin/bash
# Delete the content of one API key's runs 5 minutes after they end

API_KEY="YOUR_API_KEY" # its project needs Full Access
BASE_URL="https://api.wiro.ai/v1"

# 1. Check the rule first: this changes nothing
curl -s -X POST "$BASE_URL/DataRetention/Preview" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{"scope": "project", "target": "48211", "keepseconds": 300}'

# 2. Save it. With "earlier": true it also covers the runs that have already ended
curl -s -X POST "$BASE_URL/DataRetention/Set" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{"scope": "project", "target": "48211", "keepseconds": 300, "earlier": false}'

# 3. List the rules of the workspace
curl -s -X POST "$BASE_URL/DataRetention/List" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{}'

# 4. Remove the rule again, by its guid
curl -s -X POST "$BASE_URL/DataRetention/Remove" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{"guid": "b82e4f60-1c7d-4a95-a3e8-6f0d9b2c5714"}'
```

### Python

```python
import requests

API_KEY = "YOUR_API_KEY"  # its project needs Full Access
BASE_URL = "https://api.wiro.ai/v1"


def call(path, body):
    response = requests.post(
        f"{BASE_URL}{path}",
        headers={"x-api-key": API_KEY, "Content-Type": "application/json"},
        json=body,
    )
    data = response.json()
    if data.get("result") is not True:
        raise RuntimeError(f"{path} was refused: {data.get('errors')}")
    return data


# Delete the content of one API key's runs 5 minutes after they end
rule = {"scope": "project", "target": "48211", "keepseconds": 300}

# 1. Check the rule first: this changes nothing
preview = call("/DataRetention/Preview", rule)
print("Earlier runs it could also cover:", preview["earlier"]["runs"])

# 2. Save it. With "earlier": True it also covers the runs that have already ended
saved = call("/DataRetention/Set", {**rule, "earlier": False})
print("Rule:", saved["rule"]["guid"])

# 3. List the rules of the workspace
for row in call("/DataRetention/List", {})["rules"]:
    print(row["scope"], row["target"], row["keepseconds"])

# 4. Remove the rule again
call("/DataRetention/Remove", {"guid": saved["rule"]["guid"]})
```

### Node.js

```javascript
const axios = require('axios');

const API_KEY = 'YOUR_API_KEY'; // its project needs Full Access
const BASE_URL = 'https://api.wiro.ai/v1';

async function call(path, body) {
  const { data } = await axios.post(`${BASE_URL}${path}`, body, {
    headers: { 'x-api-key': API_KEY, 'Content-Type': 'application/json' },
    validateStatus: () => true
  });
  if (data.result !== true) {
    throw new Error(`${path} was refused: ${JSON.stringify(data.errors)}`);
  }
  return data;
}

async function main() {
  // Delete the content of one API key's runs 5 minutes after they end
  const rule = { scope: 'project', target: '48211', keepseconds: 300 };

  // 1. Check the rule first: this changes nothing
  const preview = await call('/DataRetention/Preview', rule);
  console.log('Earlier runs it could also cover:', preview.earlier.runs);

  // 2. Save it. With earlier: true it also covers the runs that have already ended
  const saved = await call('/DataRetention/Set', { ...rule, earlier: false });
  console.log('Rule:', saved.rule.guid);

  // 3. List the rules of the workspace
  const { rules } = await call('/DataRetention/List', {});
  rules.forEach((row) => console.log(row.scope, row.target, row.keepseconds));

  // 4. Remove the rule again
  await call('/DataRetention/Remove', { guid: saved.rule.guid });
}

main().catch((error) => console.error(error.message));
```

### PHP

```php
<?php
$apiKey = 'YOUR_API_KEY'; // its project needs Full Access
$baseUrl = 'https://api.wiro.ai/v1';

function call(string $url, string $apiKey, array $body): array {
    $ch = curl_init($url);
    curl_setopt_array($ch, [
        CURLOPT_POST => true,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_HTTPHEADER => [
            'Content-Type: application/json',
            'x-api-key: ' . $apiKey,
        ],
        CURLOPT_POSTFIELDS => json_encode((object) $body),
    ]);
    $data = json_decode(curl_exec($ch), true);
    curl_close($ch);

    if (($data['result'] ?? false) !== true) {
        throw new RuntimeException($url . ' was refused: ' . json_encode($data['errors'] ?? null));
    }
    return $data;
}

// Delete the content of one API key's runs 5 minutes after they end
$rule = ['scope' => 'project', 'target' => '48211', 'keepseconds' => 300];

// 1. Check the rule first: this changes nothing
$preview = call($baseUrl . '/DataRetention/Preview', $apiKey, $rule);
echo "Earlier runs it could also cover: {$preview['earlier']['runs']}\n";

// 2. Save it. With 'earlier' => true it also covers the runs that have already ended
$saved = call($baseUrl . '/DataRetention/Set', $apiKey, $rule + ['earlier' => false]);
echo "Rule: {$saved['rule']['guid']}\n";

// 3. List the rules of the workspace
foreach (call($baseUrl . '/DataRetention/List', $apiKey, [])['rules'] as $row) {
    echo "{$row['scope']} {$row['target']} {$row['keepseconds']}\n";
}

// 4. Remove the rule again
call($baseUrl . '/DataRetention/Remove', $apiKey, ['guid' => $saved['rule']['guid']]);
```

### C#

```csharp
using System.Net.Http.Json;
using System.Text.Json;

var apiKey = "YOUR_API_KEY"; // its project needs Full Access
var baseUrl = "https://api.wiro.ai/v1";

using var http = new HttpClient();
http.DefaultRequestHeaders.Add("x-api-key", apiKey);

async Task<JsonElement> Call(string path, object body)
{
    var response = await http.PostAsJsonAsync(baseUrl + path, body);
    var data = await response.Content.ReadFromJsonAsync<JsonElement>();
    if (!data.TryGetProperty("result", out var result) || result.ValueKind != JsonValueKind.True)
        throw new Exception($"{path} was refused: {data}");
    return data;
}

// Delete the content of one API key's runs 5 minutes after they end
// 1. Check the rule first: this changes nothing
var preview = await Call("/DataRetention/Preview",
    new { scope = "project", target = "48211", keepseconds = 300 });
Console.WriteLine($"Earlier runs it could also cover: {preview.GetProperty("earlier").GetProperty("runs")}");

// 2. Save it. With earlier = true it also covers the runs that have already ended
var saved = await Call("/DataRetention/Set",
    new { scope = "project", target = "48211", keepseconds = 300, earlier = false });
var guid = saved.GetProperty("rule").GetProperty("guid").GetString();
Console.WriteLine($"Rule: {guid}");

// 3. List the rules of the workspace
var list = await Call("/DataRetention/List", new { });
foreach (var row in list.GetProperty("rules").EnumerateArray())
    Console.WriteLine($"{row.GetProperty("scope")} {row.GetProperty("target")} {row.GetProperty("keepseconds")}");

// 4. Remove the rule again
await Call("/DataRetention/Remove", new { guid });
```

### Go

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
)

const (
	apiKey  = "YOUR_API_KEY" // its project needs Full Access
	baseURL = "https://api.wiro.ai/v1"
)

type rule struct {
	GUID        string `json:"guid"`
	Scope       string `json:"scope"`
	Target      string `json:"target"`
	KeepSeconds int    `json:"keepseconds"`
}

type answer struct {
	Result  bool            `json:"result"`
	Errors  json.RawMessage `json:"errors"`
	Rule    rule            `json:"rule"`
	Rules   []rule          `json:"rules"`
	Earlier struct {
		Runs int `json:"runs"`
	} `json:"earlier"`
}

func call(path string, body map[string]interface{}) answer {
	payload, _ := json.Marshal(body)
	req, _ := http.NewRequest("POST", baseURL+path, bytes.NewBuffer(payload))
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("x-api-key", apiKey)

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		log.Fatal(err)
	}
	defer resp.Body.Close()

	var data answer
	if err := json.NewDecoder(resp.Body).Decode(&data); err != nil {
		log.Fatal(err)
	}
	if !data.Result {
		log.Fatalf("%s was refused: %s", path, data.Errors)
	}
	return data
}

func main() {
	// Delete the content of one API key's runs 5 minutes after they end
	body := map[string]interface{}{"scope": "project", "target": "48211", "keepseconds": 300}

	// 1. Check the rule first: this changes nothing
	preview := call("/DataRetention/Preview", body)
	fmt.Println("Earlier runs it could also cover:", preview.Earlier.Runs)

	// 2. Save it. With "earlier": true it also covers the runs that have already ended
	body["earlier"] = false
	saved := call("/DataRetention/Set", body)
	fmt.Println("Rule:", saved.Rule.GUID)

	// 3. List the rules of the workspace
	for _, row := range call("/DataRetention/List", map[string]interface{}{}).Rules {
		fmt.Println(row.Scope, row.Target, row.KeepSeconds)
	}

	// 4. Remove the rule again
	call("/DataRetention/Remove", map[string]interface{}{"guid": saved.Rule.GUID})
}
```

### Swift

```swift
import Foundation

let apiKey = "YOUR_API_KEY" // its project needs Full Access
let baseUrl = "https://api.wiro.ai/v1"

struct Refused: Error {
    let path: String
    let errors: String
}

func call(_ path: String, _ body: [String: Any]) async throws -> [String: Any] {
    var request = URLRequest(url: URL(string: baseUrl + path)!)
    request.httpMethod = "POST"
    request.addValue("application/json", forHTTPHeaderField: "Content-Type")
    request.addValue(apiKey, forHTTPHeaderField: "x-api-key")
    request.httpBody = try JSONSerialization.data(withJSONObject: body)

    let (data, _) = try await URLSession.shared.data(for: request)
    let answer = try JSONSerialization.jsonObject(with: data) as? [String: Any] ?? [:]
    guard answer["result"] as? Bool == true else {
        throw Refused(path: path, errors: String(describing: answer["errors"] ?? ""))
    }
    return answer
}

// Delete the content of one API key's runs 5 minutes after they end
var rule: [String: Any] = ["scope": "project", "target": "48211", "keepseconds": 300]

// 1. Check the rule first: this changes nothing
let preview = try await call("/DataRetention/Preview", rule)
let earlier = preview["earlier"] as? [String: Any]
print("Earlier runs it could also cover: \(earlier?["runs"] ?? 0)")

// 2. Save it. With "earlier": true it also covers the runs that have already ended
rule["earlier"] = false
let saved = try await call("/DataRetention/Set", rule)
let guid = (saved["rule"] as? [String: Any])?["guid"] as? String ?? ""
print("Rule: \(guid)")

// 3. List the rules of the workspace
let list = try await call("/DataRetention/List", [:])
for row in list["rules"] as? [[String: Any]] ?? [] {
    print(row["scope"] ?? "", row["target"] ?? "", row["keepseconds"] ?? 0)
}

// 4. Remove the rule again
_ = try await call("/DataRetention/Remove", ["guid": guid])
```

### Kotlin

```kotlin
import java.net.URI
import java.net.http.HttpClient
import java.net.http.HttpRequest
import java.net.http.HttpResponse
import com.google.gson.Gson
import com.google.gson.JsonObject

val apiKey = "YOUR_API_KEY" // its project needs Full Access
val baseUrl = "https://api.wiro.ai/v1"
val client: HttpClient = HttpClient.newHttpClient()
val gson = Gson()

fun call(path: String, body: Map<String, Any?>): JsonObject {
    val request = HttpRequest.newBuilder()
        .uri(URI.create(baseUrl + path))
        .header("Content-Type", "application/json")
        .header("x-api-key", apiKey)
        .POST(HttpRequest.BodyPublishers.ofString(gson.toJson(body)))
        .build()
    val response = client.send(request, HttpResponse.BodyHandlers.ofString())
    val data = gson.fromJson(response.body(), JsonObject::class.java)
    check(data.get("result")?.asBoolean == true) { "$path was refused: ${data.get("errors")}" }
    return data
}

fun main() {
    // Delete the content of one API key's runs 5 minutes after they end
    val rule = mapOf("scope" to "project", "target" to "48211", "keepseconds" to 300)

    // 1. Check the rule first: this changes nothing
    val preview = call("/DataRetention/Preview", rule)
    println("Earlier runs it could also cover: ${preview.getAsJsonObject("earlier").get("runs").asInt}")

    // 2. Save it. With "earlier" to true it also covers the runs that have already ended
    val saved = call("/DataRetention/Set", rule + ("earlier" to false))
    val guid = saved.getAsJsonObject("rule").get("guid").asString
    println("Rule: $guid")

    // 3. List the rules of the workspace
    call("/DataRetention/List", emptyMap()).getAsJsonArray("rules").forEach {
        val row = it.asJsonObject
        println("${row.get("scope").asString} ${row.get("target").asString} ${row.get("keepseconds").asInt}")
    }

    // 4. Remove the rule again
    call("/DataRetention/Remove", mapOf("guid" to guid))
}
```

### Dart

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

const apiKey = 'YOUR_API_KEY'; // its project needs Full Access
const baseUrl = 'https://api.wiro.ai/v1';

Future<Map<String, dynamic>> call(String path, Map<String, dynamic> body) async {
  final response = await http.post(
    Uri.parse('$baseUrl$path'),
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': apiKey,
    },
    body: jsonEncode(body),
  );
  final data = jsonDecode(response.body) as Map<String, dynamic>;
  if (data['result'] != true) {
    throw Exception('$path was refused: ${data['errors']}');
  }
  return data;
}

Future<void> main() async {
  // Delete the content of one API key's runs 5 minutes after they end
  final rule = {'scope': 'project', 'target': '48211', 'keepseconds': 300};

  // 1. Check the rule first: this changes nothing
  final preview = await call('/DataRetention/Preview', rule);
  print('Earlier runs it could also cover: ${preview['earlier']['runs']}');

  // 2. Save it. With 'earlier': true it also covers the runs that have already ended
  final saved = await call('/DataRetention/Set', {...rule, 'earlier': false});
  print('Rule: ${saved['rule']['guid']}');

  // 3. List the rules of the workspace
  final list = await call('/DataRetention/List', {});
  for (final row in list['rules']) {
    print('${row['scope']} ${row['target']} ${row['keepseconds']}');
  }

  // 4. Remove the rule again
  await call('/DataRetention/Remove', {'guid': saved['rule']['guid']});
}
```
