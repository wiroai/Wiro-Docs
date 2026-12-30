# Model Region

See where a model runs: on Wiro's servers in Istanbul, Finland and Spain, or at the model's provider, in the region of the provider's API.

## How Model Regions Work

Every model on Wiro has at least one region, and each region is in one of two groups:

- **Wiro Servers**: the model runs on servers that Wiro operates in that region, not at a model provider.
- **Model Providers**: Wiro sends the run to the model provider's API, and the region is that API's. The provider may run a request elsewhere. A model whose provider's API names no region is under Other Regions.

The region belongs to the model, so it is the same on wiro.ai, through the API, the LLM gateway and MCP, and in a workflow.

A model can have several regions. A tool such as Video Trim can run in Istanbul, Finland or Spain, and an app that uses several models has the regions of all of them. A region changes when a model moves to other servers, so read the list again before you rely on it.

A region says where the model runs. How long Wiro keeps what a run was given and what it made is your [Data Retention](/docs/data-retention) setting, and [PII Protection](/docs/pii-protection) keeps the personal data in your text away from the model. Where Wiro stores the files is your [Data Storage](/docs/data-storage) setting: it doesn't change where a model runs.

<a id="model-region-regions"></a>

### Regions

| Region | ID | Where | Group |
|--------|----|-------|-------|
| Istanbul | `ist` | Türkiye | Wiro Servers |
| EU North 1 | `eu-north1` | Finland | Wiro Servers |
| EU South 1 | `eu-south1` | Madrid, Spain | Wiro Servers |
| EU Central 1 | `provider-eu-central1` | Frankfurt, Germany | Model Providers |
| US | `provider-us` | United States | Model Providers |
| US Central 1 | `provider-us-central1` | Iowa, United States | Model Providers |
| US East 1 | `provider-us-east1` | Virginia, United States | Model Providers |
| AP Southeast 1 | `provider-ap-southeast1` | Singapore and Johor, Malaysia | Model Providers |
| Other Regions | `provider-others` | The provider's API names no region | Model Providers |

