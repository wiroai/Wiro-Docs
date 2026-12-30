# PII Protection

Keep the personal data in your text away from the model. Pick one of four levels; this page shows where your data is at each one.

## What it hides

Names, email addresses, phone numbers, addresses, and ID or card numbers in the text you send. Each one reaches the model as a placeholder such as `[PERSON_1]` or `[EMAIL_2]`. Files and images are not checked, and a field that holds only a number or a link, such as a seed, is left as it is.

It works on text models, on every model whose form has a textarea (an image model's prompt, for example), and on the messages you send an agent. On a model's page, pick the level left of Run; in an agent's chat, next to the message box. Through the API, send `piiprotection` with the level; see [Run a Model](https://wiro.ai/docs/run-a-model#run-pii-protection). Through the [Direct LLM Gateway](https://wiro.ai/docs/completions-api#gateway-pii-protection), send the same field, or the `x-wiro-pii-protection` header, on any route. Your task history tags every protected run with its level.

## Where your data is, at each level

Your text passes three places: your browser, Wiro, and the model. Here is where the name in "A small birthday card with balloons for Maya Lopez" is at each level.

| Level | Your browser | Wiro | The model |
| --- | --- | --- | --- |
| Off (`"off"`) | `Maya Lopez` | `Maya Lopez`, stored as you sent it | `Maya Lopez` |
| Hide from AI (`"ai"`) | `Maya Lopez` | Swaps it for `[PERSON_1]` before anything is stored, and keeps `Maya Lopez` for you and your team | `[PERSON_1]` |
| This Browser Only (`"client"`) | Swaps it for `[PERSON_1]` before sending, and keeps `Maya Lopez` here to show it in your results | `[PERSON_1]` | `[PERSON_1]` |
| Live Only (`"live"`) | Swaps it for `[PERSON_1]` before sending; `Maya Lopez` shows only while the page is open | `[PERSON_1]` | `[PERSON_1]` |

## An example with an image model

The same prompt, run on an image model at each level. The model draws what it got.

| Level | Result |
| --- | --- |
| Off | ![A birthday card that reads Happy Birthday Maya Lopez](https://wiro.ai/docs/assets/pii-protection/off.jpg) The model got the name and drew it. |
| Hide from AI | ![A birthday card that reads Happy Birthday! [PERSON_7704]](https://wiro.ai/docs/assets/pii-protection/ai.jpg) The model got `[PERSON_7704]` and drew it. Your history shows the prompt with the name. |
| This Browser Only | ![A birthday card that reads Happy Birthday [PERSON_6639]](https://wiro.ai/docs/assets/pii-protection/client.jpg) Wiro and the model got `[PERSON_6639]`. Only this browser shows the name. |
| Live Only | ![A birthday card that reads Happy Birthday PERSON_5015](https://wiro.ai/docs/assets/pii-protection/live.jpg) The model got `[PERSON_5015]`. After a reload the prompt shows the placeholder too. |

An image, video or audio model may draw or say the placeholder, as here: it never saw the name, so it cannot put it in. A text model answers with the placeholder, and the name is filled back in where your level allows.

## What each level keeps

| Level | The model gets | Wiro keeps | Your results show |
| --- | --- | --- | --- |
| Off (`"off"`) | Your text as written | Your text as written | Your text |
| Hide from AI (`"ai"`) | Placeholders | The values, to put them back for you | The values, for you and your team |
| This Browser Only (`"client"`) | Placeholders | Placeholders only | The values in this browser, placeholders anywhere else |
| Live Only (`"live"`) | Placeholders | Placeholders only | The values while the page is open, placeholders after a reload |

On an agent, Hide from AI still lets the agent's connectors use the values, for example to send an email. At the two browser levels the agent cannot use them; send a value it should use at Hide from AI.

<a id="pii-protection-rules"></a>

## Turn it on with a rule

A PII Protection rule sets the lowest level for every run of a text model (LLM) that it covers: Hide from AI, This Browser Only or Live Only. A run that asks for no protection gets that level too. Set the rule once, for a whole account or team, one team member, one API key, or a surface such as wiro.ai, MCP or the LLM gateway, and the people, apps and scripts behind it don't have to choose or send anything.

Manage rules in the dashboard under [Controls > PII Protection](https://wiro.ai/panel/controls/pii-protection), for your personal account or for the team workspace you have selected, or with the `/PiiProtection` endpoints below. A scope and target can have one rule:

| Scope | `target` | What it covers |
| --- | --- | --- |
| `account` | None | The runs that you and your programs make. In a team, the runs that the team's people and programs make |
| `member` | The member's `useruuid` from `/Team/Member/List` | One team member's runs in the team (team wallets only): their dashboard runs in the team workspace and every run made with the API key of a team project they created |
| `project` | The project's `id` from `/Project/List` | One API key: the runs made with that project's key |
| `surface` | `web`, `api`, `mcp`, `llm-gateway`, `extension` or `apps` | One way in, such as MCP or the LLM gateway (see [Surfaces](https://wiro.ai/docs/tasks#task-surfaces)) |

### The level of a rule

| Level of the rule | A run on wiro.ai | A run from anywhere else | Rules that can have it |
| --- | --- | --- | --- |
| Hide from AI `"ai"` | Hide from AI | Hide from AI | Every rule |
| This Browser Only `"client"` | This Browser Only | Hide from AI | `account` and `member` rules, and a `surface` rule for `web` |
| Live Only `"live"` | Live Only | Hide from AI | `account` and `member` rules, and a `surface` rule for `web` |

At This Browser Only and Live Only the values stay in the person's own browser, so these two levels count on wiro.ai only. A run that comes from an API key, MCP, the LLM gateway, an extension or an app has no such page to keep them in, and goes at Hide from AI under the same rule. A program that keeps the values itself can send `"client"` or `"live"` with its run.

- **A rule sets the lowest level.** From the lowest up, the levels are Off, Hide from AI, This Browser Only and Live Only. A run that names no level, or a lower one, goes at the rule's level. A run that names a higher one keeps it: a rule never lowers the level a run asks for. When several rules cover a run, the highest of their levels counts. On wiro.ai, a text model's page starts at the rule's level, and the levels under it are locked in the list left of Run.
- **A rule covers text models only.** Image, video and audio models run as before, so a rule never makes one of them draw or say a placeholder. To protect a run of such a model, send `piiprotection` with it.
- **Agents, Studio, the Workflow Agent and the steps of a workflow don't follow a rule.** An agent has [its own level](https://wiro.ai/docs/agent-chat-integration#pii-protection), and a message to Studio or the Workflow Agent names its level itself.
- **Through the LLM gateway, a protected response is not stored**, so `previous_response_id` can't continue it. Send the whole conversation again in `input`. A request that only a rule protects still gets its answer when it asks for `store: true`, and the answer says `store: false`.

A new or removed rule counts for the runs that start after it. When a [Data Retention](https://wiro.ai/docs/data-retention) rule deletes a run, the values Wiro kept for it are deleted too.

### Who can change rules

A personal account's owner, and in a team a team admin or the organization owner. Every team member can read the team's rules with `/PiiProtection/List`. A deployed agent's own calls to the `/PiiProtection` endpoints are refused with HTTP `403`, reads included.

`/PiiProtection/Set` and `/PiiProtection/Remove` work in the dashboard, with a signed-in user's Bearer token (in a team, with the team's guid in the `x-team-guid` header) and with a Full Access API key, which acts as the person who created its project, in that project's workspace. A Run Access key can read rules but not change them, and a Read Access key can't call these endpoints (see [Key Access](https://wiro.ai/docs/projects#key-access)). Changes made with API keys are limited to 60 per workspace in any hour, counting spend limits and Model Access, Data Retention, PII Protection and Data Storage rules together. Each change is recorded with who made it and how.

<a id="pii-protection-list"></a>

## **POST** /PiiProtection/List

Returns the PII Protection rules of the call's workspace, and how the call itself counts. Any team member can call it, and it works with a Full Access or Run Access API key. Send an empty body: `{}`.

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
      "guid": "3c9d2f71-6a80-4e5b-b14d-97f0a3c8e265",
      "scope": "surface",
      "target": "llm-gateway",
      "targetlabel": "the LLM gateway",
      "level": "ai",
      "createdat": 1798502400,
      "updatedat": 1798502400,
      "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" }
    }
  ]
}
```

| Field | Description |
| --- | --- |
| `workspace` | The workspace the call works in: `type` (`team` or `personal`), `teamguid` (`null` for a personal account) and `canmanage`, whether the caller can change rules here |
| `caller` | How the call itself counts: its `surface`, and the `projectid` and `keyaccess` of the API key it used, both `null` without a key |
| `rules[].guid` | The rule's guid, for `/PiiProtection/Remove` |
| `rules[].scope` | `account`, `member`, `project` or `surface` |
| `rules[].target` | The member's `useruuid`, the project id or the surface; `""` for `account` |
| `rules[].targetlabel` | The member's name, the project's name or the surface's label; `null` for `account` |
| `rules[].level` | The lowest level for the runs the rule covers: `"ai"`, `"client"` or `"live"`. The last two count on wiro.ai; a run from anywhere else goes at `"ai"` under them |
| `rules[].createdat`, `rules[].updatedat` | When the rule was added and last changed, in Unix seconds |
| `rules[].updatedby` | Who changed the rule last: `useruuid` and `label`, the person's name. A change made with an API key names the person who created the key's project |

<a id="pii-protection-set"></a>

## **POST** /PiiProtection/Set

Adds a rule to the call's workspace, or replaces the rule with the same `scope` and `target`. Only the people who can change rules can call it.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `scope` | string | Yes | `"account"`, `"member"`, `"project"` or `"surface"` |
| `target` | string | For every scope but `account` | The member's `useruuid`, the project's `id` or the surface (`web`, `api`, `mcp`, `llm-gateway`, `extension` or `apps`). Leave it out for `account` |
| `level` | string | No | `"ai"`, `"client"` or `"live"`. The last two only for the scopes `account` and `member`, and for the surface `web`. Default: `"ai"` |

### Example

**Hide personal data from the model on every LLM gateway request:**

```json
{
  "scope": "surface",
  "target": "llm-gateway",
  "level": "ai"
}
```

**Keep the values in the browser for everyone who runs text models on wiro.ai in this workspace:**

```json
{
  "scope": "account",
  "level": "client"
}
```

### Response

`rule` is the rule as saved, shaped like a row of `/PiiProtection/List`:

```json
{
  "result": true,
  "errors": [],
  "rule": {
    "guid": "3c9d2f71-6a80-4e5b-b14d-97f0a3c8e265",
    "scope": "surface",
    "target": "llm-gateway",
    "targetlabel": "the LLM gateway",
    "level": "ai",
    "createdat": 1798502400,
    "updatedat": 1798502400,
    "updatedby": { "useruuid": "7a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d", "label": "John Doe" }
  }
}
```

### Errors

| Error | Cause |
| --- | --- |
| `scope must be one of account, member, project, surface, agent.` | `scope` is missing or is none of these |
| `An agent's PII Protection is the agent's own setting.` | An `agent` rule: an agent has [its own level](https://wiro.ai/docs/agent-chat-integration#pii-protection) |
| `Member rules exist only in a team workspace.` | A `member` rule in a personal account |
| `target is required for this scope.` | No `target` for a `member`, `project` or `surface` rule |
| `A surface is one of web, api, mcp, llm-gateway, extension, apps, agent, studio, workflow-agent, workflow.` | A `surface` rule whose `target` is not a surface |
| `A PII Protection rule's surface is one of web, api, mcp, llm-gateway, extension, apps.` | A `surface` rule for `agent`, `studio`, `workflow-agent` or `workflow` |
| `target must be a project id.` | A `project` rule whose `target` is not a project id |
| `target is too long.` | A `target` of more than 200 characters |
| `level must be ai, client or live.` | Another `level` |
| `level must be ai here: at client the person's own browser keeps the values, so it is for the whole account, a member or the web surface. A program that keeps the values itself asks for client in its own request.` | `"client"` or `"live"` in a rule for a project, or for a surface other than `web`. The message names the level you sent |
| `You are not a member of this team.` | With a Bearer token, `x-team-guid` names a team you are not a member of, and whose organization you don't own |
| `Only a team admin or the organization owner can change this rule.` | In a team, a signed-in caller is not a team admin or the organization owner |
| `This API key acts as the person who created it, who is a member of this team. Only a team admin or the organization owner can change this rule.` | With an API key, the person who created the key's project is a team member who is not an admin |
| `This project's API key has Run access: it can find and run models and track its tasks, but it can't call /PiiProtection/Set. A signed-in owner or admin can change the project's Key Access.` | HTTP `403`. The key's project has Run Access, which reads rules but can't change them. A Read Access key gets the Read Access message (see [Key Access](https://wiro.ai/docs/projects#key-access-refusal)) |
| `That person is not an active member of this team.` | A `member` rule for someone who is not an active member of the team |
| `That API key's project is not in this workspace.` | A `project` rule for a project of another workspace |
| `Too many changes to Controls in the last hour. Try again later.` | API keys have changed this workspace's Controls 60 times in the last hour: spend limits and the rules of Model Access, Data Retention, PII Protection and Data Storage count together |
| `The rule is saved, but it could not be shown. List the rules to see it.` | The rule counts. Read it with `/PiiProtection/List` |

Every error comes with `result: false` and code `0`, and with HTTP `200` unless its row says otherwise. A message that ends in `Try again in a moment.`, such as `The rule could not be saved. Try again in a moment.`, means that Wiro could not do it just then and nothing changed: send the call again.

<a id="pii-protection-remove"></a>

## **POST** /PiiProtection/Remove

Removes a rule from the call's workspace. Runs that start after it hide personal data only when they ask for it, or when another rule covers them. Runs that have already started keep their protection.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `guid` | string | Yes | The rule's `guid` from `/PiiProtection/List` |

### Response

```json
{
  "result": true,
  "errors": []
}
```

### Errors

| Error | Cause |
| --- | --- |
| `guid is required.` | No `guid` was sent |
| `Rule not found in this workspace.` | The guid is not a rule of the call's workspace, or it was already removed |

The refusals for people and API keys that can't change rules, and for too many changes in an hour, are those of `/PiiProtection/Set`.

## Code Examples

Each example turns on Hide from AI for the text model runs of one API key and lists the rules of the workspace. The last call removes the rule again.

### curl

```bash
#!/bin/bash
# Hide personal data from the model on every text model run of one API key

API_KEY="YOUR_API_KEY" # its project needs Full Access
BASE_URL="https://api.wiro.ai/v1"

# 1. Save the rule
curl -s -X POST "$BASE_URL/PiiProtection/Set" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{"scope": "project", "target": "48211", "level": "ai"}'

# 2. List the rules of the workspace
curl -s -X POST "$BASE_URL/PiiProtection/List" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{}'

# 3. Remove the rule again, by its guid
curl -s -X POST "$BASE_URL/PiiProtection/Remove" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -d '{"guid": "3c9d2f71-6a80-4e5b-b14d-97f0a3c8e265"}'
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


# 1. Hide personal data from the model on every text model run of one API key
saved = call("/PiiProtection/Set", {"scope": "project", "target": "48211", "level": "ai"})
print("Rule:", saved["rule"]["guid"])

# 2. List the rules of the workspace
for row in call("/PiiProtection/List", {})["rules"]:
    print(row["scope"], row["target"], row["level"])

# 3. Remove the rule again
call("/PiiProtection/Remove", {"guid": saved["rule"]["guid"]})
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
  // 1. Hide personal data from the model on every text model run of one API key
  const saved = await call('/PiiProtection/Set', { scope: 'project', target: '48211', level: 'ai' });
  console.log('Rule:', saved.rule.guid);

  // 2. List the rules of the workspace
  const { rules } = await call('/PiiProtection/List', {});
  rules.forEach((row) => console.log(row.scope, row.target, row.level));

  // 3. Remove the rule again
  await call('/PiiProtection/Remove', { guid: saved.rule.guid });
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

// 1. Hide personal data from the model on every text model run of one API key
$saved = call($baseUrl . '/PiiProtection/Set', $apiKey, [
    'scope' => 'project',
    'target' => '48211',
    'level' => 'ai',
]);
echo "Rule: {$saved['rule']['guid']}\n";

// 2. List the rules of the workspace
foreach (call($baseUrl . '/PiiProtection/List', $apiKey, [])['rules'] as $row) {
    echo "{$row['scope']} {$row['target']} {$row['level']}\n";
}

// 3. Remove the rule again
call($baseUrl . '/PiiProtection/Remove', $apiKey, ['guid' => $saved['rule']['guid']]);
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

// 1. Hide personal data from the model on every text model run of one API key
var saved = await Call("/PiiProtection/Set",
    new { scope = "project", target = "48211", level = "ai" });
var guid = saved.GetProperty("rule").GetProperty("guid").GetString();
Console.WriteLine($"Rule: {guid}");

// 2. List the rules of the workspace
var list = await Call("/PiiProtection/List", new { });
foreach (var row in list.GetProperty("rules").EnumerateArray())
    Console.WriteLine($"{row.GetProperty("scope")} {row.GetProperty("target")} {row.GetProperty("level")}");

// 3. Remove the rule again
await Call("/PiiProtection/Remove", new { guid });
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
	GUID   string `json:"guid"`
	Scope  string `json:"scope"`
	Target string `json:"target"`
	Level  string `json:"level"`
}

type answer struct {
	Result bool            `json:"result"`
	Errors json.RawMessage `json:"errors"`
	Rule   rule            `json:"rule"`
	Rules  []rule          `json:"rules"`
}

func call(path string, body map[string]string) answer {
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
	// 1. Hide personal data from the model on every text model run of one API key
	saved := call("/PiiProtection/Set", map[string]string{
		"scope":  "project",
		"target": "48211",
		"level":  "ai",
	})
	fmt.Println("Rule:", saved.Rule.GUID)

	// 2. List the rules of the workspace
	for _, row := range call("/PiiProtection/List", map[string]string{}).Rules {
		fmt.Println(row.Scope, row.Target, row.Level)
	}

	// 3. Remove the rule again
	call("/PiiProtection/Remove", map[string]string{"guid": saved.Rule.GUID})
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

// 1. Hide personal data from the model on every text model run of one API key
let saved = try await call("/PiiProtection/Set", [
    "scope": "project",
    "target": "48211",
    "level": "ai"
])
let guid = (saved["rule"] as? [String: Any])?["guid"] as? String ?? ""
print("Rule: \(guid)")

// 2. List the rules of the workspace
let list = try await call("/PiiProtection/List", [:])
for row in list["rules"] as? [[String: Any]] ?? [] {
    print(row["scope"] ?? "", row["target"] ?? "", row["level"] ?? "")
}

// 3. Remove the rule again
_ = try await call("/PiiProtection/Remove", ["guid": guid])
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
    // 1. Hide personal data from the model on every text model run of one API key
    val saved = call(
        "/PiiProtection/Set",
        mapOf("scope" to "project", "target" to "48211", "level" to "ai")
    )
    val guid = saved.getAsJsonObject("rule").get("guid").asString
    println("Rule: $guid")

    // 2. List the rules of the workspace
    call("/PiiProtection/List", emptyMap()).getAsJsonArray("rules").forEach {
        val row = it.asJsonObject
        println("${row.get("scope").asString} ${row.get("target").asString} ${row.get("level").asString}")
    }

    // 3. Remove the rule again
    call("/PiiProtection/Remove", mapOf("guid" to guid))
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
  // 1. Hide personal data from the model on every text model run of one API key
  final saved = await call('/PiiProtection/Set', {
    'scope': 'project',
    'target': '48211',
    'level': 'ai',
  });
  print('Rule: ${saved['rule']['guid']}');

  // 2. List the rules of the workspace
  final list = await call('/PiiProtection/List', {});
  for (final row in list['rules']) {
    print('${row['scope']} ${row['target']} ${row['level']}');
  }

  // 3. Remove the rule again
  await call('/PiiProtection/Remove', {'guid': saved['rule']['guid']});
}
```
