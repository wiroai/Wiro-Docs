# Projects

Organize your API access and usage with projects.

## What is a Project?

A project is a container that holds your **API keys**, **authentication settings**, and **usage tracking**. Each project gets its own API key and secret, letting you separate environments (development, staging, production) or different applications.

- Each project has its own API key and (optionally) API secret
- Usage and spending are tracked per project
- A project has no wallet of its own. Its runs are paid from your personal wallet, or from the team wallet for a team project
- A project also decides what its API key can do: its [Key Access](/docs/projects#key-access) is Full Access, Run Access or Read Access
- You can create multiple projects under one account

Each workspace also has a Studio project: the project [Studio](/docs/studio) and the [Workflow Agent](/docs/workflow-agent) work on for messages sent from wiro.ai, so their usage is tracked there. The first such message in a workspace that has none uses its project named "Studio", or creates one with that name, with its own API key and the email that comes with a new key. You can pick another project with [Studio/ProjectSet](/docs/studio#post-studioprojectset); in a team, a team admin or the organization owner can. If the Studio project is deleted, the next such message gives the workspace one again the same way. Messages sent with an API key run on that key's own project.

## Creating a Project

1. Go to your [Dashboard](https://wiro.ai/panel)
2. Navigate to [Projects](https://wiro.ai/panel/project)
3. Click [New Project](https://wiro.ai/panel/project/new)
4. Enter a project name
5. Select your [authentication method](/docs/authentication):
   - **Signature-Based**: generates both an API key and API secret
   - **API Key Only**: generates only an API key
6. Choose [Key Access](/docs/projects#key-access): **Full Access** by default, or **Run Access** or **Read Access** for a key you give to an agent or another automation
7. Click **Create**

## API Credentials

After creating a project, copy your API key (and secret, if signature-based) and store them securely. You can see them again later on the [Projects page](https://wiro.ai/panel/project) after you confirm it's you with your password or a code we email you. In a team, team admins and the organization owner can see every project's key. Other members see the keys of the projects they created, and only a masked form of the rest. Only the owner of a personal project can see its secret again; for a team project, a team admin or the organization owner can.

> **Important:** Treat your API secret like a password. Never commit it to version control or put it in browser or mobile app code. Keep it on your own server.

## Managing Projects

From the [Projects page](https://wiro.ai/panel/project) in your Dashboard, you can:

- **Update name**: rename your project at any time
- **Change authentication method**: switch between Signature-Based and API Key Only; your API key and secret stay the same
- **Change Key Access**: pick Full Access, Run Access or Read Access for the project's API key; it applies to the key's next request (see [Key Access](/docs/projects#key-access))
- **View usage**: see API calls, costs, and task history
- **Delete project**: permanently removes the project and revokes all keys

A project's API key never changes. To replace it, create a new project, move your application to the new key, then delete the old project, which revokes its key at once. Changing a project's IP whitelist gives the project a new API secret.

## Key Access

A project's Key Access decides what its API key can do. Set it under **Key Access** on the [New Project](https://wiro.ai/panel/project/new) page, or on the project's edit page on the [Projects page](https://wiro.ai/panel/project). The project's `keyaccess` field holds it: `full`, `run` or `read`. Give Run Access or Read Access to a key you hand to an agent or another automation, so it can do its work but can't change what controls money, permissions or keys.

| Level | `keyaccess` | What the key can do |
|-------|-------------|---------------------|
| **Full Access** | `full` | Everything an API key can do, including changing Spend Limits, the rules of Model Access, Data Retention, PII Protection and Data Storage, and projects. It is the default for every project, new and existing, so existing keys work as before |
| **Run Access** | `run` | Find and run models and saved workflows, follow its own tasks and workflow runs, stop its own tasks, upload input files, and read the balance, Spend Limits and the rules of Model Access, Data Retention, PII Protection and Data Storage. It changes nothing that controls money, permissions or keys |
| **Read Access** | `read` | Find models, read their schemas and prices, read saved workflows, and read its own tasks and the balance. It runs nothing and changes nothing, apart from deleting the project's stored [LLM gateway](/docs/completions-api#gateway-key-access) responses |

Key Access applies wherever the project's key is used: direct API calls, the [MCP server](/docs/wiro-mcp-server#mcp-key-access), the [LLM gateway](/docs/completions-api#gateway-key-access) and the agents that run models with the project (see [The Agent's Wiro Project](/docs/agent-credentials#the-agents-wiro-project)).

### What Each Level Can Call

A Full Access key can call every endpoint an API key can call. A Run Access or Read Access key can call only these:

| What | Endpoints | Run Access | Read Access |
|------|-----------|------------|-------------|
| Models and prices | `/Tool/List`, `/Tool/Detail`, `/Tool/Explore`, `/Tool/Categories`, `/Tool/Tags`, `/Tool/SimilarTools`, `/Tool/Changes`, `/Tool/Regions`, `/Workflow/UtilityDetail` | Yes | Yes |
| Runs | `/Run/{owner}/{model}` and its `/sync` form | Yes | No |
| Its tasks | `/Task/Detail`, `/Task/List` | Yes | Yes |
| Stopping its tasks | `/Task/Cancel`, `/Task/Kill` | Yes | No |
| Input files | `/File/Upload` | Yes, with [limits](/docs/projects#key-access-field-limits) | No |
| Balance | `/Wallet/List` | Yes | Yes |
| Spend Limits, Model Access, Data Retention, PII Protection and Data Storage, read only | `/SpendLimit/List`, `/SpendLimit/Usage`, `/SpendLimit/Codes`, `/ModelAccess/List`, `/ModelAccess/Check`, `/DataRetention/List`, `/PiiProtection/List`, `/DataStorage/List` | Yes | No |
| Saved workflows | `/Workflow/List`, `/Workflow/Detail` | Yes | Yes |
| Workflow runs | `/Workflow/Run`, `/Workflow/RunResume`, `/Workflow/RunDetail`, `/Workflow/RunHistory`, `/Workflow/RunNodeDetail` | Yes | No |

Everything else is refused to a Run Access or Read Access key. That includes:

- changing Spend Limits and the rules of Model Access, Data Retention, PII Protection and Data Storage: `/SpendLimit/Set`, `/SpendLimit/Preview`, `/SpendLimit/Remove`, `/ModelAccess/Set`, `/ModelAccess/Preview`, `/ModelAccess/Remove`, `/DataRetention/Set`, `/DataRetention/Preview`, `/DataRetention/Remove`, `/PiiProtection/Set`, `/PiiProtection/Remove`, `/DataStorage/Set` and `/DataStorage/Remove`
- every `/Project/...` endpoint, `/Project/List` included, because it carries project keys
- wallet transactions, payments, coupons and billing, and account settings
- deployed agents (`/UserAgent/...`)
- [Studio](/docs/studio) and the [Workflow Agent](/docs/workflow-agent) (`/Studio/...` and `/StudioWorkflow/...`); a Run Access key runs models with `/Run/{owner}/{model}` and saved workflows with `/Workflow/Run` instead
- editing saved workflows: `/Workflow/Add`, `/Workflow/Update`, `/Workflow/Delete`, `/Workflow/Clone` and `/Workflow/Prepare`
- listing or deleting the account's files: `/File/List` and `/File/Delete`

Team and organization management still answers every API key, whatever its Key Access, with HTTP `401` and `API keys can't manage teams or organizations. Sign in and try again.` (see [Team API Access](/docs/organizations-api-access)).

Public endpoints that need no key answer a Run Access or Read Access key as if no key were sent, unless its level lists them. The model and price endpoints above are listed, so they still answer for the key's account.

### Refused Calls

A call the key's level does not allow is refused with HTTP `403`, the usual error body and error code `0`. The message names the level and the endpoint:

```json
{
  "result": false,
  "errors": [
    {
      "code": 0,
      "message": "This project's API key has Run access: it can find and run models and track its tasks, but it can't call /SpendLimit/Set. A signed-in owner or admin can change the project's Key Access."
    }
  ]
}
```

A Read Access key gets `This project's API key has Read access: it can find models, read prices and read its own tasks and balance, but it can't call /Run/{owner}/{model}. A signed-in owner or admin can change the project's Key Access.` The endpoint in the message is the path that was called, without `/v1` and the query string. Nothing runs and nothing changes. Sending the call again does not help until someone changes the project's Key Access.

### Who Can Change Key Access

Whoever creates a project picks its Key Access on the New Project page (in a team, any member can create a project). After that, only a person signed in to wiro.ai can change it, on the project's edit page:

- **Personal project**: its owner
- **Team project**: a team admin or the organization owner

An API key can't change an existing project's Key Access: not a Full Access key, and not for another project. A Full Access key that sends `keyaccess` to `/Project/Update` is refused with `Sign in to wiro.ai to change a project's IP whitelist, authentication method or key access.` Run Access and Read Access keys can't call any `/Project/...` endpoint. A change applies to the key's next request.

### Its Own Project's Tasks and Runs

A Run Access or Read Access key sees only the tasks its own project started. A Run Access key also sees only the workflow runs its own project started, and stops only those tasks and resumes only those runs (a Read Access key can't call the workflow run endpoints):

- [`/Task/List`](/docs/tasks#task-list) lists only them. A `projectid` sent in the body is ignored.
- [`/Task/Detail`](/docs/tasks#task-detail) answers another project's task as if it did not exist. [`/Task/Cancel`](/docs/tasks#task-cancel) and [`/Task/Kill`](/docs/tasks#task-kill) answer the same way as for a task that does not exist.
- [`/Workflow/RunHistory`](/docs/workflows#post-workflowrunhistory) lists only its project's runs, whatever `projectid` the body sends.
- [`/Workflow/RunDetail`](/docs/workflows#post-workflowrundetail), [`/Workflow/RunNodeDetail`](/docs/workflows#post-workflowrunnodedetail) and [`/Workflow/RunResume`](/docs/workflows#post-workflowrunresume) refuse another project's run with `You don't have any permission for this action.`, as they refuse another person's run.

A Full Access key and a signed-in session are not affected.

No key and no signed-in session can stop a task that is a step of a workflow run: `/Task/Cancel` and `/Task/Kill` answer code `1` and `This task belongs to a workflow run, so it can't be stopped on its own.`

A Read Access key's task rows from `/Task/List` and `/Task/Detail` carry no `socketaccesstoken`, the token that follows and controls a live task over the [WebSocket](/docs/websocket), because a Read Access key runs nothing. It follows its tasks by polling `/Task/Detail`. Run Access and Full Access keys still get the field.

### Field Limits for Run Access

Two endpoints a Run Access key can call refuse some of their fields to it:

- `/Run/{owner}/{model}` refuses the body fields `marketplaceid` and `storeSlug`, which run marketplace items, before anything starts. The error has code `120` and the message `This project's API key has Run access, so it can't send marketplaceid. A signed-in owner or admin can change the project's Key Access.`, with the field's name in place of `marketplaceid`. A blank value counts as not sent.
- [`/File/Upload`](/docs/files#file-upload) puts the file in the account's upload folder. A Run Access key can't send `folderid` (code `0`, `This project's API key has Run access, so it can't send folderid. A signed-in owner or admin can change the project's Key Access.`), and it can't upload a zip archive (code `0`, `This project's API key has Run access, so it can't upload a zip archive: upload its files one by one. A signed-in owner or admin can change the project's Key Access.`).

For a saved workflow's file inputs, a Run Access key sends URLs, for example the `url` that `/File/Upload` returns.

### Spend Limits and Rules

A Run Access key can read [Spend Limits](/docs/spend-limits) and the rules of [Model Access](/docs/model-access), [Data Retention](/docs/data-retention), [PII Protection](/docs/pii-protection#pii-protection-rules) and [Data Storage](/docs/data-storage) with `/SpendLimit/List`, `/SpendLimit/Usage`, `/ModelAccess/List`, `/ModelAccess/Check`, `/DataRetention/List`, `/PiiProtection/List` and `/DataStorage/List`, but it can never change them, in a personal account too. In the `List` answers, `workspace.canmanage` is `false` for it, and `caller.keyaccess` gives the calling key's level. Changing limits and rules with an API key needs a Full Access key, and the person who created the key's project must be a personal account's owner, a team admin or the organization owner.

To give an agent or another automation a budget, give it the key of a project of its own with Run Access, and set the agent's [Spend Limit](/docs/spend-limits#how-spend-limits-work) and [Model Access](/docs/model-access#how-model-access-works) rules on that project (the API key scope, `project`). A project-scoped limit or rule covers everything the key starts, its saved-workflow runs included. A limit or rule scoped to a surface does not follow the key: the key's saved-workflow runs count as the `workflow` surface, not the `api` surface. The agent can then spend inside the limit but can't change it.

## Code Examples

### curl

```bash
# Use your project API key in any request
curl -X POST "https://api.wiro.ai/v1/Run/google/nano-banana" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_PROJECT_API_KEY" \
  -d '{"prompt": "A sunset over mountains"}'
```

### Python

```python
import requests

API_KEY = "YOUR_PROJECT_API_KEY"

response = requests.post(
    "https://api.wiro.ai/v1/Run/google/nano-banana",
    headers={
        "x-api-key": API_KEY,
        "Content-Type": "application/json"
    },
    json={"prompt": "A sunset over mountains"}
)
print(response.json())
```

### Node.js

```javascript
const axios = require('axios');

const API_KEY = 'YOUR_PROJECT_API_KEY';

const response = await axios.post(
  'https://api.wiro.ai/v1/Run/google/nano-banana',
  { prompt: 'A sunset over mountains' },
  {
    headers: {
      'x-api-key': API_KEY,
      'Content-Type': 'application/json'
    }
  }
);
console.log(response.data);
```

### PHP

```php
<?php
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}");
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_HTTPHEADER, [
    "Content-Type: application/json",
    "x-api-key: YOUR_PROJECT_API_KEY"
]);
curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
    "prompt" => "A sunset over mountains"
]));
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$response = curl_exec($ch);
curl_close($ch);
echo $response;
```

### C#

```csharp
using var client = new HttpClient();
client.DefaultRequestHeaders.Add(
    "x-api-key", "YOUR_PROJECT_API_KEY");

var content = new StringContent(
    JsonSerializer.Serialize(new {
        prompt = "A sunset over mountains"
    }),
    Encoding.UTF8, "application/json");

var response = await client.PostAsync(
    "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}",
    content);
var result = await response.Content
    .ReadAsStringAsync();
Console.WriteLine(result);
```

### Go

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "net/http"
    "io"
)

func main() {
    body, _ := json.Marshal(map[string]string{
        "prompt": "A sunset over mountains",
    })
    req, _ := http.NewRequest("POST",
        "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}",
        bytes.NewBuffer(body))
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("x-api-key", "YOUR_PROJECT_API_KEY")

    resp, _ := http.DefaultClient.Do(req)
    defer resp.Body.Close()
    data, _ := io.ReadAll(resp.Body)
    fmt.Println(string(data))
}
```

### Swift

```swift
import Foundation

let url = URL(string: "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}")!
var request = URLRequest(url: url)
request.httpMethod = "POST"
request.setValue("application/json",
    forHTTPHeaderField: "Content-Type")
request.setValue("YOUR_PROJECT_API_KEY",
    forHTTPHeaderField: "x-api-key")
request.httpBody = try! JSONSerialization.data(
    withJSONObject: [
        "prompt": "A sunset over mountains"
    ])

let (data, _) = try await URLSession.shared
    .data(for: request)
print(String(data: data, encoding: .utf8)!)
```

### Kotlin

```kotlin
import java.net.HttpURLConnection
import java.net.URL

val url = URL("https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}")
val conn = url.openConnection() as HttpURLConnection
conn.requestMethod = "POST"
conn.setRequestProperty("Content-Type", "application/json")
conn.setRequestProperty("x-api-key", "YOUR_PROJECT_API_KEY")
conn.doOutput = true
conn.outputStream.write("""{"prompt": "A sunset over mountains"}""".toByteArray())

val response = conn.inputStream.bufferedReader().readText()
println(response)
```

### Dart

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

final response = await http.post(
  Uri.parse('https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}'),
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': 'YOUR_PROJECT_API_KEY',
  },
  body: jsonEncode({
    'prompt': 'A sunset over mountains',
  }),
);
print(response.body);
```

### Response

```json
{
  "result": true,
  "errors": [],
  "taskid": "2221",
  "socketaccesstoken": "eDcCm5yyUfIvMFspTwww49OUfgXkQt"
}
```
