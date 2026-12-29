# Models

Browse and discover AI models available on the Wiro platform.

## **POST** /Tool/List

Returns a paginated list of available models. Filter by categories, search by name, and sort results.

#### Request Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `start` | string | No | Offset for pagination (default: "0") |
| `limit` | string | No | Number of results to return (default: "20") |
| `search` | string | No | Search query to filter models by name |
| `sort` | string | No | Sort field: id, relevance |
| `order` | string | No | Sort direction: ASC or DESC |
| `categories` | string[] | No | Filter by categories (e.g. image-generation, llm, audio, video) |
| `tags` | string[] | No | Filter by tags |
| `slugowner` | string | No | Filter by model owner slug |
| `hideworkflows` | boolean | No | Hide workflow models from results (recommended: true) |
| `summary` | boolean | No | Return summarized model data (recommended for listings) |

### Response

```json
{
  "result": true,
  "errors": [],
  "total": 2,
  "tool": [
    {
      "id": "1611",
      "title": "Virtual Try-on",
      "slugowner": "wiro",
      "slugproject": "Virtual Try-On",
      "cleanslugowner": "wiro",
      "cleanslugproject": "virtual-try-on",
      "description": "Integrate the Wiro Virtual Try-On API...",
      "image": "https://cdn.wiro.ai/uploads/models/...",
      "computingtime": "10 seconds",
      "categories": ["tool", "image-to-image", "image-editing"],
      "regions": ["provider-others"],
      "tags": [],
      "marketplace": 1,
      "onlymembers": "1",
      "averagepoint": "5.00",
      "commentcount": "1",
      "dynamicprice": "[{\"inputs\":{},\"price\":0.09,\"priceMethod\":\"per-run\"}]",
      "taskstat": {
        "runcount": 672,
        "successcount": "254",
        "errorcount": "198",
        "lastruntime": "1774007585"
      }
    }
  ]
}
```

## **POST** /Tool/Detail

Returns full details for a specific model, including its input parameters, pricing, categories, and configuration.

#### Request Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `slugowner` | string | Yes | Model owner slug (e.g. google) |
| `slugproject` | string | Yes | Model project slug (e.g. nano-banana) |
| `summary` | boolean | No | Return summarized data |

### Response

```json
{
  "result": true,
  "errors": [],
  "tool": [{
    "id": "1562",
    "title": "Nano Banana API: Create Mobile & Web Apps with Nano Banana",
    "slugowner": "google",
    "slugproject": "nano-banana",
    "cleanslugowner": "google",
    "cleanslugproject": "nano-banana",
    "description": "Google's Gemini 2.5 Flash Image Preview, also known as Nano Banana, model for text-to-image and image-to-image generation.",
    "image": "https://cdn.wiro.ai/uploads/models/google-nano-banana-cover.webp",
    "computingtime": "10 seconds",
    "readme": "Google's Gemini 2.5 Flash Image Preview model for text-to-image and image-to-image generation.",
    "categories": ["image-to-image", "text-to-image", "image-editing"],
    "regions": ["provider-others"],
    "parameters": [
      {
        "title": "",
        "subtitle": "",
        "items": [
          { "id": "inputImage", "type": "combinefileinput", "required": false, "advanced": false },
          { "id": "prompt", "type": "textarea", "required": true, "advanced": false },
          { "id": "temperature", "type": "float", "required": false, "advanced": true },
          { "id": "aspectRatio", "type": "select", "required": false, "advanced": true },
          { "id": "safetySetting", "type": "select", "required": false, "advanced": true }
        ]
      }
    ],
    "inspire": [
      { "prompt": "Create a Spider Man image flying over Warsaw", "inputImage": "" }
    ],
    "samples": [
      {
        "outputs": [
          {
            "url": "https://cdn.wiro.ai/uploads/models/google-nano-banana-sample-16.webp",
            "name": "google-nano-banana-sample-16.webp",
            "width": 1024,
            "height": 1024
          }
        ],
        "inputs": {
          "prompt": "Write ‘Happy New Year’ on the blackboard",
          "inputImage": "https://cdn.wiro.ai/uploads/sampleinputs/google-nano-banana_input_1.jpg"
        },
        "inputSizes": {
          "https://cdn.wiro.ai/uploads/sampleinputs/google-nano-banana_input_1.jpg": { "width": 853, "height": 853 }
        }
      }
    ],
    "tags": ["google"],
    "marketplace": 1,
    "onlymembers": "1",
    "dynamicprice": [{ "inputs": {}, "price": 0.039, "priceMethod": "per-output-file" }],
    "averagepoint": "4.38",
    "commentcount": "10",
    "ratedusercount": "8",
    "taskstat": {
      "runcount": "531554",
      "successcount": "510396",
      "errorcount": "21240",
      "lastruntime": "1789217220"
    },
    "seotitle": "Nano Banana API: Create Mobile & Web Apps with Nano Banana",
    "seodescription": null
  }]
}
```

