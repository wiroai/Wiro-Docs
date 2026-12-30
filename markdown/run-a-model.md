# Run a Model

Execute any AI model with a single API call and get real-time updates.

## **POST** /Run/{owner-slug}/{model-slug}

Starts an AI model run. The endpoint accepts model-specific parameters and returns a **task ID** you can use to track progress via [polling](/docs/tasks), [WebSocket](/docs/websocket), or **webhook** by providing a `callbackUrl` parameter, and Wiro will POST the result to your URL when the task completes.

If you want one HTTP request to wait for the finished task, use
[POST /Run/{owner}/{model}/sync](#run-sync) on this same API host. For OpenAI or Anthropic LLM protocols, see the
[Direct LLM Gateway](/docs/completions-api).

## Content Types

### JSON (application/json)

Use JSON for text-based inputs: prompts, configuration, numeric parameters. This is the default and most common format.

### Multipart (multipart/form-data)

Use multipart when the model requires **file inputs** (images, audio, documents). Include files as form fields and other parameters as text fields.

## Request Parameters

Parameters vary by model. Use the [/Tool/Detail](/docs/models) endpoint to discover which parameters a model accepts. The following optional parameters apply to all runs:

#### Common Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `callbackUrl` | string | No | URL to receive a POST webhook when the task completes. It must be a public `http(s)` address: a host that is, or resolves to, a private, loopback or link-local address, or whose name does not resolve when the task ends, gets no webhook. The task still runs, and `Task/Detail` returns its result. A 2xx answer within 30 seconds counts as delivered; see [Webhook Callback](/docs/model-parameters#callback-url) for retries, repeats and redirects. |
| `projectid` | string | No | Override the default project for billing (if you have multiple projects) |
| `piiprotection` | string | No | Text models, and models whose form has a textarea. How much of the run's personal data stays away from the model: `"off"`, `"ai"`, `"client"` or `"live"`. Left out, the run goes at `"off"`. When a [PII Protection rule](/docs/pii-protection#pii-protection-rules) covers a run of a text model, the run goes at the rule's level at least: `"ai"` for a run made with an API key. In a form, send the same word. `true` and `false` are refused. See [PII Protection](/docs/run-a-model#run-pii-protection). |
| `piimap` | array or string | No | With `"ai"` only: the placeholders your app already put in the text, as `{ placeholder, kind, value }` entries (in a form, a JSON string). Refused at `"client"` and `"live"`. See [PII Protection](/docs/run-a-model#run-pii-protection). |
| `piinew` | array or string | No | With `"client"` and `"live"` only: the placeholders your client put in the text, as a JSON array such as `["[PERSON_1]", "[EMAIL_2]"]`, with no values, at most 200 (in a form, a JSON string). See [PII Protection](/docs/run-a-model#run-pii-protection). |

> **Client and project codes.** In a team that keeps [client and project codes](/docs/spend-limits#codes), send one of them in the `x-wiro-code` header to say which client or project the run is for. The task returns it as `code`. A code the list doesn't have is refused with error code `90` before a task starts.

> **URL inputs must be public too.** When you send a file input as a URL, Wiro downloads the file itself, so the URL must be a public `http(s)` address, and so must every address it redirects to. A host that is, or resolves to, a private, loopback or link-local address isn't fetched. When Wiro cannot download a URL input, for this or any other reason, the Run is refused before a task starts and nothing is charged. Most of these refusals name the input and say why; see [Run Errors](/docs/error-reference#error-run).

## Response

A successful run returns a task ID and a WebSocket access token:

```json
{
  "result": true,
  "errors": [],
  "taskid": "2221",
  "socketaccesstoken": "eDcCm5yyUfIvMFspTwww49OUfgXkQt"
}
```

## PII Protection

A text model can do its work without seeing the personal data in a run. Send `piiprotection` with a level and Wiro swaps each personal value in the run's text for a placeholder such as `[PERSON_1]` or `[EMAIL_2]` before the task is stored or sent on. The model reads and writes placeholders. The level says who keeps the values:

See [PII Protection](https://wiro.ai/docs/pii-protection) for where your data is at each level, with an image model example.

Task/Detail, Task/List, `/sync` and the callback tag a protected task with the level it took: `"piiprotection": "ai"`, `"client"` or `"live"`. Any other task leaves the field out.

- `"off"`: nothing is hidden. A run that leaves the field out goes at `"off"`. A run of a text model that a [PII Protection rule](/docs/pii-protection#pii-protection-rules) covers goes at `"ai"` instead.
- `"ai"`: the model reads `[KIND_N]` placeholders. Wiro keeps the values encrypted and fills them back in when you read the task.
- `"client"`: the model reads placeholders and Wiro keeps no value. Your own client masks the text before sending, keeps the values and fills them into what it shows.
- `"live"`: like `"client"`, but your client keeps the values only while its page is open, so a reload shows placeholders.

- Models: those whose [Tool/Detail](/docs/models#model-detail) answer has `piiprotection: true`. Any other model refuses a level above `"off"` before a task exists.
- What is checked: the model's `text` and `textarea` inputs, except one that holds only a URL, and the text in `messages` and `toolOutputs`. Files and pictures go to the model as they are.
- Names and addresses are checked in up to 100,000 new characters a run, the newest text first: in a chat sent whole on every turn, the turns checked before are not counted again and keep their placeholders. `piiwarning` says so when a run has more. Emails, phone numbers and ID, card and account numbers are checked in all of it. A run with more than 2,000,000 characters of text is refused.
- A number in a tool call's arguments or result that is personal data goes to the model as a quoted placeholder and comes back as a string: `{"phone": 5321234567}` becomes `{"phone": "[PHONE_1]"}`.
- At `"ai"`, the values come back to the account or team that ran the task: in Task/Detail, Task/List, the task's WebSocket messages, [`/sync`](/docs/run-a-model#run-sync) and the `callbackUrl` webhook. Anything else that reads the task keeps the placeholders. At `"client"` and `"live"` Wiro holds no value, so all of those carry placeholders and your client fills them in.
- A turn that continues a run, by `session_id` or `previousTaskToken`, gives the same value the same placeholder at `"ai"`.
- Each turn asks for protection itself: unless a rule covers your runs, send `piiprotection` with the level on every turn, a `previousTaskToken` turn with `toolOutputs` included, or that turn's text reaches the model as it is. A protected run's task has `piiprotection` set to the level it took (`"ai"`, `"client"` or `"live"`) in Task/Detail, Task/List, `/sync` and the webhook.
- Left out or `"off"`, the run works as before, unless it is a run of a text model that a [PII Protection rule](/docs/pii-protection#pii-protection-rules) covers: then it goes at `"ai"`. A rule never lowers the level you send.

A protected run's answer adds `piiprotection` (the level applied, as a string), `piimasked` (how many different placeholders the run's text holds) and, when it applies, `piiwarning`:

```json
{
  "result": true,
  "errors": [],
  "taskid": "2222",
  "socketaccesstoken": "kT3pW8vLx2QmZr7NcY5aHd9FsJ4bGu",
  "piiprotection": "ai",
  "piimasked": 2
}
```

If your app already found the values, use `"ai"`, send the text with placeholders and list them in `piimap`, as `{ placeholder, kind, value }` entries: up to 200, of the 22 kinds [agent messages](/docs/agent-chat-integration#pii-protection) use. Wiro gives every value the run's own placeholder, so the numbers may change. In a multipart form, send `piiprotection` as the level word, such as `"ai"`, and `piimap` as a JSON string.

At `"client"` and `"live"`, `piimap` is refused: the values stay with you. Mask the text in your own client and send it with `piinew`, the placeholders you put in it, with no values. Wiro gives each placeholder its final name for the run and answers `piinames`, `{ provisional: final }`. If the text still holds personal data, Wiro masks it in transit, stores no value and hands the values back once in `piiadded`, as `{ placeholder, kind, value }` entries. Keep them: Wiro does not. The steps are in [PII Protection in your own client](/docs/agent-chat-integration#pii-client-and-live).

```json
{
  "result": true,
  "errors": [],
  "taskid": "2223",
  "socketaccesstoken": "mV6dR2xKp9TnQ4sLw8YhZc3GbJf7Ua",
  "piiprotection": "client",
  "piimasked": 2,
  "piinames": { "[PERSON_1]": "[PERSON_4821]" },
  "piiadded": [
    { "placeholder": "[EMAIL_17]", "kind": "EMAIL", "value": "ayse@example.com" }
  ]
}
```

A refused run has code `120` and nothing runs: `piiprotection must be off, ai, client or live` (`true` and `false` too), `piimap is invalid: <reason>` (also `piimap is invalid: PII Protection is off for this run` when the level is `"off"` and `piimap` has entries, and `piimap is invalid: at the client and live levels the values stay with the sender; send the masked text and piinew` at `"client"` and `"live"`), `piinew is invalid: <reason>` (also `piinew is invalid: piinew is for the client and live levels` at another level), `PII Protection works with text models and with models whose form has a textarea. Nothing was run.`, `PII Protection checks up to 2,000,000 characters of a run's text. Nothing was run.`, `PII Protection could not read this run's messages. Nothing was run.` and `PII Protection could not be applied, so nothing was run. Try again.`

## Direct LLM turns and tool calls

Models whose Tool Detail response includes the `llm-tool-call` category accept
seven optional ordinary model parameters on both asynchronous Run and `/sync`:
`messages`, `tools`, `tool_choice`, `parallel_tool_calls`, `response_format`,
`previousTaskToken`, and `toolOutputs`. `response_format` is present only on
models that declare it, and it uses the flat shape `{"type":"json_object"}` or
`{"type":"json_schema","name":"person","schema":{...}}`, not Chat's nested
`json_schema` wrapper. A mode the model does not declare is rejected at
`$.response_format.type` before the task is created. Tool Detail marks them
`advanced: true` only to place them in the Advanced section of catalog-driven
UIs; they use the same `parameters` object and Run transport as every other
model parameter.
Send JSON values directly, and use exactly one of `prompt` or non-empty
`messages` on a first turn.

```json
{
  "messages": [{
    "role": "user",
    "content": "What is the weather in Paris?"
  }],
  "tools": [{
    "type": "function",
    "function": {
      "name": "get_weather",
      "description": "Return current weather for a city",
      "parameters": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"],
        "additionalProperties": false
      },
      "strict": true
    }
  }],
  "tool_choice": "auto",
  "parallel_tool_calls": true,
  "session_id": "weather-session-1"
}
```

```js
// Node.js
const response = await fetch(
  "https://api.wiro.ai/v1/Run/claude/fable-5/sync",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": process.env.WIRO_API_KEY
    },
    body: JSON.stringify({
      messages: [{
        role: "user",
        content: "What is the weather in Paris?"
      }],
      tools: [{
        type: "function",
        function: {
          name: "get_weather",
          parameters: {
            type: "object",
            properties: { city: { type: "string" } },
            required: ["city"]
          }
        }
      }],
      tool_choice: "auto",
      parallel_tool_calls: true,
      session_id: "weather-session-1",
    })
  }
);
```

Wiro never executes caller-defined tools. A tool request is returned in
`outputs[].content.segments` as its own ordered timeline item. Function calls
use `arguments`, custom grammar/free-form calls use `input`, and both include
stable `id`, `call_id`, `name`, and `status` fields. Execute a call only when
its status is `completed` and the turn's `finishreason` is `tool_calls`;
`incomplete` calls may contain truncated input and must never be executed.

The same structured LLM fields appear in three response locations:

- WebSocket `task_output`: `message.segments` is the live cumulative snapshot;
  final-only metadata may be absent while generation is still running.
- WebSocket `task_postprocess_end`: `message[].content` contains the persisted
  final output.
- Task Detail and non-streaming `/sync`:
  `tasklist[0].outputs[].content` contains the persisted final output.

Inside that content:

- `segments` is the authoritative ordered text/tool-call timeline.
- `finishreason` explains why generation stopped: `stop`, `tool_calls`,
  `length`, `content_filter`, or `error`. Handle `length`, `content_filter`,
  and `error` as non-normal model completion.
- `usage` contains normalized token and server-tool counters. `input_tokens`
  includes cache reads and cache writes; `output_tokens` includes reasoning;
  and `total_tokens` is exactly `input_tokens + output_tokens`. Therefore, do
  not add detail counters to the total. Optional `input_tokens_details` can
  include `cached_tokens`, `cache_write_tokens`, five-minute and one-hour cache
  write subsets, and text/audio/image/video counters. Optional
  `output_tokens_details` can include reasoning, text/audio/image/video, and
  accepted/rejected prediction counters. Optional `server_tool_use` contains
  request counts rather than tokens. Providers omit unsupported counters.
  There is no cached-output counter because prompt caching applies to input
  context, not previously generated output.
  `usage` is informational and is used by protocol-compatible LLM responses;
  use the task-level `chargedcost` for the actual billed amount.
- `warnings` is present only when an input was changed so the model could read
  it: an array with one sentence per change, such as a long recording cut to
  its first minutes. It is never part of the answer.

For a final `llm-tool-call` result, rely on `pexit: "0"` and require
`finishreason`. Structured-output validation failures set a non-zero `pexit`.

```json
{
  "segments": [{
    "type": "function_call",
    "id": "fc_01",
    "call_id": "call_01",
    "name": "get_weather",
    "arguments": "{\"city\":\"Paris\"}",
    "status": "completed"
  }],
  "finishreason": "tool_calls",
  "usage": {
    "input_tokens": 84,
    "input_tokens_details": {
      "cached_tokens": 24,
      "cache_write_tokens": 8,
      "cache_write_5m_tokens": 8,
      "text_tokens": 84
    },
    "output_tokens": 21,
    "output_tokens_details": {
      "reasoning_tokens": 9,
      "text_tokens": 21
    },
    "total_tokens": 105,
    "server_tool_use": {
      "web_search_requests": 1
    }
  }
}
```

For tool-output continuation, execute the tool in your application and send
another Run request with the first request's returned `socketaccesstoken` as
`previousTaskToken`, the same `session_id`, and one matching entry in
`toolOutputs` for every executed call. Do not send `prompt`, `messages`,
`tools`, `tool_choice`, `parallel_tool_calls`, or `response_format` on this
continuation. `prompt`, `messages`, `tools`, `tool_choice` and
`response_format` are rejected outright; `parallel_tool_calls` is ignored. The
tools, tool choice, and
response format stored with the first turn are reapplied automatically, so a
JSON contract set on the first turn still holds after the tool round-trip.

```json
{
  "previousTaskToken": "task-token",
  "toolOutputs": [{
    "call_id": "call_01",
    "output": {
      "temperature_c": 12,
      "condition": "rain"
    }
  }],
  "session_id": "weather-session-1"
}
```

### Stateful turn continuation

A chat continues through its `session_id`. After a turn that ended with an
answer, run the same model again with the same `session_id` and the next
`prompt`. Wiro keeps the earlier turns of the session for 30 days, or for less
when a [Data Retention](/docs/data-retention#data-retention-conversations) rule
covers them; some chat models also need the same `user_id` on every turn (see
[LLM & Chat Streaming](/docs/llm-chat-streaming)). Send the same `session_id`
on every turn, the first one included, and leave `previousTaskToken` out.

```json
{
  "prompt": "Give me one concrete example.",
  "session_id": "weather-session-1"
}
```

`previousTaskToken` belongs to the tool-call round trip above: together with
`toolOutputs`, it continues a turn whose `finishreason` is `tool_calls`, using
the `socketaccesstoken` of that completed task from the same project, model and
session. After a plain prompt turn, a request that sends `previousTaskToken`
with the next `prompt` is refused with code `122` ("The previous task state for
this conversation is no longer available."). Send the same `session_id` and the
next `prompt` instead. A tool-call round trip gets the same code when a
[Data Retention](/docs/data-retention#data-retention-conversations) rule has
deleted one of its earlier turns.

For OpenAI-compatible clients, `previous_response_id` remains the preferred
public field on `/v1/responses`; do not send `previousTaskToken` to that
endpoint. Direct asynchronous Run and `/sync` clients use `previousTaskToken`.

For cumulative SSE or WebSocket snapshots, replace the previous `segments`
array. Do not append the complete array again. A call can move from
`in_progress` to `completed` while keeping the same IDs. The final
`pexit: "0"` remains the success indicator.

<a id="run-sync"></a>

## **POST** /Run/{owner-slug}/{model-slug}/sync

Wait for any finite model on `https://api.wiro.ai/v1`. This starts the same
billed task as asynchronous Run, then returns final Task Detail JSON or streams
generic task events. It is not an OpenAI or Anthropic protocol. Training and
realtime models are rejected.

```bash
curl -X POST \
  "https://api.wiro.ai/v1/Run/claude/fable-5/sync" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "prompt": "Reply with one concise sentence about Türkiye.",
    "session_id": "fable-sync-example",
    "effort": "medium",
    "webSearch": "false",
    "maxOutputTokens": 128
  }'
```

Without streaming, the request stays open and returns Task Detail-compatible
JSON. Check `tasklist[0].pexit`; `"0"` means the model task succeeded. For LLM
tasks, `outputs` contains the structured result and `debugoutput` contains
merged plain text.

```json
{
  "result": true,
  "total": "1",
  "tasklist": [{
    "id": "2221",
    "status": "task_postprocess_end",
    "pexit": "0",
    "outputs": []
  }],
  "errors": []
}
```

A run at a [PII Protection](/docs/run-a-model#run-pii-protection) level above
`"off"` also returns its PII result at the top level of the JSON, timeouts and
errors included, as Run's own answer does: `piiprotection`, `piimasked` and,
when they apply, `piiwarning`, `piinames` and `piiadded`. A stream sends them
in its `start` event. That event also has the run's `keepseconds` and
`erasetime`, which say how long its content is kept (see
[Data Retention](/docs/data-retention#data-retention-fields)).

Add `?stream=true` or send `Accept: text/event-stream` for named generic
events: `start`, cumulative task snapshots as `task_output`, a final `done`,
and periodic `: keep-alive` comments. Generic SSE does not use `[DONE]`. LLM
`task_output` events contain one ordered `segments` array. Text items use
`thinking` or `answer`; tool items use `function_call` or `custom_tool_call`.

```text
event: task_output
data: {
  "id": "2221",
  "status": "task_output",
  "pexit": null,
  "segments": [
    { "type": "thinking", "text": "Checking the constraints..." },
    { "type": "answer", "text": "Here is the result." }
  ]
}
```

Each LLM `segments` value is the full accumulated ordered snapshot, not only
the latest delta. Replace your previously stored segment list with each event
instead of appending the whole array again. While generation is active, the
final item's `text`, `arguments`, or `input` grows in place as chunks arrive;
render each snapshot immediately instead of waiting for `done`. A new item is
added when the output phase changes. Render `thinking` items as optional
reasoning progress, `answer` items as the model response, and tool items as
application-executed calls. The final `done` event contains Task
Detail-compatible JSON; inspect `tasklist[0].pexit` to determine success.

```bash
curl -N -X POST \
  "https://api.wiro.ai/v1/Run/claude/fable-5/sync?stream=true" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Accept: text/event-stream" \
  -d '{
    "prompt": "Reply with one concise sentence about Türkiye.",
    "session_id": "fable-stream-example",
    "effort": "medium",
    "webSearch": "false",
    "maxOutputTokens": 128
  }'
```

Disconnecting or reaching the 40-minute wait timeout ends only the synchronous
wait; the task keeps running. A non-streaming timeout returns HTTP `504` with
`taskid` and `socketaccesstoken` so you can resume tracking it through Task
Detail or WebSocket. Only `task_postprocess_end` and `task_cancel` close the
wait. `task_error` does not close a task. Errors use Wiro's `result`/`errors`
envelope. Sync is an additional execution method; asynchronous Run remains
unchanged.

```text
/v1/Run/{owner-slug}/{model-slug}/sync?stream=true
```

OpenAI Chat/Responses, Anthropic Messages, and Cursor clients belong on
`https://llm.wiro.ai`. See the [Direct LLM Gateway](/docs/completions-api).

## Full Flow

The typical workflow after calling the Run endpoint:

1. **Run**: call `POST /Run/{owner-slug}/{model-slug}` and receive a task ID
2. **Track**: connect via WebSocket or poll `POST /Task/Detail`
3. **Receive**: get outputs as the model produces them (streaming or final)
4. **Complete**: task reaches `task_postprocess_end`; verify `pexit: "0"` and
   read its outputs

For real-time streaming, use the WebSocket connection with the `socketaccesstoken` returned in the run response. For simpler integrations, poll the Task Detail endpoint every few seconds.

When a [Data Retention](/docs/data-retention) rule covers the run, read the result before its time is up. [Read a Result in Time](/docs/data-retention#data-retention-read-in-time) lists the ways that always give you the whole result.

Take each file's `url` from the answer as it is. It begins with `https://cdn1.wiro.ai/`, or with `https://api.wiro.ai/v1/File/` for a file [stored in Istanbul](/docs/data-storage#data-storage-links). If your program checks where a link leads, allow both.

## Code Examples

### curl (JSON)

```bash
# Run a model with JSON body
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "prompt": "A futuristic city at sunset",
    "negative_prompt": "blurry, low quality",
    "width": 1024,
    "height": 1024
  }'
```

### curl (Multipart)

```bash
# Run a model with file input (multipart)
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "image=@/path/to/photo.jpg" \
  -F "scale=4"
```

### Python

```python
import requests

headers = {
    "x-api-key": "YOUR_API_KEY",
    "Content-Type": "application/json"
}

# JSON request
response = requests.post(
    "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}",
    headers=headers,
    json={
        "prompt": "A futuristic city at sunset",
        "negative_prompt": "blurry, low quality",
        "width": 1024,
        "height": 1024
    }
)
data = response.json()
task_id = data["taskid"]
socket_token = data["socketaccesstoken"]
print(f"Task ID: {task_id}")

# Multipart request (file upload)
files = {"image": open("photo.jpg", "rb")}
form_data = {"scale": "4"}
resp_multi = requests.post(
    "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}",
    headers={"x-api-key": "YOUR_API_KEY"},
    files=files,
    data=form_data
)
```

### Node.js

```javascript
const axios = require('axios');
const FormData = require('form-data');
const fs = require('fs');

const headers = {
  'x-api-key': 'YOUR_API_KEY',
  'Content-Type': 'application/json'
};

// JSON request
const response = await axios.post(
  'https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}',
  {
    prompt: 'A futuristic city at sunset',
    negative_prompt: 'blurry, low quality',
    width: 1024,
    height: 1024
  },
  { headers }
);
const { taskid, socketaccesstoken } = response.data;
console.log('Task ID:', taskid);

// Multipart request (file upload)
const form = new FormData();
form.append('image', fs.createReadStream('photo.jpg'));
form.append('scale', '4');
const multiResp = await axios.post(
  'https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}',
  form,
  { headers: { 'x-api-key': 'YOUR_API_KEY', ...form.getHeaders() } }
);
```

### PHP

```php
<?php
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}");
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_HTTPHEADER, [
    "Content-Type: application/json",
    "x-api-key: YOUR_API_KEY"
]);
curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
    "prompt" => "A futuristic city at sunset",
    "negative_prompt" => "blurry, low quality",
    "width" => 1024,
    "height" => 1024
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
        prompt = "A futuristic city at sunset",
        negative_prompt = "blurry, low quality",
        width = 1024,
        height = 1024
    }),
    Encoding.UTF8, "application/json");

var response = await client.PostAsync(
    "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}", content);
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
        "prompt":          "A futuristic city at sunset",
        "negative_prompt": "blurry, low quality",
        "width":           1024,
        "height":          1024,
    })
    req, _ := http.NewRequest("POST",
        "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}",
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

let url = URL(string: "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}")!
var request = URLRequest(url: url)
request.httpMethod = "POST"
request.setValue("application/json",
    forHTTPHeaderField: "Content-Type")
request.setValue("YOUR_API_KEY",
    forHTTPHeaderField: "x-api-key")
request.httpBody = try! JSONSerialization.data(
    withJSONObject: [
        "prompt": "A futuristic city at sunset",
        "negative_prompt": "blurry, low quality",
        "width": 1024,
        "height": 1024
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
conn.setRequestProperty("x-api-key", "YOUR_API_KEY")
conn.doOutput = true
conn.outputStream.write("""{
    "prompt": "A futuristic city at sunset",
    "negative_prompt": "blurry, low quality",
    "width": 1024,
    "height": 1024
}""".toByteArray())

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
    'x-api-key': 'YOUR_API_KEY',
  },
  body: jsonEncode({
    'prompt': 'A futuristic city at sunset',
    'negative_prompt': 'blurry, low quality',
    'width': 1024,
    'height': 1024,
  }),
);
print(response.body);
```

### curl (Sync wait)

```bash
# Wait for a finite model on api.wiro.ai
curl -X POST "https://api.wiro.ai/v1/Run/claude/fable-5/sync" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "prompt": "Reply with one concise sentence about Türkiye.",
    "session_id": "fable-sync-example",
    "effort": "medium",
    "webSearch": "false",
    "maxOutputTokens": 128
  }'
```

### curl (Sync SSE)

```bash
curl -N -X POST "https://api.wiro.ai/v1/Run/claude/fable-5/sync?stream=true" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Accept: text/event-stream" \
  -d '{
    "prompt": "Reply with one concise sentence about Türkiye.",
    "session_id": "fable-stream-example",
    "effort": "medium",
    "webSearch": "false",
    "maxOutputTokens": 128
  }'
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
