# Team API Access

How workspace context is resolved in API requests, and how access controls protect cross-context operations.

## Context Resolution

Every authenticated API request resolves to a workspace context: either **personal** or a specific **team**. When you authenticate with a project API key (`x-api-key`), the context is determined **automatically** by the project's assignment:

- If the project belongs to a team → team context is activated
- If the project is personal → personal context is activated

You do not need to send any additional headers. Team headers are ignored on API key requests, so a key always works in its own project's workspace. To work in another workspace, use a key from a project in that workspace. In the dashboard, requests use the workspace you pick with **Switch Workspace**.

```bash
# This project is assigned to a team — team context is automatic
curl -X POST "https://api.wiro.ai/v1/Run/google/nano-banana" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_TEAM_PROJECT_API_KEY" \
  -d '{"prompt": "Hello"}'
```

```bash
# This project is personal — personal context is automatic
curl -X POST "https://api.wiro.ai/v1/Run/google/nano-banana" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_PERSONAL_API_KEY" \
  -d '{"prompt": "Hello"}'
```

These examples use API-key-only authentication. For projects that use signature authentication, also send `x-nonce` and `x-signature` (see [Authentication](/docs/authentication)).

Create a project inside a team to get a team API key, or use a personal project for personal context. The same `x-api-key` header works for both, with no extra configuration needed.

A team project's API key works only while the user who created the project is an active member of the team or the owner of its organization. Once the creator is removed from the team, the key stops working right away, in your apps and in any agent that uses it. The project stays in the team. Requests with the key then fail with HTTP `401` and `The person who created this API key is no longer in its team. Ask a team admin for a new key.` Public endpoints such as `Agent/List` still answer, as if the request had no key. While the key works, runs made with it count toward the creator's member limit and the limits of their departments (see [Spend Limits](/docs/spend-limits)).