In your app, read the regions from [`/Tool/Regions`](#model-region-list), so that a new one shows there too.

<a id="model-region-find"></a>

### Find a Model by Region

- **On wiro.ai**: [Model Regions](https://wiro.ai/product/model-regions) lists every model by region. Pick a region, narrow its models by category, or search in it. [Controls > Model Access](https://wiro.ai/panel/controls/model-access) in the dashboard links to it.
- **Through the API**: `/Tool/List` and `/Tool/Detail` return the ids of a model's regions in `regions` (see [Models](/docs/models)), and [`/Tool/Regions`](#model-region-list) returns every region and every model in one call.
- **In an AI assistant**: the [Wiro MCP server](/docs/wiro-mcp-server#mcp-tools) has the `list_model_regions` tool, for questions such as "Which video models run in Spain?".

<a id="model-region-access"></a>

## Run Only the Models of a Region

A [Model Access](/docs/model-access) rule can keep a whole account, a team member or one API key to the models of the regions you choose:

1. Read the list with [`/Tool/Regions`](#model-region-list).
2. Keep the models that have only the regions you want. A model with several regions can run in any of them, so leave it out when one of its regions is not on your list.
3. Save them in a rule with [`/ModelAccess/Set`](/docs/model-access#model-access-set): `access` `"block"` stops every other model, and each model you keep gets `"allow"`.

This body lets one API key run only the models on Wiro's servers in the EU. Of the three models in the [response below](#model-region-list), it keeps the one whose only region is `eu-south1`:

```json
{
  "scope": "project",
  "target": "48211",
  "access": "block",
  "models": [
    { "model": "1530", "access": "allow" }
  ]
}
```

The rule takes the place of the one this API key had. It covers the models you sent, up to 500: save it again to add the ones that came since. To check it first, send the same body to [`/ModelAccess/Preview`](/docs/model-access#model-access-preview). The code examples on this page do the three steps.

<a id="model-region-list"></a>

## **POST** /Tool/Regions

Returns the regions, and every model in the public catalog with the regions it runs in. It needs no API key, and every caller gets the same answer. Send an empty body: `{}`.

### Response

```json
{
  "result": true,
  "errors": [],
  "total": 3,
  "regions": [
    { "id": "ist", "name": "Istanbul", "location": "Türkiye", "hostedby": "wiro", "total": 1 },
    { "id": "eu-north1", "name": "EU North 1", "location": "Finland", "hostedby": "wiro", "total": 1 },
    { "id": "eu-south1", "name": "EU South 1", "location": "Madrid, Spain", "hostedby": "wiro", "total": 2 },
    { "id": "provider-us-central1", "name": "US Central 1", "location": "Iowa, United States", "hostedby": "provider", "total": 1 }
  ],
  "models": [
    {
      "modelid": "1612",
      "title": "Video Tool",
      "slugowner": "acme",
      "slugproject": "video-tool",
      "cleanslugowner": "acme",
      "cleanslugproject": "video-tool",
      "categories": ["video-to-video"],
      "regions": ["ist", "eu-north1", "eu-south1"]
    },
    {
      "modelid": "1530",
      "title": "Video Upscaler",
      "slugowner": "acme",
      "slugproject": "video-upscaler",
      "cleanslugowner": "acme",
      "cleanslugproject": "video-upscaler",
      "categories": ["video-to-video", "upscale"],
      "regions": ["eu-south1"]
    },
    {
      "modelid": "1450",
      "title": "Video Model v2",
      "slugowner": "acme",
      "slugproject": "video-model-v2",
      "cleanslugowner": "acme",
      "cleanslugproject": "video-model-v2",
      "categories": ["text-to-video", "image-to-video"],
      "regions": ["provider-us-central1"]
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `total` | number | How many models are listed |
| `regions` | array | The regions that have a model: Wiro's servers first, then the model providers |
| `regions[].id` | string | The region's id, as `models[].regions` and a model's own `regions` name it |
| `regions[].name` | string | Its name, such as `EU South 1` |
| `regions[].location` | string or null | Where it is. `null` for `provider-others`, where the provider's API names no region |
| `regions[].hostedby` | string | `wiro`: servers that Wiro operates. `provider`: the region of the model provider's API that Wiro calls |
| `regions[].total` | number | How many models run there. A model with several regions counts in each |
| `models` | array | The models, newest first, each with its `title` and `categories` |
| `models[].modelid` | string | The model's id, which a [Model Access](/docs/model-access) rule can name |
| `models[].slugowner`, `models[].slugproject` | string | The model's slugs. `cleanslugowner` and `cleanslugproject` are the same slugs in the form its page's address uses |
| `models[].regions` | array | The ids of the regions the model runs in |

An answer with `result: false` and the message `The list of model regions could not be read, please try again.` means that Wiro could not read the list just then: send the call again.

## Code Examples

Each example prints the models that run only on Wiro's servers in the EU, then saves a Model Access rule that lets one API key run just those.

### curl

```bash
#!/bin/bash
# Let one API key run only the models on Wiro's servers in the EU (uses jq)

API_KEY="YOUR_API_KEY" # its project needs Full Access
BASE_URL="https://api.wiro.ai/v1"

# 1. Read the list and keep the models that have only these regions
MODELS=$(curl -s -X POST "$BASE_URL/Tool/Regions" \
  -H "Content-Type: application/json" \
  -d '{}' \
  | jq '[.models[] | select(.regions - ["eu-north1", "eu-south1"] == [])]')
[ "$(echo "$MODELS" | jq length)" -gt 0 ] || { echo "No model found"; exit 1; }
echo "$MODELS" | jq -r '.[] | "\(.cleanslugowner)/\(.cleanslugproject) \(.regions | join(" "))"'

# 2. Save them as the only models this API key can run
echo "$MODELS" \
  | jq '{scope: "project", target: "48211", access: "block", models: map({model: .modelid, access: "allow"})}' \
  | curl -s -X POST "$BASE_URL/ModelAccess/Set" \
    -H "Content-Type: application/json" \
    -H "x-api-key: $API_KEY" \
    -d @-
```

### Python

```python
import requests

API_KEY = "YOUR_API_KEY"  # its project needs Full Access
BASE_URL = "https://api.wiro.ai/v1"
REGIONS = {"eu-north1", "eu-south1"}  # Wiro's servers in the EU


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


# 1. Read the list and keep the models that have only these regions
models = [m for m in call("/Tool/Regions", {})["models"] if set(m["regions"]) <= REGIONS]
if not models:
    raise SystemExit("No model found")
for m in models:
    print(f"{m['cleanslugowner']}/{m['cleanslugproject']}", *m["regions"])

# 2. Save them as the only models this API key can run
saved = call("/ModelAccess/Set", {
    "scope": "project",
    "target": "48211",
    "access": "block",
    "models": [{"model": m["modelid"], "access": "allow"} for m in models],
})
print("Rule:", saved["rule"]["guid"])
```

### Node.js

```javascript
const axios = require('axios');

const API_KEY = 'YOUR_API_KEY'; // its project needs Full Access
const BASE_URL = 'https://api.wiro.ai/v1';
const REGIONS = ['eu-north1', 'eu-south1']; // Wiro's servers in the EU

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
  // 1. Read the list and keep the models that have only these regions
  const list = await call('/Tool/Regions', {});
  const models = list.models.filter((m) => m.regions.every((id) => REGIONS.includes(id)));
  if (models.length === 0) throw new Error('No model found');
  models.forEach((m) => console.log(`${m.cleanslugowner}/${m.cleanslugproject}`, ...m.regions));

  // 2. Save them as the only models this API key can run
  const saved = await call('/ModelAccess/Set', {
    scope: 'project',
    target: '48211',
    access: 'block',
    models: models.map((m) => ({ model: m.modelid, access: 'allow' }))
  });
  console.log('Rule:', saved.rule.guid);
}

main().catch((error) => console.error(error.message));
```

### PHP

```php
<?php
$apiKey = 'YOUR_API_KEY'; // its project needs Full Access
$baseUrl = 'https://api.wiro.ai/v1';
$regions = ['eu-north1', 'eu-south1']; // Wiro's servers in the EU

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

// 1. Read the list and keep the models that have only these regions
$allowed = [];
foreach (call($baseUrl . '/Tool/Regions', $apiKey, [])['models'] as $m) {
    if (array_diff($m['regions'], $regions)) {
        continue;
    }
    echo "{$m['cleanslugowner']}/{$m['cleanslugproject']} " . implode(' ', $m['regions']) . "\n";
    $allowed[] = ['model' => $m['modelid'], 'access' => 'allow'];
}
if (!$allowed) {
    throw new RuntimeException('No model found');
}

// 2. Save them as the only models this API key can run
$saved = call($baseUrl . '/ModelAccess/Set', $apiKey, [
    'scope' => 'project',
    'target' => '48211',
    'access' => 'block',
    'models' => $allowed,
]);
echo "Rule: {$saved['rule']['guid']}\n";
```

### C#

```csharp
using System.Linq;
using System.Net.Http.Json;
using System.Text.Json;

var apiKey = "YOUR_API_KEY"; // its project needs Full Access
var baseUrl = "https://api.wiro.ai/v1";
var regions = new[] { "eu-north1", "eu-south1" }; // Wiro's servers in the EU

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

// 1. Read the list and keep the models that have only these regions
var list = await Call("/Tool/Regions", new { });
var models = list.GetProperty("models").EnumerateArray()
    .Where(m => m.GetProperty("regions").EnumerateArray().All(id => regions.Contains(id.GetString())))
    .ToList();
if (models.Count == 0)
    throw new Exception("No model found");
foreach (var m in models)
    Console.WriteLine($"{m.GetProperty("cleanslugowner")}/{m.GetProperty("cleanslugproject")} {m.GetProperty("regions")}");

// 2. Save them as the only models this API key can run
var saved = await Call("/ModelAccess/Set", new
{
    scope = "project",
    target = "48211",
    access = "block",
    models = models.Select(m => new { model = m.GetProperty("modelid").GetString(), access = "allow" })
});
Console.WriteLine($"Rule: {saved.GetProperty("rule").GetProperty("guid")}");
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
	"strings"
)

const (
	apiKey  = "YOUR_API_KEY" // its project needs Full Access
	baseURL = "https://api.wiro.ai/v1"
)

// Wiro's servers in the EU
var regions = map[string]bool{"eu-north1": true, "eu-south1": true}

type model struct {
	ID      string   `json:"modelid"`
	Owner   string   `json:"cleanslugowner"`
	Project string   `json:"cleanslugproject"`
	Regions []string `json:"regions"`
}

type answer struct {
	Result bool            `json:"result"`
	Errors json.RawMessage `json:"errors"`
	Models []model         `json:"models"`
	Rule   struct {
		GUID string `json:"guid"`
	} `json:"rule"`
}

func call(path string, body map[string]any) answer {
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

func onlyIn(ids []string) bool {
	for _, id := range ids {
		if !regions[id] {
			return false
		}
	}
	return true
}

func main() {
	// 1. Read the list and keep the models that have only these regions
	var allowed []map[string]string
	for _, m := range call("/Tool/Regions", map[string]any{}).Models {
		if onlyIn(m.Regions) {
			fmt.Printf("%s/%s %s\n", m.Owner, m.Project, strings.Join(m.Regions, " "))
			allowed = append(allowed, map[string]string{"model": m.ID, "access": "allow"})
		}
	}
	if len(allowed) == 0 {
		log.Fatal("No model found")
	}

	// 2. Save them as the only models this API key can run
	saved := call("/ModelAccess/Set", map[string]any{
		"scope":  "project",
		"target": "48211",
		"access": "block",
		"models": allowed,
	})
	fmt.Println("Rule:", saved.Rule.GUID)
}
```

### Swift

```swift
import Foundation

let apiKey = "YOUR_API_KEY" // its project needs Full Access
let baseUrl = "https://api.wiro.ai/v1"
let regions: Set<String> = ["eu-north1", "eu-south1"] // Wiro's servers in the EU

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

// 1. Read the list and keep the models that have only these regions
let list = try await call("/Tool/Regions", [:])
let models = (list["models"] as? [[String: Any]] ?? []).filter { model in
    regions.isSuperset(of: model["regions"] as? [String] ?? [])
}
guard !models.isEmpty else { fatalError("No model found") }
for model in models {
    let owner = model["cleanslugowner"] as? String ?? ""
    let project = model["cleanslugproject"] as? String ?? ""
    print("\(owner)/\(project)", (model["regions"] as? [String] ?? []).joined(separator: " "))
}

// 2. Save them as the only models this API key can run
let saved = try await call("/ModelAccess/Set", [
    "scope": "project",
    "target": "48211",
    "access": "block",
    "models": models.map { ["model": $0["modelid"] as? String ?? "", "access": "allow"] }
])
print("Rule: \((saved["rule"] as? [String: Any])?["guid"] as? String ?? "")")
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
val regions = setOf("eu-north1", "eu-south1") // Wiro's servers in the EU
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
    // 1. Read the list and keep the models that have only these regions
    val models = call("/Tool/Regions", emptyMap()).getAsJsonArray("models")
        .map { it.asJsonObject }
        .filter { model -> model.getAsJsonArray("regions").all { it.asString in regions } }
    check(models.isNotEmpty()) { "No model found" }
    models.forEach {
        println("${it.get("cleanslugowner").asString}/${it.get("cleanslugproject").asString} ${it.get("regions")}")
    }

    // 2. Save them as the only models this API key can run
    val saved = call(
        "/ModelAccess/Set",
        mapOf(
            "scope" to "project",
            "target" to "48211",
            "access" to "block",
            "models" to models.map { mapOf("model" to it.get("modelid").asString, "access" to "allow") }
        )
    )
    println("Rule: ${saved.getAsJsonObject("rule").get("guid").asString}")
}
```

### Dart

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

const apiKey = 'YOUR_API_KEY'; // its project needs Full Access
const baseUrl = 'https://api.wiro.ai/v1';
const regions = {'eu-north1', 'eu-south1'}; // Wiro's servers in the EU

Future<Map<String, dynamic>> call(String path, Map<String, dynamic> body) async {
  final response = await http.post(
    Uri.parse('$baseUrl$path'),
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': apiKey,
    },
    body: jsonEncode(body),
  );
  final data = jsonDecode(utf8.decode(response.bodyBytes)) as Map<String, dynamic>;
  if (data['result'] != true) {
    throw Exception('$path was refused: ${data['errors']}');
  }
  return data;
}

Future<void> main() async {
  // 1. Read the list and keep the models that have only these regions
  final list = await call('/Tool/Regions', {});
  final models = [
    for (final m in list['models'])
      if ((m['regions'] as List).every(regions.contains)) m
  ];
  if (models.isEmpty) throw Exception('No model found');
  for (final m in models) {
    print('${m['cleanslugowner']}/${m['cleanslugproject']} ${m['regions'].join(' ')}');
  }

  // 2. Save them as the only models this API key can run
  final saved = await call('/ModelAccess/Set', {
    'scope': 'project',
    'target': '48211',
    'access': 'block',
    'models': [
      for (final m in models) {'model': m['modelid'], 'access': 'allow'}
    ],
  });
  print('Rule: ${saved['rule']['guid']}');
}
```