A model that takes [PII Protection](/docs/run-a-model#run-pii-protection) on Run (a text model, or a model whose form has a textarea) also has `"piiprotection": true`. Other models leave the field out.

`discount` is the percent that comes off a model's prices for you, or `null`: with an API key your own discounts count too, without one only those open to everyone. `dynamicprice`, `approximatelycost` and `cps` are list prices, before it (see [Discounts](/docs/pricing#pricing-discounts)).

A model being retired has `retiretime`: the Unix time in seconds (UTC) from which it refuses new runs and leaves the catalog; it is `null` for any other model. When the retirement names a model to use instead, and that model is in the public catalog and is not being retired itself, `successorid` is its id and `successor` gives it: `modelid`, `title`, `slugowner`, `slugproject`, `cleanslugowner` and `cleanslugproject`. Otherwise `successorid` is `null` and `successor` is left out. A model with a scheduled price change has `pricechange`, in the shape [Tool/Changes](/docs/models#model-changes) lists it; other models leave it out.

`regions`, on Tool/List and Tool/Detail, holds the ids of the regions a model runs in, such as `["provider-us-central1"]`. [Tool/Regions](/docs/models#model-regions) gives each region's name and place.

### Samples

Each item in `samples` is one sample run from the model page, in the order the page shows them: the files the run produced and the inputs it was sent, with the size of each picture and clip. `Tool/List` returns `samples` in the same shape.

| Field | Type | Description |
|---|---|---|
| `outputs` | array | The files the run produced. Each has a `url` and a `name`, and a picture or a clip also its `width` and `height` in pixels when they could be read. The name is usually the file name in the URL; an output that keeps its run's file name, such as a JSON output stored as a `.txt` file, carries that name. |
| `inputs` | object | The parameters the run was sent, keyed by parameter `id`, with file inputs as URLs. `{}` when they are not known. |
| `inputSizes` | object | The size in pixels of each picture and clip in `inputs`, keyed by its URL: `{ "width": 853, "height": 853 }`. Left out when none could be read. |
| `task` | string | The id of the run the sample came from, when known. Left out otherwise. |

## **POST** /Tool/Changes

Returns the public list of model changes: the models being retired and the price changes scheduled on models or made in the last 90 days. The same list is on [wiro.ai/product/model-changes](https://wiro.ai/product/model-changes). It takes no parameters and needs no API key, and every caller gets the same answer. Only models in the public catalog are listed.

A price change goes by when a run starts: a run that starts before `effectivetime` pays the old price, and a run that starts from then pays the new one. A price can go down as well as up. From `retiretime` a model refuses new runs and leaves the catalog. Before a change takes effect, people who ran the model over the API or the LLM gateway in the last 7 days get an email with the old and the new prices, and with the percent that each price the run works out moves by; when a scheduled change is replaced, everyone who got the email about it also gets one about the new change; when a model is set to retire, everyone who ran it in the last 30 days gets an email with the date and the model to use instead.

### Response

```json
{
  "result": true,
  "errors": [],
  "retiring": [
    {
      "modelid": "1201",
      "title": "Video Model v1",
      "slugowner": "acme",
      "slugproject": "video-model-v1",
      "cleanslugowner": "acme",
      "cleanslugproject": "video-model-v1",
      "retiretime": 1798819200,
      "successor": {
        "modelid": "1450",
        "title": "Video Model v2",
        "slugowner": "acme",
        "slugproject": "video-model-v2",
        "cleanslugowner": "acme",
        "cleanslugproject": "video-model-v2"
      }
    }
  ],
  "pricechanges": [
    {
      "id": "12",
      "modelid": "1450",
      "title": "Video Model v2",
      "slugowner": "acme",
      "slugproject": "video-model-v2",
      "cleanslugowner": "acme",
      "cleanslugproject": "video-model-v2",
      "effectivetime": 1798473600,
      "status": "scheduled",
      "percent": 20,
      "direction": "increase",
      "prices": [
        { "inputs": { "resolution": "720p" }, "priceMethod": "per-run", "from": { "price": 0.3 }, "to": { "price": 0.36 } },
        { "inputs": { "resolution": "1080p" }, "priceMethod": "per-run", "from": { "price": 0.5 }, "to": { "price": 0.6 } }
      ],
      "rates": []
    },
    {
      "id": "13",
      "modelid": "1520",
      "title": "Chat Model",
      "slugowner": "acme",
      "slugproject": "chat-model",
      "cleanslugowner": "acme",
      "cleanslugproject": "chat-model",
      "effectivetime": 1798473600,
      "status": "scheduled",
      "percent": 25,
      "direction": "increase",
      "prices": [],
      "rates": [
        { "inputs": {}, "priceMethod": "reported-price", "percent": 25, "note": "Input: $0.625 per million tokens. Output: $3.125 per million tokens." }
      ]
    }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `retiring` | array | The models being retired, soonest first. Each has `modelid`, `title`, `slugowner`, `slugproject`, `cleanslugowner` and `cleanslugproject`, `retiretime` (Unix seconds, UTC: new runs are refused from then) and `successor`: the model to use instead, with the same model fields, or `null`. |
| `pricechanges` | array | The price changes: the scheduled ones, soonest first, then the ones made in the last 90 days, latest first. Each has the model fields above and the fields below. |
| `pricechanges[].id` | string | The change's id. |
| `pricechanges[].effectivetime` | number | Unix seconds (UTC) from which runs pay the new prices. |
| `pricechanges[].status` | string | `scheduled` (ahead) or `applied` (made). |
| `pricechanges[].percent` | number or null | The change in percent, such as `20` or `-10`, when each price that changes moved by it, give or take a tenth of the percent and at least half a percentage point (2.5 points for 25%); `null` when the prices were set one by one, or when rounding moved a price further from the percent than that. A new price keeps 5 significant digits. A new per-run price is at least $0.01, and is rounded to whole cents when that keeps it within the same margin. |
| `pricechanges[].direction` | string | `increase`, `decrease` or `mixed`. |
| `pricechanges[].prices` | array | Each price that changes: `inputs` (the settings it is for, as in `dynamicprice`; `{}` for a model with one price), `priceMethod` (see [Pricing](/docs/pricing)), `from` and `to` (each with `price` and, where the price has them, `priceExtra` and `priceInput`), and `note`, the option's new note (`""` when the change clears it), only when the change edits it. A model priced by run time has one row with `priceMethod` `per-run-second`. |
| `pricechanges[].rates` | array | Each price that the run works out and that changes: a price set when the run ends (`priceMethod` `reported-price`) or charged turn by turn in a live session (`per-realtime-turn`). Such a price has no number before a run, so the change gives the percent it moves by: `inputs`, `priceMethod`, `percent` (such as `25`) and `note`, the option's new note with its new rates (`""` when the change clears it), only when the change edits it. Empty when the change moves no such price. |

## **POST** /Tool/Regions

Returns where each model runs: the regions, and every model in the public catalog with the regions it runs in. The same list is on [wiro.ai/product/model-regions](https://wiro.ai/product/model-regions), where you can narrow a region's models by category or by search. It takes no parameters and needs no API key, and every caller gets the same answer.

In a region with `hostedby` `wiro`, a model runs on servers that Wiro operates. A region with `hostedby` `provider` is the region of the model provider's API that Wiro calls, and the provider may run a request elsewhere. A region says where a run goes, not where data is kept.

### Response

```json
{
  "result": true,
  "errors": [],
  "total": 2,
  "regions": [
    { "id": "ist", "name": "Istanbul", "location": "Türkiye", "hostedby": "wiro", "total": 1 },
    { "id": "eu-south1", "name": "EU South 1", "location": "Madrid, Spain", "hostedby": "wiro", "total": 1 },
    { "id": "provider-us-central1", "name": "US Central 1", "location": "Iowa, United States", "hostedby": "provider", "total": 1 }
  ],
  "models": [
    {
      "modelid": "1450",
      "title": "Video Model v2",
      "slugowner": "acme",
      "slugproject": "video-model-v2",
      "cleanslugowner": "acme",
      "cleanslugproject": "video-model-v2",
      "categories": ["text-to-video", "image-to-video"],
      "regions": ["provider-us-central1"]
    },
    {
      "modelid": "1530",
      "title": "Video Tool",
      "slugowner": "acme",
      "slugproject": "video-tool",
      "cleanslugowner": "acme",
      "cleanslugproject": "video-tool",
      "categories": ["video-to-video"],
      "regions": ["ist", "eu-south1"]
    }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `total` | number | How many models are listed. |
| `regions` | array | The regions that have a model: those where Wiro operates servers first, then the providers'. |
| `regions[].id` | string | The region's id, as `models[].regions` and a model's own `regions` name it. |
| `regions[].name` | string | Its name, such as `EU South 1`. |
| `regions[].location` | string or null | Where it is. `null` for `provider-others`: the models whose provider's API names no region. |
| `regions[].hostedby` | string | `wiro`: servers that Wiro operates. `provider`: the region of the model provider's API that Wiro calls. |
| `regions[].total` | number | How many models run there. A model with several regions counts in each. |
| `models` | array | The models. Each has `modelid`, `title`, `slugowner`, `slugproject`, `cleanslugowner`, `cleanslugproject`, `categories` and `regions`: the ids of the regions it runs in. |

## Model Browser

Browse available models interactively. Click on a model to see its details on the [Wiro model page](https://wiro.ai/models).

## Code Examples

### curl (List)

```bash
curl -X POST "https://api.wiro.ai/v1/Tool/List" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "start": "0",
    "limit": "20",
    "search": "stable diffusion",
    "sort": "id",
    "order": "DESC",
    "categories": ["image-generation"],
    "hideworkflows": true,
    "summary": true
  }'
```

### curl (Detail)

```bash
curl -X POST "https://api.wiro.ai/v1/Tool/Detail" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "slugowner": "google",
    "slugproject": "nano-banana"
  }'
```

### curl (Changes)

```bash
curl -X POST "https://api.wiro.ai/v1/Tool/Changes" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### curl (Regions)

```bash
curl -X POST "https://api.wiro.ai/v1/Tool/Regions" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Python

```python
import requests

headers = {
    "x-api-key": "YOUR_API_KEY",
    "Content-Type": "application/json"
}

# List models
list_resp = requests.post(
    "https://api.wiro.ai/v1/Tool/List",
    headers=headers,
    json={
        "start": "0",
        "limit": "20",
        "search": "stable diffusion",
        "categories": ["image-generation"],
        "hideworkflows": True,
        "summary": True
    }
)
models = list_resp.json()

# Get model detail
detail_resp = requests.post(
    "https://api.wiro.ai/v1/Tool/Detail",
    headers=headers,
    json={
        "slugowner": "google",
        "slugproject": "nano-banana"
    }
)
model = detail_resp.json()
```

### Node.js

```javascript
const axios = require('axios');

const headers = {
  'x-api-key': 'YOUR_API_KEY',
  'Content-Type': 'application/json'
};

// List models
const listResp = await axios.post(
  'https://api.wiro.ai/v1/Tool/List',
  {
    start: '0',
    limit: '20',
    search: 'stable diffusion',
    categories: ['image-generation'],
    hideworkflows: true,
    summary: true
  },
  { headers }
);
console.log(listResp.data);

// Get model detail
const detailResp = await axios.post(
  'https://api.wiro.ai/v1/Tool/Detail',
  { slugowner: 'google', slugproject: 'nano-banana' },
  { headers }
);
console.log(detailResp.data);
```

### PHP

```php
<?php
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, "https://api.wiro.ai/v1/Tool/List");
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_HTTPHEADER, [
    "Content-Type: application/json",
    "x-api-key: YOUR_API_KEY"
]);
curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
    "start" => "0",
    "limit" => "20",
    "search" => "stable diffusion",
    "categories" => ["image-generation"],
    "hideworkflows" => true,
    "summary" => true
]));
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$response = curl_exec($ch);
curl_close($ch);
echo $response;
```

### C#

```csharp
using var client = new HttpClient();
client.DefaultRequestHeaders.Add("x-api-key", "YOUR_API_KEY");

var content = new StringContent(
    JsonSerializer.Serialize(new {
        start = "0",
        limit = "20",
        search = "stable diffusion",
        categories = new[] { "image-generation" },
        hideworkflows = true,
        summary = true
    }),
    Encoding.UTF8, "application/json");

var response = await client.PostAsync(
    "https://api.wiro.ai/v1/Tool/List", content);
var result = await response.Content.ReadAsStringAsync();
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
    body, _ := json.Marshal(map[string]interface{}{
        "start":      "0",
        "limit":      "20",
        "search":     "stable diffusion",
        "categories":    []string{"image-generation"},
        "hideworkflows": true,
        "summary":       true,
    })
    req, _ := http.NewRequest("POST",
        "https://api.wiro.ai/v1/Tool/List",
        bytes.NewBuffer(body))
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("x-api-key", "YOUR_API_KEY")

    resp, _ := http.DefaultClient.Do(req)
    defer resp.Body.Close()
    data, _ := io.ReadAll(resp.Body)
    fmt.Println(string(data))
}
```

### Swift

```swift
import Foundation

let url = URL(string: "https://api.wiro.ai/v1/Tool/List")!
var request = URLRequest(url: url)
request.httpMethod = "POST"
request.setValue("application/json",
    forHTTPHeaderField: "Content-Type")
request.setValue("YOUR_API_KEY",
    forHTTPHeaderField: "x-api-key")
request.httpBody = try! JSONSerialization.data(
    withJSONObject: [
        "start": "0",
        "limit": "20",
        "search": "stable diffusion",
        "categories": ["image-generation"],
        "hideworkflows": true,
        "summary": true
    ])

let (data, _) = try await URLSession.shared
    .data(for: request)
print(String(data: data, encoding: .utf8)!)
```

### Kotlin

```kotlin
import java.net.HttpURLConnection
import java.net.URL

val url = URL("https://api.wiro.ai/v1/Tool/List")
val conn = url.openConnection() as HttpURLConnection
conn.requestMethod = "POST"
conn.setRequestProperty("Content-Type", "application/json")
conn.setRequestProperty("x-api-key", "YOUR_API_KEY")
conn.doOutput = true
conn.outputStream.write("""{
    "start": "0",
    "limit": "20",
    "search": "stable diffusion",
    "categories": ["image-generation"],
    "hideworkflows": true,
    "summary": true
}""".toByteArray())

val response = conn.inputStream.bufferedReader().readText()
println(response)
```

### Dart

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

final response = await http.post(
  Uri.parse('https://api.wiro.ai/v1/Tool/List'),
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': 'YOUR_API_KEY',
  },
  body: jsonEncode({
    'start': '0',
    'limit': '20',
    'search': 'stable diffusion',
    'categories': ['image-generation'],
    'hideworkflows': true,
    'summary': true,
  }),
);
print(response.body);
```

### Response (List)

```json
{
  "result": true,
  "errors": [],
  "total": 2,
  "tool": [{
    "id": "1611",
    "title": "Virtual Try-on",
    "slugowner": "wiro",
    "slugproject": "Virtual Try-On",
    "cleanslugowner": "wiro",
    "cleanslugproject": "virtual-try-on",
    "description": "Integrate the Wiro Virtual Try-On API...",
    "image": "https://cdn.wiro.ai/uploads/models/...",
    "categories": ["tool", "image-to-image", "image-editing"],
    "tags": [],
    "marketplace": 1,
    "dynamicprice": "[{\"inputs\":{},\"price\":0.09}]",
    "taskstat": { "runcount": 672, "successcount": "254" }
  }]
}
```

### Response (Detail)

```json
{
  "result": true,
  "errors": [],
  "tool": [{
    "id": "1562",
    "title": "Nano Banana API: Create Mobile & Web Apps with Nano Banana",
    "slugowner": "google",
    "slugproject": "nano-banana",
    "cleanslugowner": "google",
    "cleanslugproject": "nano-banana",
    "description": "Google's Gemini 2.5 Flash Image Preview, also known as Nano Banana, model for text-to-image and image-to-image generation.",
    "categories": ["image-to-image", "text-to-image", "image-editing"],
    "parameters": [{
      "title": "",
      "subtitle": "",
      "items": [
        { "id": "inputImage", "type": "combinefileinput", "required": false },
        { "id": "prompt", "type": "textarea", "required": true },
        { "id": "temperature", "type": "float", "required": false },
        { "id": "aspectRatio", "type": "select", "required": false },
        { "id": "safetySetting", "type": "select", "required": false }
      ]
    }],
    "inspire": [{ "prompt": "Create a Spider Man image flying over Warsaw", "inputImage": "" }],
    "samples": [{
      "outputs": [{ "url": "https://cdn.wiro.ai/uploads/models/google-nano-banana-sample-16.webp", "name": "google-nano-banana-sample-16.webp", "width": 1024, "height": 1024 }],
      "inputs": { "prompt": "Write ‘Happy New Year’ on the blackboard", "inputImage": "https://cdn.wiro.ai/uploads/sampleinputs/google-nano-banana_input_1.jpg" },
      "inputSizes": { "https://cdn.wiro.ai/uploads/sampleinputs/google-nano-banana_input_1.jpg": { "width": 853, "height": 853 } }
    }],
    "dynamicprice": [{ "inputs": {}, "price": 0.039, "priceMethod": "per-output-file" }],
    "averagepoint": "4.38",
    "taskstat": { "runcount": "531554", "successcount": "510396" },
    "seotitle": "Nano Banana API: Create Mobile & Web Apps with Nano Banana"
  }]
}
```