API keys can't change teams or organizations. `Organization/Create`, `Organization/Remove`, `Organization/Restore`, `Team/Create`, `Team/Update`, `Team/Remove`, `Team/Member/Invite`, `Team/Member/CancelInvite`, `Team/Member/UpdateRole`, `Team/Member/Remove`, `Team/TransferAgent`, `Team/TransferProject` and `Team/TransferCredit` need a signed-in user: use the dashboard, or send that user's Bearer token. With any API key, personal or team, they fail with HTTP `401` and `API keys can't manage teams or organizations. Sign in and try again.` Endpoints that only read, such as `Organization/List`, `Team/Member/List`, `SpendLimit/List`, `SpendLimit/Usage`, `ModelAccess/List`, `ModelAccess/Check`, `DataRetention/List`, `PiiProtection/List` and `DataStorage/List`, work with a Full Access API key; of these, a Run Access key can call only the last seven, and a Read Access key none (see [Key Access](/docs/projects#key-access)). Spend limits and Model Access, Data Retention, PII Protection and Data Storage rules are not team settings, and Full Access API keys can change them: `SpendLimit/Set`, `SpendLimit/Remove`, `SpendLimit/Preview`, `ModelAccess/Set`, `ModelAccess/Remove`, `ModelAccess/Preview`, `DataRetention/Set`, `DataRetention/Remove`, `DataRetention/Preview`, `PiiProtection/Set`, `PiiProtection/Remove`, `DataStorage/Set` and `DataStorage/Remove` work with a personal project's Full Access key and with the Full Access key of a team project whose creator is a team admin or the organization owner. A key follows its creator's current role: while its creator is a member who is not an admin, it can only read them. Run Access and Read Access keys can never change them. See [Spend Limits](/docs/spend-limits#changing-limits-with-the-api), [Model Access](/docs/model-access#changing-rules-with-the-api), [Data Retention](/docs/data-retention#data-retention-api), [PII Protection](/docs/pii-protection#pii-protection-rules) and [Data Storage](/docs/data-storage#data-storage-api).

A team project's API key works only for its team. A team's admins and its organization owner can see every team project's key, so the key never reaches the personal account of the user who created the project. Endpoints that act on that account rather than on a workspace refuse the key with HTTP `403` and `A team project's API key works only for its team. This endpoint acts on your own account: use a personal project's API key, or sign in to wiro.ai.` These include the account's profile, password, email, two-factor authentication and settings, its signed-in devices, activity and support chat, its billing addresses, saved cards, card payments, checkouts and auto top-up setup, changing or deleting projects (such as `/Project/Update`), and what the user posts in public under their name: comments, follows, points, Marketplace posts and collections. `/Task/Cancel`, `/Task/Kill` and `/Studio/Task/DeleteOutput` act only on the team's own tasks and runs, and answer any other one as if it did not exist. Everything else the team works with keeps working with the key: models and runs, tasks, files, workflows, agents, Studio and the Workflow Agent, the team's wallet and transactions, Spend Limits, Model Access, Data Retention, PII Protection, Data Storage and `/Project/List`. A personal project's key and a signed-in session are not affected.

## What Gets Filtered by Context

When a workspace context is active, these list endpoints return only resources belonging to that context:

| Endpoint | Personal context returns | Team context returns |
|----------|------------------------|---------------------|
| `Project/List` | Personal projects only | Team projects only |
| `UserAgent/MyAgents` | Personal agents only | Team agents only |
| `Task/List` | Personal tasks only | Team tasks only |
| `Task/Stat` | Personal task statistics | Team task statistics |
| `Project/UsageSummary` | Personal project usage | Team project usage |
| `Wallet/List` | Personal wallet | Team wallet |
| `Wallet/TransactionList` | Personal transactions | Team transactions |
| `Coupon/UserList` | Personal coupons | Team coupons |

In team context, `Project/List` returns a project's `apikey` only to the user who created the project, team admins and the organization owner. Other members get `apikeymasked` instead, which shows only the first and last four characters of the key. With an API key, this follows the user who created the key's project.

Model listings show the same models in every workspace (only favorites are kept per workspace). [Model Access](/docs/model-access) rules apply when a model runs, not when models are listed.

## Agent Context Guards

Wiro enforces strict context isolation for agent operations. When you interact with an agent, your current workspace context must match the agent's workspace:

| Your context | Agent's workspace | Result |
|-------------|-------------------|--------|
| Personal | Personal | Allowed |
| Team A | Team A | Allowed |
| Personal | Team A | **Blocked** |
| Team A | Personal | **Blocked** |
| Team A | Team B | **Blocked** |

A matching context is required, but it is not always enough. Any active team member can message a team agent and use its conversation endpoints. Subscription and billing actions (`CreateSubscriptionCheckout`, `RenewSubscription`, `CancelSubscription`, `UpgradeTier`) are limited to the member who deployed the agent, team admins and the organization owner; a plan that was paid by card before agent plans moved to the balance can be cancelled only by a team admin or the organization owner. Every agent plan is paid from the balance of the agent's workspace (`Deploy` and `CreateSubscriptionCheckout` need `useprepaid: true`), a team agent's from the team wallet, which also pays its AI usage once the plan's included usage is used up. When the team's balance can't pay a plan, `Deploy`, `CreateSubscriptionCheckout`, `UpgradeTier` and `RenewSubscription` answer code `97` with `The team's balance is $x; this plan needs $y. Add funds to continue.` and `neededusd`, and charge nothing: tell this refusal from the team admin refusal below by `neededusd`. `SkillsApply`, `SkillToggle` and `CredentialProjectBind` are limited to the member who deployed the agent and team admins. Other members get code `97`: "Only a team admin can perform this action on a team-owned agent." With an API key, these checks apply to the user who created the key's project. The member who deployed a team agent keeps these rights only while still in the team, as an active member or as the owner of the team's organization. Someone removed from the team is treated like anyone outside it, and a connector sign-in they started before the removal ends with `connector_error=useragent_not_found`.

With an API key, the endpoints that name an agent stay in the key's own workspace: a team project's key reaches only that team's agents, and a personal project's key only personal agents. An agent in any other workspace answers as a missing one: `User agent not found`, or `Agent not found or access denied` from `Message/Delete`. The other `Message` endpoints answer with the context mismatch error below. `MyAgents` and `PinnedAgents` list only the agents of the key's workspace. A team's admins and its organization's owner can read a team project's key, so the key never reaches the personal agents of the person who created it. `Realtime/WebStart` and the Screen endpoints keep their own rules, described below.

### Protected Endpoints

The following agent endpoints enforce context guards:

- `UserAgent/Message/Send`: send a message to an agent
- `UserAgent/Message/History`: view conversation history
- `UserAgent/Message/Sessions`: list conversation sessions
- `UserAgent/Message/DeleteSession`: delete a conversation
- `UserAgent/Message/RenameSession`: rename a conversation
- `UserAgent/Message/Delete`: hide your own messages
- `UserAgent/CancelSubscription`: cancel subscription
- `UserAgent/RenewSubscription`: renew subscription
- `UserAgent/UpgradeTier`: change the plan (Starter, Pro or Max)
- `UserAgent/CreateSubscriptionCheckout`: subscribe a not-yet-subscribed useragent
- `UserAgent/PricingPreview`: preview a plan or skill change for an existing agent
- `UserAgent/SkillsApply`: change skill set (single or batch, never charged)
- `UserAgent/SkillToggle`: toggle a single skill
- `UserAgent/CredentialProjectBind`: connect the agent's Wiro project
- `UserAgent/Realtime/WebStart`: start a web voice session
- `UserAgent/Realtime/ScreenInfo`, `UserAgent/Realtime/ScreenStart`: open the agent's Screen

`Message/Delete`, `SkillsApply` and `SkillToggle` enforce the context guard for team agents only; signed in, a personal agent's owner can call them from any workspace (an API key stays in its own workspace, as above). `Realtime/WebStart` also checks team agents only: the member who deployed the agent can call it from any workspace while they are still an active member of the agent's team, so a website voice backend keeps working on a personal project key. Outside the team's context, a caller who has left the team gets the context mismatch error.

`Realtime/ScreenInfo` and `Realtime/ScreenStart` hold an API key to its own workspace: a team project's key opens only that team's agents, and for a personal agent or another team's agent `ScreenStart` is refused with code `96`, `This API key belongs to another workspace than this agent. Use a key of the agent's own workspace.` (`ScreenInfo` answers `reason: "not_allowed"`). A personal project's key opens a team agent's Screen while its owner is still an active member of the team, as for `Realtime/WebStart`.

`UserAgent/Deploy` creates the agent in your current workspace. With a team project API key the agent is deployed into that team, and the user who created the project must be a team admin. Otherwise the call fails with code `97`: "Only a team admin can perform this action on a team-owned agent."

### Error Response

When a context mismatch is detected:

```json
{
  "result": false,
  "errors": [
    {
      "code": 0,
      "message": "This agent belongs to a team. Switch to the team context to access it."
    }
  ]
}
```

Or for the reverse case:

```json
{
  "result": false,
  "errors": [
    {
      "code": 0,
      "message": "This agent is in your personal workspace. Switch to personal context to access it."
    }
  ]
}
```

If the agent belongs to a different team than your current context:

```json
{
  "result": false,
  "errors": [
    {
      "code": 0,
      "message": "This agent belongs to a different team."
    }
  ]
}
```

## Practical Examples

### Running a Model with a Team Project

Create a project inside a team, then use its API key. The team context is resolved automatically:

```bash
# 1. Create a project in team context (from dashboard or API)
# 2. Use the project's API key — billing goes to team wallet
curl -X POST "https://api.wiro.ai/v1/Run/google/nano-banana" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_TEAM_PROJECT_API_KEY" \
  -d '{"prompt": "A mountain landscape"}'
```

The task is created with the team's `teamguid`. The cost is deducted from the team wallet. The task appears in the team's usage statistics. The team's Model Access rules and spend limits also apply. A run is refused with code `92` when a Model Access rule that covers it blocks the model, such as the team's rule, the key creator's member rule or the key's own rule, and with code `93` once a spend limit that covers it is reached, such as the team's limit, the key creator's member limit or their department's, or the key's own limit. See [Model Access](/docs/model-access) and [Spend Limits](/docs/spend-limits). The team's [Data Retention](/docs/data-retention), [PII Protection](/docs/pii-protection#pii-protection-rules) and [Data Storage](/docs/data-storage) rules cover the run too.

### Listing Team Agents with API Key

Use a team project API key to list agents deployed in the team:

```bash
curl -X POST "https://api.wiro.ai/v1/UserAgent/MyAgents" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_TEAM_PROJECT_API_KEY" \
  -d '{"limit": 10}'
```

This returns only agents with `teamguid` matching the project's team. Personal agents are not included.

### Sending a Message to a Team Agent

The API key must belong to the same team as the agent:

```bash
# Works — team project + team agent in the same team
curl -X POST "https://api.wiro.ai/v1/UserAgent/Message/Send" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_TEAM_PROJECT_API_KEY" \
  -d '{"useragentguid": "agent-guid-here", "message": "Hello"}'
```

```bash
# Fails — personal project + team agent = context mismatch
curl -X POST "https://api.wiro.ai/v1/UserAgent/Message/Send" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_PERSONAL_API_KEY" \
  -d '{"useragentguid": "team-agent-guid-here", "message": "Hello"}'
# Returns: "This agent belongs to a team. Switch to the team context to access it."
```

### Wallet Billing Flow

Runs made with a team project's key are charged to the team wallet and appear in the team's `Wallet/TransactionList`; personal project keys charge your personal wallet. Call it with `{ "uuid": "me", "type": "all", "start": 0, "limit": 100 }` (`limit` up to 400); another `type`, such as `"payment"`, lists only the rows whose type contains it. The list also holds your agents' rows (their plan payments, AI usage and model runs, and funds added from an agent's page), each with the agent's `useragentguid`. A charge carries the `surface` that made it, and an agent's AI usage row carries `usage`: the model, the number of calls, and the `tokens` and `costs` (in USD) of each kind of token. A batch paid partly by the agent's plan and partly by the balance gives a row for each, each with the whole batch's `usage`. When the balance pays from more than one of its parts, such as coupon credit and deposits, each part's row carries its share instead: `usage.share` is the part of the charge it paid, such as `0.090909` for $0.02 of a $0.22 charge, and its `tokens` and `costs` are cut to that share, so together they add up to the charge's. A row without `share` carries the whole charge's `usage`. AI usage an agent's plan covered is a `USAGE (AGENT PLAN)` row: it is listed for the record but took nothing from the balance, so leave it out when you add up spending (`type: "payment"` lists only the rows that took money from the balance). To narrow the list, pass `useragentguid` or `surface` (`web`, `api`, `mcp`, `llm-gateway`, `extension`, `apps`, `agent`, `studio`, `workflow-agent` or `workflow`; any other value answers `surface must be one of web, api, mcp, llm-gateway, extension, apps, agent, studio, workflow-agent, workflow.`). Older rows carry neither field. For one agent's rows in dollars with a monthly summary, use [`UserAgent/TransactionList`](/docs/agent-transactions).

## Best Practices

- **Separate projects by environment**: create distinct team projects for development, staging, and production. The team context is resolved automatically from the API key.
- **Check agent context before messaging**: if you build a multi-tenant application, ensure the project and agent belong to the same workspace
- **Transfer resources carefully**: agents can only access projects in the same workspace. Plan your resource layout before transferring

## What's Next

- [Organizations & Teams Overview](/docs/organizations-overview): Concepts and workspace hierarchy
- [Managing Teams](/docs/organizations-managing-teams): Create organizations, invite members, manage roles
- [Team Billing & Spending](/docs/organizations-billing): Wallets, spend limits, and Model Access, Data Retention, PII Protection and Data Storage rules
- [Authentication](/docs/authentication): API key setup and authentication methods
- [Projects](/docs/projects): Project management and API credentials
