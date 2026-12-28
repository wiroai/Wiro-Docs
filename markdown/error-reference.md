# Error Reference

Understand API error responses, error codes, and how to handle them.

## Response Format

When an API request fails, the response includes `result: false` and an `errors` array:

```json
{
  "result": false,
  "errors": [
    {
      "code": 97,
      "message": "Insufficient balance"
    }
  ]
}
```

Most errors return HTTP `200`, so use the `result` field and error `code` to determine success or failure, whatever the status. Some errors also use another HTTP status, such as `401` for a failed API key or bearer token, `404` for an unknown endpoint, and `403` for a call the project's [Key Access](/docs/projects#key-access) does not allow, for a team project's key on an endpoint that acts on a user's own account, and for the Studio and Workflow Agent team check (see below).

## Error Codes

Error codes indicate the category of the problem. Use these for conditional logic in your application.

| Code | Category | Description |
|------|----------|-------------|
| `0` | General | Server-side errors, and refusals that have no code of their own, such as validation errors on endpoints other than Run |
| `1` | Not Found / Client | Resource not found or not accessible |
| `90` | Client or Project Code | The `x-wiro-code` header names no code of the team's list, or the team asks for a code. See [Client and Project Codes](/docs/spend-limits#codes) |
| `92` | Model Access | A Model Access rule of the workspace blocks the model. See [Model Access](/docs/model-access) |
| `93` | Spend Limit | A spend limit of the workspace is reached. See [Spend Limits](/docs/spend-limits) |
| `96` | Concurrency Limit | Too many concurrent tasks for your balance, or runs you cancelled are still finishing. See [Concurrency Limits](/docs/concurrency-limits) |
| `97` | Insufficient Balance | Not enough funds to run the model |
| `98` | Authentication Required | Sign in required to access this model |
| `99` | Token Invalid | Bearer token missing, invalid, or expired |
| `110` | Plan Payment Not Finished | The wallet paid for an agent plan (`Deploy`, `CreateSubscriptionCheckout`, `RenewSubscription` or `UpgradeTier`), but the plan change could not be saved. Never send the call again: a retry charges again. Contact support. See [Agent Overview](/docs/agent-overview#error-messages) |
| `120` | Invalid Request Parameter | Run refused something the request sent: a required field or file is missing, a value is not a number, out of range or not one of the options, a file is in a format the field does not take, a file at a URL could not be downloaded, or a field holds a value it does not take. Most messages name the parameter. No task starts and nothing is charged; the same request fails the same way, so fix it first. See [Run Errors](/docs/error-reference#error-run) |
| `121` | Request Too Large | An LLM request's messages, tools or tool outputs are over Run's size limits, in bytes or in how many items they hold. The message names the parameter, and the limit when it can. Send less |
| `122` | Conversation State Unavailable | The earlier turn that `previousTaskToken` points at can no longer be used for this request, for example because a [Data Retention](/docs/data-retention#data-retention-conversations) rule deleted it. Send the request again without it: the full conversation in `messages`, or the same `session_id` with the next `prompt` |

## Authentication Errors

These errors are returned when API key or bearer token authentication fails. All return HTTP `401`.

| Error | Code | Message |
|-------|------|---------|
| API key not found | `0` | "Project authorization is not founded." |
| Signature required | `0` | "Project requires signature authentication. x-signature and x-nonce headers are required." |
| Invalid signature | `0` | "Project authorization is not valid." |
| IP not allowed | `0` | "Requested ip {ip} is not allowed." |
| Key creator left the team | `0` | "The person who created this API key is no longer in its team. Ask a team admin for a new key." |
| Team change with an API key | `0` | "API keys can't manage teams or organizations. Sign in and try again." |
| Bearer token missing | `99` | "Authorization bearer token is not founded in headers." |
| Bearer token invalid | `99` | "Authorization bearer token is invalid." |
| Bearer token expired | `99` | "Authorization bearer token expired." |
| Endpoint not found | `0` | "Parsing url error." (HTTP 404) |

### Signature Auth Errors

If your project uses signature-based authentication, ensure all three headers are present and the signature is computed correctly:

```
x-api-key: YOUR_API_KEY
x-signature: HMAC-SHA256(key=API_KEY, message=API_SECRET + NONCE)
x-nonce: Unix timestamp or random integer
```

See [Authentication](/docs/authentication) for details.

### IP Whitelist Errors

If your project has an IP whitelist configured, requests from unlisted IPs will be rejected. Use `*` in the whitelist to allow all IPs.

### Team API Key Errors

A team project's API key works only while the user who created the project is an active member of the team or the organization owner. Once they leave the team, requests with the key fail with "The person who created this API key is no longer in its team." Public endpoints such as `Tool/List` and `Agent/List` still answer, as if the request had no key. Switch to a key from a project that an active member created.

Creating, changing, deleting or restoring organizations and teams, managing members and invitations, and moving projects, agents or credit need a signed-in user, in the dashboard or with a Bearer token. With an API key, these calls fail with "API keys can't manage teams or organizations." See [Team API Access](/docs/organizations-api-access).

A team project's API key also can't act on the personal account of the user who created the project. Endpoints that act on that account, such as its settings, signed-in devices, saved cards and payments, and changing a project with `/Project/Update`, refuse a team project's key with HTTP `403`. Use a personal project's key, or sign in:

| Error | Code | Message |
|-------|------|---------|
| Account endpoint with a team key | `0` | "A team project's API key works only for its team. This endpoint acts on your own account: use a personal project's API key, or sign in to wiro.ai." |

Studio and the Workflow Agent are stricter: the user who created the key's project must be an active member of the team, and being the organization owner is not enough. When that user is the organization owner but not a member of the team, requests to them fail with HTTP `403`:

| Error | Code | Message |
|-------|------|---------|
| Not a team member | `0` | "You must be a member of this team to perform this action" |

## Key Access Errors

A project's [Key Access](/docs/projects#key-access) decides what its API key can do. A Run Access or Read Access key that calls an endpoint its level does not allow gets HTTP `403`. The message names the level and the endpoint, the path that was called without `/v1` and the query string:

| Error | Code | Message |
|-------|------|---------|
| Endpoint not allowed for Run Access | `0` | "This project's API key has Run access: it can find and run models and track its tasks, but it can't call /SpendLimit/Set. A signed-in owner or admin can change the project's Key Access." |
| Endpoint not allowed for Read Access | `0` | "This project's API key has Read access: it can find models, read prices and read its own tasks and balance, but it can't call /Run/{owner}/{model}. A signed-in owner or admin can change the project's Key Access." |

Two endpoints a Run Access key can call refuse some of their fields to it. `/Run/{owner}/{model}` refuses `marketplaceid` and `storeSlug` with code `120` (see [Run Errors](/docs/error-reference#error-run)), and `/File/Upload` refuses these with code `0`:

| Error | Code | Message |
|-------|------|---------|
| `folderid` sent | `0` | "This project's API key has Run access, so it can't send folderid. A signed-in owner or admin can change the project's Key Access." |
| Zip archive uploaded | `0` | "This project's API key has Run access, so it can't upload a zip archive: upload its files one by one. A signed-in owner or admin can change the project's Key Access." |

A Full Access key that sends `keyaccess` to `/Project/Update` gets code `0` and "Sign in to wiro.ai to change a project's IP whitelist, authentication method or key access." Only a person signed in to wiro.ai can change Key Access. Sending the same call again does not help: use a key with the access the call needs, or have a signed-in owner or admin change the project's Key Access.

## Run Errors

These errors are returned by the `POST /Run/{owner}/{model}` endpoint.

### Balance & Limits

| Error | Code | Message | Action |
|-------|------|---------|--------|
| Insufficient balance | `97` | "Insufficient balance", or "Insufficient balance: this run needs at least $1.20 and your balance for this model is $1.00. Add funds to start it." | [Add funds](https://wiro.ai/panel/billing): the balance must cover the least the run can cost, and at least $0.50 (or $10 for training models). See [Before a Run Starts](/docs/pricing#pricing-before-a-run) |
| Model blocked | `92` | "This API key can only use selected models, and openai/gpt-6-2-astra is not one of them. Model Access rules decide which models can run." | Run a model the rules allow, or ask someone who manages the rule to change it under [Controls > Model Access](https://wiro.ai/panel/controls/model-access). The message names the rule. See [Model Access](/docs/model-access) |
| Spend limit reached | `93` | "This API key's monthly spend limit is reached ($50.20 of $50.00). It resets on December 1, 2026 at 00:00 UTC." | Wait for the limit to reset, or have someone who manages it raise it under [Controls > Spend Limits](https://wiro.ai/panel/controls/spend-limits). The message names the limit. See [Spend Limits](/docs/spend-limits) |
| Unknown client or project code | `90` | "ACME-2027 is not one of your team's client or project codes." | Send a code of the team's list in `x-wiro-code`, or leave the header out. See [Client and Project Codes](/docs/spend-limits#codes) |
| Concurrent task limit | `96` | "You have reached your concurrent task limit. With your current balance of ${balance}, you can run up to {maxConcurrent} tasks at the same time. Add funds to increase your limit." | Wait for a task to finish, or [add funds](https://wiro.ai/panel/billing). See [Concurrency Limits](/docs/concurrency-limits) |
| Cancelled runs still finishing | `96` | "Runs you cancelled are still finishing and will be charged about ${held} when they end. Your balance is ${balance}. Start a new run once they have ended, or add funds." | Wait until those runs end, or [add funds](https://wiro.ai/panel/billing). See [Concurrency Limits](/docs/concurrency-limits) |
| Sign in required | `98` | "sign in to run this model" | Model requires a registered account |

### Validation Errors

| Error | Code | Message |
|-------|------|---------|
| Missing parameter | `120` | "Request parameter [{name}] required" |
| Invalid number | `120` | "Request parameter [{name}] must be integer or float" |
| Out of range | `120` | "Request parameter [{name}] must be between {min} and {max}" |
| Not an option | `120` | "Request parameter [{name}] must be one of: {options}" |
| File required | `120` | "Request files [{name}] required" |
| Too many files | `120` | "{name} takes at most {max} files, and {count} were sent." |
| File format not accepted | `120` | "Uploaded file format invalid. Supported: {extensions}" |
| URL input not downloaded | `120` | "{name}: the file at this URL could not be downloaded: {reason}." |
| URL input of a type Wiro does not take | `120` | "{name}: the file at this URL is a .{extension} file, a type Wiro does not take. Send a direct link to the file itself." |
| YouTube link in another input | `120` | "{name}: a YouTube link can be used only in a video or audio input." |
| Invalid value | `120` | "Request parameters [{name}] not valid." |
| Invalid LLM input | `120` | "Request parameter {name} is not valid: {reason} at {path}." |
| Tools not supported | `120` | "Tool-call parameters are not supported by this model." |
| Reserved text | `120` | `Request parameter {name} is not valid: "~>" followed by a capital letter, "{" or ":" is reserved.` |
| Reserved text in this field | `120` | `Request parameter {name} is not valid: "~>" and "<~" are not allowed in this field.` |
| Invalid request body | `120` | "Request parameters are invalid." |
| `marketplaceid` or `storeSlug` with a Run Access key | `120` | "This project's API key has Run access, so it can't send {name}. A signed-in owner or admin can change the project's Key Access." |

A validation error comes back before any task starts, so nothing is charged. Most messages name the parameter: fix it and send the request again, since the same request fails the same way. One request can get several, one for each parameter. Through the [LLM gateway](/docs/completions-api#gateway-errors) code `120` is an HTTP `400` `invalid_request_error`.

For a URL input, `{reason}` says what went wrong: the server answered an HTTP error (`the server answered HTTP 404`), the host name does not resolve, the server could not be reached or closed the connection, stopped answering, or stopped sending the file before it was complete, the URL redirects too many times, or the address is not a public `http(s)` one. If Wiro cannot tell which input a URL came from, the message starts with `The file at one of the input URLs` instead of the input's name.

Some of these messages can also come with code `0`. Then Wiro cannot tell from the request alone that it will never pass: a file Wiro could not store, read back or download from YouTube, a fault in the model's setup, a URL whose file type could not be read (`its file type could not be read`: the host did not answer in time, answered with an error or sent no file type, or its name resolves to a private address), or a URL whose host name could not be looked up just now (`its host name could not be looked up just now. Please try again.`). Retry those as the Retry Strategy below says for `0` (server). A URL that keeps failing this way has to be public and serve the file with its type.

### Model Access Errors

| Error | Code | Message |
|-------|------|---------|
| Model not accessible | `1` | "tool-not-accessible" |
| Model not found | `1` | "slug-owner-project-not-exist" |
| User banned | `0` | "Your account has been suspended. Please contact support if you believe this is a mistake." |
| Permission denied | `0` | "You don't have any permission for this action." |
| Model blocked by a [Model Access](/docs/model-access) rule | `92` | "This API key can't use openai/gpt-6-2-astra. Model Access rules decide which models can run." |

### Training Model Errors

| Error | Code | Message |
|-------|------|---------|
| Invalid model name | `0` | "Your model name should be contain (A-Z) (0-9) (-) (_) (.)" |
| Reserved name | `0` | "This name is not allowed" |
| Name taken | `0` | "This model name is already in use" |

## Task Errors

These errors are returned by `POST /Task/Detail`, `POST /Task/List`, `POST /Task/Cancel`, `POST /Task/Kill`, and `POST /Task/InputOutputDelete`.

| Error | Code | Message | Endpoint |
|-------|------|---------|----------|
| Task not found | `0` | "task-not-founded" | Detail |
| Task not found | `1` | "There is no task yet." | Cancel |
| Task not found | `0` | "There is no task yet." | Kill, InputOutputDelete |
| Missing identifier | `0` | "Request parameter [taskid or tasktoken] required" | Detail |
| Unknown surface | `0` | "surface must be one of web, api, mcp, llm-gateway, extension, apps, agent, studio, workflow-agent, workflow." | List |
| Missing identifier | `0` | "taskid or socketaccesstoken is required" | Kill |
| Not cancellable | `1` | "Task is not in a cancellable state." | Cancel |
| Kill failed | `1` | "Task could not be killed: {reason}" | Kill |
| Task not completed | `0` | "Task must be completed or cancelled before deleting files" | InputOutputDelete |
| Permission denied | `0` | "You don't have any permission for this action." | Detail, Cancel |

For a task another project started, a Run Access or Read Access key gets the Task not found answer of each endpoint (see [Key Access](/docs/projects#key-access-project-scope)).

## Error Handling Best Practices

### Check the `result` field

Always check `result` first, then inspect the `code` in the `errors` array:

```javascript
const response = await fetch('https://api.wiro.ai/v1/Run/klingai/kling-v3', {
  method: 'POST',
  headers: { 'x-api-key': API_KEY, 'Content-Type': 'application/json' },
  body: JSON.stringify({ prompt: 'A sunset over mountains' })
});

const data = await response.json();

if (!data.result) {
  const error = data.errors[0];
  switch (error.code) {
    case 90:
      console.log('Unknown client or project code: send one of the team list');
      break;
    case 92:
      console.log('Model blocked by a Model Access rule: run a model the rules allow');
      break;
    case 93:
      console.log('Spend limit reached: wait for the reset or raise the limit');
      break;
    case 96:
      console.log('Concurrent limit reached — wait for a task to finish');
      break;
    case 97:
      console.log('Insufficient balance — add funds');
      break;
    case 98:
      console.log('Authentication required — sign in');
      break;
    case 120:
      console.log('Fix the request:', error.message);
      break;
    default:
      console.log('Error:', error.message);
  }
}
```

### Retry Logic

| Code | Retryable | Strategy |
|------|-----------|----------|
| `0` (validation) | No | Fix the request parameters |
| `0` (server) | Yes | Retry with exponential backoff |
| `0` (HTTP `403`, Key Access) | No | Use a key with the access the call needs, or have a signed-in owner or admin change the project's Key Access |
| `0` (HTTP `403`, team key) | No | Use a personal project's key, or sign in: a team project's key can't call endpoints that act on a user's own account |
| `1` | No | Resource not found: check model slug or task token |
| `90` | No | Send a code of the team's list, or leave the `x-wiro-code` header out |
| `92` | No | Run a model the rules allow, or ask someone who manages the rule to change it |
| `93` | No | Wait until the limit resets or someone who manages it raises it |
| `96` | Yes | Wait for a running task to complete, then retry |
| `97` | No | Add funds, then retry |
| `98` | No | Sign in or use authenticated credentials |
| `99` | No | Check your API key or bearer token |
| `110` | No | Never retry: the wallet already paid and a retry charges again. Contact support |
| `120` | No | Fix the parameter the message names, then send the request again |
| `121` | No | Send less: fewer or shorter messages, tools or tool outputs |
| `122` | No | Send the request again without `previousTaskToken` |
