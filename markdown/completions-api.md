# Direct LLM Gateway

Use Wiro LLMs through OpenAI Chat Completions, OpenAI Responses, and Anthropic
Messages.

OpenAI-compatible clients use base URL:

```text
https://llm.wiro.ai/v1
```

Clients that append `/v1` themselves, including Anthropic SDKs and Claude
Code, use origin `https://llm.wiro.ai`.

Asynchronous Run, Task, the original Wiro File API, and WebSocket remain on
`https://api.wiro.ai/v1` and `wss://socket.wiro.ai/v1`. The Direct LLM Gateway
also provides OpenAI/Anthropic-compatible `/v1/files` routes backed by that
same authenticated project storage.

The gateway uses the same Wiro task, project-access, team-policy, and billing
system as the Run API. Discover a model before calling it: supported
endpoints, parameters, modalities, tools, reasoning, and limits are
model-specific.

Direct LLM responses never expose Wiro Run/Sync `segments`. Each route returns
only its selected protocol's native JSON and streaming events: OpenAI Chat
chunks, OpenAI Responses events, or Anthropic Messages events. OpenClaw and Hermes receive the native transport they configure.

With `stream: true`, the stream opens as soon as the request is accepted, so
its first events do not mean the model has started writing. Answer text then
arrives while the model writes it, in small batches rather than one event per
token, and so does reasoning on the routes that return it. Tool calls, the
finish reason and usage arrive once the turn is complete. While the model
works, a `: keep-alive` comment arrives every 15 seconds. On Wiro-hosted
models, a turn that can call tools or asks for `json_object` output can arrive
in one batch at the end.

Model IDs use lowercase `owner/model` form. Do not send a provider-only model
name: discover the exact ID and protocol capabilities first.

## Choose an endpoint

- `POST /v1/Run/{owner}/{project}` remains the asynchronous task-creation
  endpoint on `api.wiro.ai`.
- `POST /v1/Run/{owner}/{project}/sync` is the generic finite-model wait on
  `api.wiro.ai`; see [Run a Model](/docs/run-a-model). It is not a Direct LLM
  protocol.
- `GET /v1/models` lists verified `llm-tool-call` models and needs no API key.
  The list is not filtered by [Model Access](/docs/model-access) rules; they
  apply when a model runs. `GET /v1/chat/models` is an equivalent compatibility
  alias.
- `GET /v1/models/{owner}/{model}` returns one model's exact gateway contract,
  also without a key.
- `POST`, `GET`, and `DELETE /v1/files` compatibility routes use the
  authenticated project's existing Wiro file storage.
- `POST /v1/chat/completions` uses OpenAI Chat JSON and SSE.
- `POST /v1/responses` uses OpenAI Responses JSON and official named SSE
  events.
- `POST /v1/messages` uses Anthropic Messages JSON and SSE.
- `POST /v1/messages/count_tokens` estimates Anthropic input tokens before a
  run.
- `GET /v1/generation?id=...` returns project-authorized generation metadata.

> **Separate methods:** `/sync` is a newly added generic wait method on
> `api.wiro.ai`; it does not replace asynchronous Run. Direct LLM routes remain
> separate on `llm.wiro.ai`.

The asynchronous Run route returns `taskid` and `socketaccesstoken` immediately;
retrieve its result through Task Detail, WebSocket, or a callback. The generic
`/sync` wait is an additional method on `api.wiro.ai`; it does not replace
asynchronous Run. Direct LLM routes remain separate on `llm.wiro.ai`.

Training and realtime models are not accepted by `/sync` or the direct LLM
gateway. Use their existing training or realtime APIs.

## Authentication

### Project credentials

Model discovery/detail, the protocol routes, and `/generation` all use
the authenticated project's credentials. Standard compatible clients should
send a project Bearer credential:

- API Key Only project:
  `Authorization: Bearer YOUR_API_KEY`
- Signature project:
  `Authorization: Bearer YOUR_API_KEY:YOUR_API_SECRET`

The Signature Bearer value may instead be the base64 encoding of
`YOUR_API_KEY:YOUR_API_SECRET`.

The same endpoints also accept `x-api-key` containing either `YOUR_API_KEY` or
`YOUR_API_KEY:YOUR_API_SECRET`. Direct LLM routes do not accept the Run API's
`x-nonce`/`x-signature` HMAC trio.

If `Authorization` and `x-api-key` are sent together, both must identify the
same complete project credential. A mismatched key or secret, or a malformed
credential in either header returns `401`; Wiro does not silently choose one credential
or fall back to another project.

Never expose a project key or secret in browser or mobile application code.

Anthropic Messages takes the credential in `x-api-key`, where Anthropic SDKs
send it, or in an `Authorization: Bearer` header. Send `YOUR_API_KEY` for an
API Key Only project or `YOUR_API_KEY:YOUR_API_SECRET` for a Signature project.
Generic `/sync` waits stay on `api.wiro.ai` and use normal Run headers.

### Key Access

The gateway works with the authenticated project's key, so the project's [Key
Access](/docs/projects#key-access) applies:

- **Full Access**: every route.
- **Run Access**: model discovery, the protocol routes, `/generation` and file
  uploads (`POST /v1/files`). Listing files, reading a file's metadata or
  content, deleting a file, and sending a gateway `file-...` ID in a request
  need Full Access: send a public HTTPS URL or base64 data instead.
- **Read Access**: model discovery, `/v1/messages/count_tokens`,
  `/generation`, and reading or deleting the project's stored responses
  (`GET` and `DELETE /v1/responses/{response_id}`), including those stored
  while the project had more access. A Read Access key can't generate or
  upload files.

A request the key's level does not allow gets HTTP `403` with type
`permission_error` (see [Errors](/docs/completions-api#gateway-errors)).

### Session identifier

`session_id` is the only public session field. It is optional on Chat
Completions and Anthropic Messages, and must contain
1 to 128 letters, digits, `.`, `_`, `:`, or `-`. Reuse the same value for related
turns. Wiro maps it to a project-scoped internal session; it does not replace
the protocol's normal client-history requirements. Responses uses
`previous_response_id` instead, and `/v1/messages/count_tokens` does not accept
`session_id`.

## Connect an agent

Point a compatible client at `llm.wiro.ai`. Use a project Bearer credential:
API Key Only projects send `YOUR_API_KEY`; Signature projects send
`YOUR_API_KEY:YOUR_API_SECRET`. Generic finite-model waits stay on
[Run a Model /sync](/docs/run-a-model).

Every client below needs the exact lowercase `owner/model` ID. Two places give
it to you:

- [The catalog, filtered to gateway models](https://wiro.ai/models?categories=llm-tool-call):
  browse them, open one, and copy the ID from its page.
- `GET /v1/models`: the same set as JSON. `GET /v1/models/{owner}/{model}`
  then reports that model's routes, modalities, tool support and token limits.

### Cursor

Cursor reaches the gateway through its OpenAI base URL override, which it
appends `/chat/completions` to. Point it at the normal `/v1` base.

1. **Open the model settings**: Command Palette (`Cmd+Shift+P`, `Ctrl+Shift+P`
   on Windows) → `Cursor Settings: Models`.
2. **View All Models**: the settings pane lists only the models Cursor ships
   with. `View All Models`, at the bottom, opens the full list where custom ones
   live.
3. **+ Add Custom Model**: type the exact lowercase `owner/model` ID. These are the same
   IDs VS Code takes, listed below. Repeat for each model you want. Cursor shows
   whatever you type in its picker, so a parenthesised label is read and
   discarded at either end: `(Wiro) claude/sonnet-5` and
   `claude/sonnet-5 (Wiro)` both resolve to `claude/sonnet-5`. Leading keeps
   every Wiro model together in the picker.

   ![Cursor's custom model list showing four Wiro models, each labelled (Wiro
   AI), with the Add Custom Model button below them.](css/cursor-custom-llm.png)
4. **OpenAI API Key**: put the project credential in the `OpenAI API Key` field;
   that is the field Cursor uses for the overridden endpoint.
   `YOUR_API_KEY:YOUR_API_SECRET` for a Signature project, `YOUR_API_KEY` alone
   for API Key Only.
5. **Turn the key on**: flip the switch beside the field. It reads
   `Secret saved` once Cursor has stored the credential.
6. **Override OpenAI Base URL**: turn that switch on too. It sits directly
   under the key.
7. **Enter the base URL**: `https://llm.wiro.ai/v1`. Cursor appends
   `/chat/completions` itself, so do not add it.
8. **Disable the built-in models**: while the override is on, Cursor sends its
   own model names to your endpoint too, and those do not exist in the Wiro
   catalog. Leave only the models you added enabled, or every request fails with
   an unknown model.
9. **Verify**: press `Verify`. A failure here is normally the base URL carrying
   `/chat/completions`, or a built-in model still switched on.

Every model the gateway serves today, labelled and ready to paste one at a time;
drop the `(Wiro)` part, or move it to the end, as you prefer. The same set
is in [the catalog](https://wiro.ai/models?categories=llm-tool-call) and behind
`GET /v1/models`.

```
(Wiro) alibaba/qwen-4-max
(Wiro) amazon/ergo-v1
(Wiro) bytedance/seed-v2-1-turbo
(Wiro) bytedance/seed-v2-pro
(Wiro) claude/fable-5
(Wiro) claude/fable-5-1
(Wiro) claude/fable-5-2
(Wiro) claude/opus-5
(Wiro) claude/opus-5-5
(Wiro) claude/opus-5-6
(Wiro) claude/sonnet-5
(Wiro) claude/sonnet-5-6
(Wiro) deepseek/v4-1-flash
(Wiro) deepseek/v4-1-flash-economy
(Wiro) deepseek/v4-flash
(Wiro) deepseek/v4-pro
(Wiro) glm/5-2
(Wiro) glm/5-3
(Wiro) glm/5-4
(Wiro) google/gemini-3-5-flash
(Wiro) google/gemini-3-5-flash-lite
(Wiro) google/gemini-3-6-flash
(Wiro) google/gemini-3-7-flash
(Wiro) google/gemini-3-8-flash
(Wiro) google/gemini-3-flash
(Wiro) google/gemini-3-pro
(Wiro) google/gemini-4-carbon
(Wiro) google/gemini-4-helium
(Wiro) google/gemini-4-hydrogen
(Wiro) google/gemini-4-neon
(Wiro) google/gemma-4-31b-it
(Wiro) meta-llama/llama-3-2-3b-instruct
(Wiro) meta/muse-glimmer-1-5-30b
(Wiro) mistralai/mistral-7b-instruct-v0-3
(Wiro) mistralai/mistral-nemo-instruct-2407
(Wiro) moonshot/kimi-k3-1-pro
(Wiro) moonshot/kimi-k3-1-pro-prime
(Wiro) openai/gpt-5-2
(Wiro) openai/gpt-5-4
(Wiro) openai/gpt-5-4-mini
(Wiro) openai/gpt-5-4-nano
(Wiro) openai/gpt-5-5
(Wiro) openai/gpt-5-6-luna
(Wiro) openai/gpt-5-6-sol
(Wiro) openai/gpt-5-6-terra
(Wiro) openai/gpt-6-1-sol
(Wiro) openai/gpt-6-1-terra
(Wiro) openai/gpt-6-2-astra
(Wiro) openai/gpt-6-2-sol
(Wiro) openai/gpt-6-3-astra
(Wiro) openai/gpt-6-astra
(Wiro) openai/gpt-6-luna
(Wiro) openai/gpt-6-sol
(Wiro) qwen/qwen2-5-0-5b-instruct
(Wiro) qwen/qwen2-5-1-5b-instruct
(Wiro) qwen/qwen2-5-14b-instruct
(Wiro) qwen/qwen2-5-32b-instruct
(Wiro) qwen/qwen2-5-3b-instruct
(Wiro) qwen/qwen2-5-7b-instruct
(Wiro) qwen/qwen2-5-coder-32b-instruct
(Wiro) qwen/qwen2-5-coder-7b-instruct
(Wiro) qwen/qwen3-30b-a3b
(Wiro) qwen/qwen3-30b-a3b-thinking-2507
(Wiro) qwen/qwen3-32b
(Wiro) qwen/qwen3-5-27b
(Wiro) qwen/qwen3-5-27b-heretic
(Wiro) qwen/qwen3-5-4b
(Wiro) qwen/qwen3-5-4b-heretic
(Wiro) qwen/qwen3-5-9b
(Wiro) qwen/qwen3-5-9b-heretic
(Wiro) qwen/qwen3-6-27b
(Wiro) qwen/qwen3-8-27b
(Wiro) qwen/qwen3-8-27b-obliterated
(Wiro) qwen/qwen3-8-27b-uncensored
(Wiro) qwen/qwen4-35b-a3b-obliterated
(Wiro) qwen/qwen4-35b-a3b-uncensored
(Wiro) ricursiveai/ripple-65b-preview
(Wiro) sensenova/sensenova-loop-9b
(Wiro) thinkingmachines/inkling-2-mini
(Wiro) wiro/qwen-4-35b-a3b
(Wiro) xai/grok-4-1-fast
(Wiro) xai/grok-4-20
(Wiro) xai/grok-4-5
```

The override covers the chat and agent panel. Tab autocomplete and inline edit
keep using Cursor's own backend whatever you configure here, so they are
unaffected either way.

### Claude Code

Claude Code reads the gateway through the Anthropic Messages protocol. This is
the **terminal** Claude Code: the desktop app manages its own provider and
cannot be pointed at a gateway, so its model picker keeps listing Anthropic's
models whatever you configure.

1. **Install the CLI** in a terminal:

   ```bash
   npm i -g @anthropic-ai/claude-code
   ```

2. **Write the settings file**: two places take it, and the file is the same in
   both. Pick by how widely you want the gateway used.

   **Every folder on this machine** (`~/.claude/settings.json`):

   ```json
   {
     "env": {
       "ANTHROPIC_BASE_URL": "https://llm.wiro.ai",
       "ANTHROPIC_API_KEY": "YOUR_API_KEY:YOUR_API_SECRET",
       "ANTHROPIC_MODEL": "(Wiro) openai/gpt-5-6-sol",
       "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": "1",
       "CLAUDE_CODE_MAX_CONTEXT_TOKENS": "1050000"
     }
   }
   ```

   **One project only**: `<project>/.claude/settings.json`, in the folder you
   will open Claude Code in. Your other projects keep whatever they were using.
   If that folder is a git repository, put it in `.claude/settings.local.json`
   instead, which is not committed. The credential should not reach the shared
   file:

   ```json
   {
     "env": {
       "ANTHROPIC_BASE_URL": "https://llm.wiro.ai",
       "ANTHROPIC_API_KEY": "YOUR_API_KEY:YOUR_API_SECRET",
       "ANTHROPIC_MODEL": "(Wiro) openai/gpt-5-6-sol",
       "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": "1",
       "CLAUDE_CODE_MAX_CONTEXT_TOKENS": "1050000"
     }
   }
   ```
   `ANTHROPIC_BASE_URL` carries no `/v1` here: Anthropic clients append the
   path themselves. `ANTHROPIC_API_KEY` takes `YOUR_API_KEY:YOUR_API_SECRET`
   for a Signature project, or `YOUR_API_KEY` alone for API Key Only.
   `ANTHROPIC_MODEL` is the model the session opens with, and is any ID from
   the list below, not only the `claude/` ones; the `(Wiro)` prefix is
   optional and the gateway strips it, but Claude Code prints whatever you
   write in its session header. `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY`
   adds gateway models to the `/model` picker, but Claude Code keeps only IDs
   containing `claude` or `anthropic`, so the picker gains the `claude/` models
   alone; open any other model with `ANTHROPIC_MODEL` or `--model`.
   `CLAUDE_CODE_MAX_CONTEXT_TOKENS` must match the
   context window of the model you set. Claude Code does not recognise these
   names, so it otherwise assumes 200k and discards history long before it
   needs to.

3. **Open Claude Code in that folder**:

   ```bash
   cd /path/to/your/project && claude
   ```

4. **Answer the first-run prompts**. A new install asks three things in a row:
   a colour theme, its security notes (`Press Enter to continue`), and whether
   to apply `Claude Code's terminal setup`. Answer them once.
5. **Allow the project's MCP servers, if it has any**: a folder that declares
   MCP servers gets `New MCP server found in this project` before the session
   opens. Nothing here concerns the gateway; choose whatever you would normally
   choose.
6. **Answer the key prompt**: `Do you want to use this API key?` → `No`. It
   asks about a key exported in your shell, not the one you just put in the
   settings file.
7. **Check the header, then start**. It names the model you configured:
   `(Wiro) openai/gpt-5-6-sol · API Usage Billing`. Your Claude subscription
   is not used while a gateway credential is set.

8. **Switching models**. Open on another model for one session:

   ```bash
   cd /path/to/your/project && claude --model "(Wiro) xai/grok-4-1-fast"
   cd /path/to/your/project && claude --model "(Wiro) bytedance/seed-v2-pro"
   cd /path/to/your/project && claude --model "(Wiro) openai/gpt-6-luna"
   ```

   Or change `ANTHROPIC_MODEL` in the settings file, which every session in that
   scope then opens on. Move `CLAUDE_CODE_MAX_CONTEXT_TOKENS` with it, since Grok 4.1
   Fast holds 2M where GPT 5.6 Sol holds 1.05M:

   ```json
   {
     "env": {
       "ANTHROPIC_BASE_URL": "https://llm.wiro.ai",
       "ANTHROPIC_API_KEY": "YOUR_API_KEY:YOUR_API_SECRET",
       "ANTHROPIC_MODEL": "(Wiro) xai/grok-4-1-fast",
       "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": "1",
       "CLAUDE_CODE_MAX_CONTEXT_TOKENS": "2000000"
     }
   }
   ```

Every model the gateway serves today, with the context window for
`CLAUDE_CODE_MAX_CONTEXT_TOKENS`. The same values come from `GET /v1/models` as
`max_input_tokens`. For a Wiro-hosted model that number is the prompt the GPU it
runs on actually has room for, measured on the fleet -- usually well below the
window its checkpoint was built for, and below what its model card advertises.
Set the variable to the number the catalog reports, not the card's.

```
Model ID                                     Context
----------------------------------------------------
(Wiro) alibaba/qwen-4-max                     983616
(Wiro) amazon/ergo-v1                        1048400
(Wiro) bytedance/seed-v2-1-turbo              256000
(Wiro) bytedance/seed-v2-pro                  256000
(Wiro) claude/fable-5                        1000000
(Wiro) claude/fable-5-1                      1000000
(Wiro) claude/fable-5-2                      1000000
(Wiro) claude/opus-5                         1000000
(Wiro) claude/opus-5-5                       1000000
(Wiro) claude/opus-5-6                       1000000
(Wiro) claude/sonnet-5                       1000000
(Wiro) claude/sonnet-5-6                     1000000
(Wiro) deepseek/v4-1-flash                   1000000
(Wiro) deepseek/v4-1-flash-economy           1000000
(Wiro) deepseek/v4-flash                     1048566
(Wiro) deepseek/v4-pro                       1048566
(Wiro) glm/5-2                               1048566
(Wiro) glm/5-3                               1048566
(Wiro) glm/5-4                               1048566
(Wiro) google/gemini-3-5-flash               1048576
(Wiro) google/gemini-3-5-flash-lite          1048576
(Wiro) google/gemini-3-6-flash               1048576
(Wiro) google/gemini-3-7-flash               1048576
(Wiro) google/gemini-3-8-flash               1048576
(Wiro) google/gemini-3-flash                 1048576
(Wiro) google/gemini-3-pro                   1048576
(Wiro) google/gemini-4-carbon                1048576
(Wiro) google/gemini-4-helium                1048576
(Wiro) google/gemini-4-hydrogen              1048576
(Wiro) google/gemini-4-neon                  1048576
(Wiro) google/gemma-4-31b-it                  261120
(Wiro) meta-llama/llama-3-2-3b-instruct        51200
(Wiro) meta/muse-glimmer-1-5-30b              408576
(Wiro) mistralai/mistral-7b-instruct-v0-3      17408
(Wiro) mistralai/mistral-nemo-instruct-2407    35840
(Wiro) moonshot/kimi-k3-1-pro                1048576
(Wiro) moonshot/kimi-k3-1-pro-prime          1048576
(Wiro) openai/gpt-5-2                         272000
(Wiro) openai/gpt-5-4                        1050000
(Wiro) openai/gpt-5-4-mini                    272000
(Wiro) openai/gpt-5-4-nano                    272000
(Wiro) openai/gpt-5-5                        1050000
(Wiro) openai/gpt-5-6-luna                   1050000
(Wiro) openai/gpt-5-6-sol                    1050000
(Wiro) openai/gpt-5-6-terra                  1050000
(Wiro) openai/gpt-6-1-sol                    1050000
(Wiro) openai/gpt-6-1-terra                  1050000
(Wiro) openai/gpt-6-2-astra                   922000
(Wiro) openai/gpt-6-2-sol                     922000
(Wiro) openai/gpt-6-3-astra                   922000
(Wiro) openai/gpt-6-astra                    1050000
(Wiro) openai/gpt-6-luna                     1050000
(Wiro) openai/gpt-6-sol                      1050000
(Wiro) qwen/qwen2-5-0-5b-instruct              32768
(Wiro) qwen/qwen2-5-1-5b-instruct              32768
(Wiro) qwen/qwen2-5-14b-instruct               29696
(Wiro) qwen/qwen2-5-32b-instruct               17408
(Wiro) qwen/qwen2-5-3b-instruct                32768
(Wiro) qwen/qwen2-5-7b-instruct                32768
(Wiro) qwen/qwen2-5-coder-32b-instruct         17408
(Wiro) qwen/qwen2-5-coder-7b-instruct          32768
(Wiro) qwen/qwen3-30b-a3b                       7168
(Wiro) qwen/qwen3-30b-a3b-thinking-2507         7168
(Wiro) qwen/qwen3-32b                          17408
(Wiro) qwen/qwen3-5-27b                        25600
(Wiro) qwen/qwen3-5-27b-heretic                25600
(Wiro) qwen/qwen3-5-4b                         72704
(Wiro) qwen/qwen3-5-4b-heretic                 72704
(Wiro) qwen/qwen3-5-9b                         25600
(Wiro) qwen/qwen3-5-9b-heretic                 25600
(Wiro) qwen/qwen3-6-27b                        25600
(Wiro) qwen/qwen3-8-27b                        25600
(Wiro) qwen/qwen3-8-27b-obliterated            25600
(Wiro) qwen/qwen3-8-27b-uncensored            261120
(Wiro) qwen/qwen4-35b-a3b-obliterated        1047552
(Wiro) qwen/qwen4-35b-a3b-uncensored         1047552
(Wiro) ricursiveai/ripple-65b-preview         470016
(Wiro) sensenova/sensenova-loop-9b            523264
(Wiro) thinkingmachines/inkling-2-mini        367616
(Wiro) wiro/qwen-4-35b-a3b                    999424
(Wiro) xai/grok-4-1-fast                     2000000
(Wiro) xai/grok-4-20                         2000000
(Wiro) xai/grok-4-5                           500000
```

If Claude Code opens to the login screen instead of a session, the settings file
was not read in time: a project `.claude/settings.json` applies only after the
first-run prompts and the folder trust prompt above. Answer those once and
reopen, or put the same `env` block in `~/.claude/settings.json`, which is read
before them and applies to every folder.

### VS Code

VS Code Chat reaches the gateway through its own built-in custom endpoint, no
extension required.

1. **Open the model manager**: Command Palette (`Cmd+Shift+P`, `Ctrl+Shift+P`
   on Windows) → `Chat: Manage Language Models`.
2. **Add a provider**: `+ Add Models` opens a provider list (Anthropic,
   Azure, Google, OpenAI, OpenRouter, xAI, Ollama). Pick `Custom Endpoint`,
   last, below the separator.
3. **Group Name**: arrives pre-filled with "Custom Endpoint"; replace it with
   `Wiro AI`. It is a label: it titles the next two prompts and groups the
   models in the picker.
4. **API Key**: `YOUR_API_KEY:YOUR_API_SECRET` for a Signature project,
   `YOUR_API_KEY` alone for API Key Only. VS Code keeps it in its secret store;
   the file holds only a `${input:…}` reference.
5. **API Type**: choose `Chat Completions`. Responses and Messages change the
   request shape VS Code sends.
6. **Describe the models**: VS Code opens `chatLanguageModels.json` with one
   empty model. Leave `name`, `vendor`, `apiKey` and `apiType` as generated and
   fill the `models` array. Below is every model the gateway serves today, ready
   to paste; the same set is in
   [the catalog](https://wiro.ai/models?categories=llm-tool-call) and behind
   `GET /v1/models`.

```json
[
  {
    "name": "Wiro AI",
    "vendor": "customendpoint",
    "apiKey": "${input:chat.lm.secret.xxxxxxxx}",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "alibaba/qwen-4-max",
        "name": "(Wiro) Qwen 4 Max",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 737856,
        "maxOutputTokens": 262144
      },
      {
        "id": "amazon/ergo-v1",
        "name": "(Wiro) Ergo 1.0",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 1048568,
        "maxInputTokens": 917496,
        "maxOutputTokens": 131072
      },
      {
        "id": "bytedance/seed-v2-1-turbo",
        "name": "(Wiro) Seed V2.1 Turbo",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 256000,
        "maxInputTokens": 190464,
        "maxOutputTokens": 65536
      },
      {
        "id": "bytedance/seed-v2-pro",
        "name": "(Wiro) Seed V2 Pro",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 256000,
        "maxInputTokens": 190464,
        "maxOutputTokens": 65536
      },
      {
        "id": "claude/fable-5",
        "name": "(Wiro) Fable 5",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 872000,
        "maxOutputTokens": 128000
      },
      {
        "id": "claude/fable-5-1",
        "name": "(Wiro) Fable 5.1",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 872000,
        "maxOutputTokens": 128000
      },
      {
        "id": "claude/fable-5-2",
        "name": "(Wiro) Fable 5.2",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 872000,
        "maxOutputTokens": 128000
      },
      {
        "id": "claude/opus-5",
        "name": "(Wiro) Opus 5",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 872000,
        "maxOutputTokens": 128000
      },
      {
        "id": "claude/opus-5-5",
        "name": "(Wiro) Opus 5.5",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 872000,
        "maxOutputTokens": 128000
      },
      {
        "id": "claude/opus-5-6",
        "name": "(Wiro) Opus 5.6",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 872000,
        "maxOutputTokens": 128000
      },
      {
        "id": "claude/sonnet-5",
        "name": "(Wiro) Sonnet 5",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 872000,
        "maxOutputTokens": 128000
      },
      {
        "id": "claude/sonnet-5-6",
        "name": "(Wiro) Sonnet 5.6",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 872000,
        "maxOutputTokens": 128000
      },
      {
        "id": "deepseek/v4-1-flash",
        "name": "(Wiro) DeepSeek V4.1 Flash",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 616000,
        "maxOutputTokens": 384000
      },
      {
        "id": "deepseek/v4-1-flash-economy",
        "name": "(Wiro) DeepSeek V4.1 Flash Economy",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 616000,
        "maxOutputTokens": 384000
      },
      {
        "id": "deepseek/v4-flash",
        "name": "(Wiro) DeepSeek V4 Flash",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 1048576,
        "maxInputTokens": 664576,
        "maxOutputTokens": 384000
      },
      {
        "id": "deepseek/v4-pro",
        "name": "(Wiro) DeepSeek V4 Pro",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 1048576,
        "maxInputTokens": 664576,
        "maxOutputTokens": 384000
      },
      {
        "id": "glm/5-2",
        "name": "(Wiro) GLM 5.2",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 1048576,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072
      },
      {
        "id": "glm/5-3",
        "name": "(Wiro) GLM 5.3",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072
      },
      {
        "id": "glm/5-4",
        "name": "(Wiro) GLM 5.4",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072
      },
      {
        "id": "google/gemini-3-5-flash",
        "name": "(Wiro) Gemini 3.5 Flash",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemini-3-5-flash-lite",
        "name": "(Wiro) Gemini 3.5 Flash-Lite",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemini-3-6-flash",
        "name": "(Wiro) Gemini 3.6 Flash",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemini-3-7-flash",
        "name": "(Wiro) Gemini 3.7 Flash",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemini-3-8-flash",
        "name": "(Wiro) Gemini 3.8 Flash",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemini-3-flash",
        "name": "(Wiro) Gemini 3 Flash",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemini-3-pro",
        "name": "(Wiro) Gemini 3 Pro",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemini-4-carbon",
        "name": "(Wiro) Gemini 4 Carbon",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemini-4-helium",
        "name": "(Wiro) Gemini 4 Helium",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemini-4-hydrogen",
        "name": "(Wiro) Gemini 4 Hydrogen",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemini-4-neon",
        "name": "(Wiro) Gemini 4 Neon",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "google/gemma-4-31b-it",
        "name": "(Wiro) Gemma 4 31B IT",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 262144,
        "maxInputTokens": 245760,
        "maxOutputTokens": 16384
      },
      {
        "id": "meta-llama/llama-3-2-3b-instruct",
        "name": "(Wiro) Llama 3.2 3B Instruct",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 53248,
        "maxInputTokens": 51200,
        "maxOutputTokens": 2048
      },
      {
        "id": "meta/muse-glimmer-1-5-30b",
        "name": "(Wiro) Muse Glimmer 1.5 30B",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 409600,
        "maxInputTokens": 344064,
        "maxOutputTokens": 65536
      },
      {
        "id": "mistralai/mistral-7b-instruct-v0-3",
        "name": "(Wiro) Mistral 7B Instruct v0.3",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 19456,
        "maxInputTokens": 17408,
        "maxOutputTokens": 2048
      },
      {
        "id": "mistralai/mistral-nemo-instruct-2407",
        "name": "(Wiro) Mistral Nemo Instruct",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 37888,
        "maxInputTokens": 35840,
        "maxOutputTokens": 2048
      },
      {
        "id": "moonshot/kimi-k3-1-pro",
        "name": "(Wiro) Kimi K3.1 Pro",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072
      },
      {
        "id": "moonshot/kimi-k3-1-pro-prime",
        "name": "(Wiro) Kimi K3.1 Pro Prime",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 917504,
        "maxOutputTokens": 131072
      },
      {
        "id": "openai/gpt-5-2",
        "name": "(Wiro) GPT-5.2",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 400000,
        "maxInputTokens": 272000,
        "maxOutputTokens": 65536
      },
      {
        "id": "openai/gpt-5-4",
        "name": "(Wiro) GPT-5.4",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 984464,
        "maxOutputTokens": 65536
      },
      {
        "id": "openai/gpt-5-4-mini",
        "name": "(Wiro) GPT-5.4 Mini",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 400000,
        "maxInputTokens": 272000,
        "maxOutputTokens": 65536
      },
      {
        "id": "openai/gpt-5-4-nano",
        "name": "(Wiro) GPT-5.4 Nano",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 400000,
        "maxInputTokens": 272000,
        "maxOutputTokens": 65536
      },
      {
        "id": "openai/gpt-5-5",
        "name": "(Wiro) GPT-5.5",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 984464,
        "maxOutputTokens": 65536
      },
      {
        "id": "openai/gpt-5-6-luna",
        "name": "(Wiro) GPT-5.6 Luna",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 984464,
        "maxOutputTokens": 65536
      },
      {
        "id": "openai/gpt-5-6-sol",
        "name": "(Wiro) GPT-5.6 Sol",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 984464,
        "maxOutputTokens": 65536
      },
      {
        "id": "openai/gpt-5-6-terra",
        "name": "(Wiro) GPT-5.6 Terra",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 984464,
        "maxOutputTokens": 65536
      },
      {
        "id": "openai/gpt-6-1-sol",
        "name": "(Wiro) GPT-6.1 Sol",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 922000,
        "maxOutputTokens": 128000
      },
      {
        "id": "openai/gpt-6-1-terra",
        "name": "(Wiro) GPT-6.1 Terra",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 922000,
        "maxOutputTokens": 128000
      },
      {
        "id": "openai/gpt-6-2-astra",
        "name": "(Wiro) GPT-6.2 Astra",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 922000,
        "maxOutputTokens": 128000
      },
      {
        "id": "openai/gpt-6-2-sol",
        "name": "(Wiro) GPT-6.2 Sol",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 922000,
        "maxOutputTokens": 128000
      },
      {
        "id": "openai/gpt-6-3-astra",
        "name": "(Wiro) GPT-6.3 Astra",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 922000,
        "maxOutputTokens": 128000
      },
      {
        "id": "openai/gpt-6-astra",
        "name": "(Wiro) GPT-6 Astra",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 922000,
        "maxOutputTokens": 128000
      },
      {
        "id": "openai/gpt-6-luna",
        "name": "(Wiro) GPT-6 Luna",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 922000,
        "maxOutputTokens": 128000
      },
      {
        "id": "openai/gpt-6-sol",
        "name": "(Wiro) GPT-6 Sol",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1050000,
        "maxInputTokens": 922000,
        "maxOutputTokens": 128000
      },
      {
        "id": "qwen/qwen2-5-0-5b-instruct",
        "name": "(Wiro) Qwen2.5 0.5B Instruct",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 34816,
        "maxInputTokens": 32768,
        "maxOutputTokens": 2048
      },
      {
        "id": "qwen/qwen2-5-1-5b-instruct",
        "name": "(Wiro) Qwen2.5 1.5B Instruct",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 34816,
        "maxInputTokens": 32768,
        "maxOutputTokens": 2048
      },
      {
        "id": "qwen/qwen2-5-14b-instruct",
        "name": "(Wiro) Qwen2.5 14B Instruct",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 31744,
        "maxInputTokens": 29696,
        "maxOutputTokens": 2048
      },
      {
        "id": "qwen/qwen2-5-32b-instruct",
        "name": "(Wiro) Qwen2.5 32B Instruct",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 19456,
        "maxInputTokens": 17408,
        "maxOutputTokens": 2048
      },
      {
        "id": "qwen/qwen2-5-3b-instruct",
        "name": "(Wiro) Qwen2.5 3B Instruct",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 34816,
        "maxInputTokens": 32768,
        "maxOutputTokens": 2048
      },
      {
        "id": "qwen/qwen2-5-7b-instruct",
        "name": "(Wiro) Qwen2.5 7B Instruct",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 34816,
        "maxInputTokens": 32768,
        "maxOutputTokens": 2048
      },
      {
        "id": "qwen/qwen2-5-coder-32b-instruct",
        "name": "(Wiro) Qwen2.5 Coder 32B Instruct",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 19456,
        "maxInputTokens": 17408,
        "maxOutputTokens": 2048
      },
      {
        "id": "qwen/qwen2-5-coder-7b-instruct",
        "name": "(Wiro) Qwen2.5 Coder 7B Instruct",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 34816,
        "maxInputTokens": 32768,
        "maxOutputTokens": 2048
      },
      {
        "id": "qwen/qwen3-30b-a3b",
        "name": "(Wiro) Qwen3 30B A3B",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 11264,
        "maxInputTokens": 7168,
        "maxOutputTokens": 4096
      },
      {
        "id": "qwen/qwen3-30b-a3b-thinking-2507",
        "name": "(Wiro) Qwen3 30B A3B Thinking",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 11264,
        "maxInputTokens": 7168,
        "maxOutputTokens": 4096
      },
      {
        "id": "qwen/qwen3-32b",
        "name": "(Wiro) Qwen3 32B",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 21504,
        "maxInputTokens": 17408,
        "maxOutputTokens": 4096
      },
      {
        "id": "qwen/qwen3-5-27b",
        "name": "(Wiro) Qwen3.5 27B",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 41984,
        "maxInputTokens": 25600,
        "maxOutputTokens": 16384
      },
      {
        "id": "qwen/qwen3-5-27b-heretic",
        "name": "(Wiro) Qwen3.5 27B Heretic",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 41984,
        "maxInputTokens": 25600,
        "maxOutputTokens": 16384
      },
      {
        "id": "qwen/qwen3-5-4b",
        "name": "(Wiro) Qwen3.5 4B",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 89088,
        "maxInputTokens": 72704,
        "maxOutputTokens": 16384
      },
      {
        "id": "qwen/qwen3-5-4b-heretic",
        "name": "(Wiro) Qwen3.5 4B Heretic",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 89088,
        "maxInputTokens": 72704,
        "maxOutputTokens": 16384
      },
      {
        "id": "qwen/qwen3-5-9b",
        "name": "(Wiro) Qwen3.5 9B",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 41984,
        "maxInputTokens": 25600,
        "maxOutputTokens": 16384
      },
      {
        "id": "qwen/qwen3-5-9b-heretic",
        "name": "(Wiro) Qwen3.5 9B Heretic",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 41984,
        "maxInputTokens": 25600,
        "maxOutputTokens": 16384
      },
      {
        "id": "qwen/qwen3-6-27b",
        "name": "(Wiro) Qwen3.6 27B",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 41984,
        "maxInputTokens": 25600,
        "maxOutputTokens": 16384
      },
      {
        "id": "qwen/qwen3-8-27b",
        "name": "(Wiro) Qwen3.8 27B",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 41984,
        "maxInputTokens": 25600,
        "maxOutputTokens": 16384
      },
      {
        "id": "qwen/qwen3-8-27b-obliterated",
        "name": "(Wiro) Qwen3.8 27B Obliterated",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 41984,
        "maxInputTokens": 25600,
        "maxOutputTokens": 16384
      },
      {
        "id": "qwen/qwen3-8-27b-uncensored",
        "name": "(Wiro) Qwen3.8 27B Uncensored",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 262144,
        "maxInputTokens": 245760,
        "maxOutputTokens": 16384
      },
      {
        "id": "qwen/qwen4-35b-a3b-obliterated",
        "name": "(Wiro) Qwen4 35B-A3B Obliterated",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "qwen/qwen4-35b-a3b-uncensored",
        "name": "(Wiro) Qwen4 35B-A3B Uncensored",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1048576,
        "maxInputTokens": 983040,
        "maxOutputTokens": 65536
      },
      {
        "id": "ricursiveai/ripple-65b-preview",
        "name": "(Wiro) Ripple-65B Preview",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "contextWindow": 470272,
        "maxInputTokens": 453888,
        "maxOutputTokens": 16384
      },
      {
        "id": "sensenova/sensenova-loop-9b",
        "name": "(Wiro) SenseNova Loop 9B",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 524288,
        "maxInputTokens": 507904,
        "maxOutputTokens": 16384
      },
      {
        "id": "thinkingmachines/inkling-2-mini",
        "name": "(Wiro) Inkling 2 Mini",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 368640,
        "maxInputTokens": 335872,
        "maxOutputTokens": 32768
      },
      {
        "id": "wiro/qwen-4-35b-a3b",
        "name": "(Wiro) Qwen4 35B-A3B",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 1000000,
        "maxInputTokens": 868928,
        "maxOutputTokens": 131072
      },
      {
        "id": "xai/grok-4-1-fast",
        "name": "(Wiro) Grok 4.1 Fast",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 2000000,
        "maxInputTokens": 1934464,
        "maxOutputTokens": 65536
      },
      {
        "id": "xai/grok-4-20",
        "name": "(Wiro) Grok 4.20",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 2000000,
        "maxInputTokens": 1934464,
        "maxOutputTokens": 65536
      },
      {
        "id": "xai/grok-4-5",
        "name": "(Wiro) Grok 4.5",
        "url": "https://llm.wiro.ai/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "contextWindow": 500000,
        "maxInputTokens": 434464,
        "maxOutputTokens": 65536
      }
    ]
  }
]
```

- `id`: the lowercase `owner/model` from `GET /v1/models`.
- `name`: a free label, shown in the picker.
- `url`: the **full endpoint**, not the base URL. Every model repeats it.
- `toolCalling`, `vision`, `contextWindow`, `maxOutputTokens` come from
  `GET /v1/models/{owner}/{model}`: `capabilities.function_tools`,
  `capabilities.input_modalities`, `context_length`, `max_tokens`. Do not
  guess.
- `maxInputTokens` is the smaller of `max_input_tokens` and `context_length`
  minus `max_tokens`. VS Code fits the prompt and the answer into
  `contextWindow` together, so it sends no more than the window minus
  `maxOutputTokens`. A Wiro-hosted model's `context_length` is the input it
  admits, and its answer comes on top: its `contextWindow` is `context_length`
  plus `max_tokens`, and its `maxInputTokens` is `max_input_tokens`. Kimi K3.1
  may answer with its whole window, so its two entries reserve 131,072 tokens
  for the answer instead. Nine rows answer inside their window: Qwen4 35B-A3B
  (1,000,000 tokens), its Uncensored and Obliterated versions (1,048,576),
  Gemma 4 31B and Qwen3.8 27B Uncensored (262,144), Ripple-65B Preview
  (470,272), SenseNova Loop 9B (524,288), Inkling 2 Mini (368,640) and Muse
  Glimmer 1.5 30B (409,600). Their `contextWindow` is that window, and their
  `maxInputTokens` keeps `max_tokens` of it for the answer.
- **`maxInputTokens` is not optional.** VS Code sizes every conversation
  against it and answers *"Could not compact conversation"* on each turn when a
  model omits it, before any request reaches the gateway. Work it out from
  `max_input_tokens` as above; every catalog model reports one. For a
  Wiro-hosted model the number is the input that deployment actually admits,
  measured on the running fleet -- not the model family's advertised maximum,
  and not the window of the checkpoint either.
  Qwen2.5 7B reports 32,768, which is what its shipped configuration sets
  although its card says 131,072; Qwen3.8 27B reports 25,600 even though the
  checkpoint it runs was built for 262,144, because that is roughly how much
  prompt fits beside the model on the GPUs that serve it. It is the lowest
  limit measured across them: most requests get somewhat more in and an
  occasional one slightly less, so leave some headroom. Send a Wiro-hosted
  model more than fits and the input is trimmed before the model sees it: the
  oldest history messages are dropped first, and if it still does not fit, the
  end of the latest user message is cut off. On a turn that returns tool
  results, nothing from the latest user message onward is cut; if dropping
  older history is not enough, the request is rejected with
  `context_length_exceeded`. Tool definitions are never trimmed, and neither is
  the system message, except on the two Mistral models: their chat format has
  no system role, so the system text travels with the oldest message and is
  dropped with it. Both count toward the limit. If even the question would be
  cut away entirely, the request is rejected with `context_length_exceeded` and
  nothing is charged. In a long prompt, put the question at the start, so a cut
  takes the material after it rather than the question itself. Nine rows are
  the exception: Gemma 4 31B (`google/gemma-4-31b-it`), Qwen3.8 27B Uncensored
  (`qwen/qwen3-8-27b-uncensored`), Ripple-65B Preview
  (`ricursiveai/ripple-65b-preview`), SenseNova Loop 9B
  (`sensenova/sensenova-loop-9b`), Inkling 2 Mini
  (`thinkingmachines/inkling-2-mini`), Muse Glimmer 1.5 30B
  (`meta/muse-glimmer-1-5-30b`) and the three Qwen4 35B-A3B rows
  (`wiro/qwen-4-35b-a3b`, `qwen/qwen4-35b-a3b-uncensored`,
  `qwen/qwen4-35b-a3b-obliterated`). They still drop the oldest history
  messages, but they never cut the latest user message. A request that still
  does not fit is rejected with `context_length_exceeded`, which gives the
  input's token count and the limit, and nothing is charged.

Save the file and reopen the model picker; the models appear under **Wiro AI**.
Any other VS Code extension that takes a custom OpenAI base URL (Cline, Roo
Code, Continue) works the same way: point it at `https://llm.wiro.ai/v1` with
the same credential and a model ID from the catalog.

### Windsurf

Windsurf now ships as **Devin Desktop**; the application is `Devin.app` and its
docs redirect to `docs.devin.ai`. Cascade, its own agent, has no setting for an
external provider: there is no base URL to override and no custom model to
register, so it cannot be pointed at this gateway. What does work is running a
different agent inside the same editor. The steps below use
[Cline](https://open-vsx.org/extension/saoudrizwan/claude-dev), which is free
and Apache-2.0; Roo Code and Continue configure the same way.

1. **Open the extension marketplace**: Command Palette (`Cmd+Shift+P`,
   `Ctrl+Shift+P` on Windows) → `Extensions: Install Extensions`. The menu bar
   gets you to the same place: `Devin → Preferences → Extensions`.
2. **Install Cline**: search `cline` and install the one published by
   `saoudrizwan`. Devin resolves extensions through the Open VSX mirror, so
   this is the same build VS Code carries.
3. **Open the panel**: Command Palette (`Cmd+Shift+P`, `Ctrl+Shift+P` on
   Windows) → `Cline: Focus on View`.
4. **Bring my own API key**: Cline asks how you will use it. Pick the fourth
   option, `Bring my own API key`, then `Continue`. The other three are Cline's
   own billing; `Login to Cline` is not needed.
5. **API Provider**: choose `OpenAI Compatible`, not `OpenAI`; that one goes to
   the official OpenAI API.
6. **Base URL**: `https://llm.wiro.ai/v1`. Cline appends the route itself.
7. **OpenAI Compatible API Key**: `YOUR_API_KEY:YOUR_API_SECRET` for a
   Signature project, `YOUR_API_KEY` alone for API Key Only. Cline keeps it
   locally.
8. **Model ID**: one ID from the list below; Cline holds a single model per
   configuration rather than a list. The `(Wiro)` prefix is optional and the
   gateway strips it; it earns its place here by showing up in the status bar,
   as `openai-compat: (Wiro) openai/gpt-5-6-sol`.
9. **Open `MODEL CONFIGURATION` and set the context window**: this one matters.
   Cline does not know a custom model, so it assumes `128K` and starts dropping
   history long before it needs to. Put the real number from the list below into
   `Context Window size`, and tick `Computer Use` so tool calling is enabled.
   Without it the agent cannot run tools. `Max Output Tokens` and the price
   fields are in the same section.
10. **Continue, and send a message**: the status bar names the model you
    configured. `Plan` and `Act` can each hold a different model, and saved API
    configuration profiles let you keep one per model and switch between them.

Every model the gateway serves today, with the context window Cline needs. The
same numbers come from `GET /v1/models` as `max_input_tokens` and `max_tokens`.

```
Model ID                                     Context  Max Output
----------------------------------------------------------------
(Wiro) alibaba/qwen-4-max                     983616      262144
(Wiro) amazon/ergo-v1                        1048400      131072
(Wiro) bytedance/seed-v2-1-turbo              256000       65536
(Wiro) bytedance/seed-v2-pro                  256000       65536
(Wiro) claude/fable-5                        1000000      128000
(Wiro) claude/fable-5-1                      1000000      128000
(Wiro) claude/fable-5-2                      1000000      128000
(Wiro) claude/opus-5                         1000000      128000
(Wiro) claude/opus-5-5                       1000000      128000
(Wiro) claude/opus-5-6                       1000000      128000
(Wiro) claude/sonnet-5                       1000000      128000
(Wiro) claude/sonnet-5-6                     1000000      128000
(Wiro) deepseek/v4-1-flash                   1000000      384000
(Wiro) deepseek/v4-1-flash-economy           1000000      384000
(Wiro) deepseek/v4-flash                     1048566      384000
(Wiro) deepseek/v4-pro                       1048566      384000
(Wiro) glm/5-2                               1048566      131072
(Wiro) glm/5-3                               1048566      131072
(Wiro) glm/5-4                               1048566      131072
(Wiro) google/gemini-3-5-flash               1048576       65536
(Wiro) google/gemini-3-5-flash-lite          1048576       65536
(Wiro) google/gemini-3-6-flash               1048576       65536
(Wiro) google/gemini-3-7-flash               1048576       65536
(Wiro) google/gemini-3-8-flash               1048576       65536
(Wiro) google/gemini-3-flash                 1048576       65536
(Wiro) google/gemini-3-pro                   1048576       65536
(Wiro) google/gemini-4-carbon                1048576       65536
(Wiro) google/gemini-4-helium                1048576       65536
(Wiro) google/gemini-4-hydrogen              1048576       65536
(Wiro) google/gemini-4-neon                  1048576       65536
(Wiro) google/gemma-4-31b-it                  261120       16384
(Wiro) meta-llama/llama-3-2-3b-instruct        51200        2048
(Wiro) meta/muse-glimmer-1-5-30b              408576       65536
(Wiro) mistralai/mistral-7b-instruct-v0-3      17408        2048
(Wiro) mistralai/mistral-nemo-instruct-2407    35840        2048
(Wiro) moonshot/kimi-k3-1-pro                1048576     1048576
(Wiro) moonshot/kimi-k3-1-pro-prime          1048576     1048576
(Wiro) openai/gpt-5-2                         272000       65536
(Wiro) openai/gpt-5-4                        1050000       65536
(Wiro) openai/gpt-5-4-mini                    272000       65536
(Wiro) openai/gpt-5-4-nano                    272000       65536
(Wiro) openai/gpt-5-5                        1050000       65536
(Wiro) openai/gpt-5-6-luna                   1050000       65536
(Wiro) openai/gpt-5-6-sol                    1050000       65536
(Wiro) openai/gpt-5-6-terra                  1050000       65536
(Wiro) openai/gpt-6-1-sol                    1050000      128000
(Wiro) openai/gpt-6-1-terra                  1050000      128000
(Wiro) openai/gpt-6-2-astra                   922000      128000
(Wiro) openai/gpt-6-2-sol                     922000      128000
(Wiro) openai/gpt-6-3-astra                   922000      128000
(Wiro) openai/gpt-6-astra                    1050000      128000
(Wiro) openai/gpt-6-luna                     1050000      128000
(Wiro) openai/gpt-6-sol                      1050000      128000
(Wiro) qwen/qwen2-5-0-5b-instruct              32768        2048
(Wiro) qwen/qwen2-5-1-5b-instruct              32768        2048
(Wiro) qwen/qwen2-5-14b-instruct               29696        2048
(Wiro) qwen/qwen2-5-32b-instruct               17408        2048
(Wiro) qwen/qwen2-5-3b-instruct                32768        2048
(Wiro) qwen/qwen2-5-7b-instruct                32768        2048
(Wiro) qwen/qwen2-5-coder-32b-instruct         17408        2048
(Wiro) qwen/qwen2-5-coder-7b-instruct          32768        2048
(Wiro) qwen/qwen3-30b-a3b                       7168        4096
(Wiro) qwen/qwen3-30b-a3b-thinking-2507         7168        4096
(Wiro) qwen/qwen3-32b                          17408        4096
(Wiro) qwen/qwen3-5-27b                        25600       16384
(Wiro) qwen/qwen3-5-27b-heretic                25600       16384
(Wiro) qwen/qwen3-5-4b                         72704       16384
(Wiro) qwen/qwen3-5-4b-heretic                 72704       16384
(Wiro) qwen/qwen3-5-9b                         25600       16384
(Wiro) qwen/qwen3-5-9b-heretic                 25600       16384
(Wiro) qwen/qwen3-6-27b                        25600       16384
(Wiro) qwen/qwen3-8-27b                        25600       16384
(Wiro) qwen/qwen3-8-27b-obliterated            25600       16384
(Wiro) qwen/qwen3-8-27b-uncensored            261120       16384
(Wiro) qwen/qwen4-35b-a3b-obliterated        1047552       65536
(Wiro) qwen/qwen4-35b-a3b-uncensored         1047552       65536
(Wiro) ricursiveai/ripple-65b-preview         470016       16384
(Wiro) sensenova/sensenova-loop-9b            523264       16384
(Wiro) thinkingmachines/inkling-2-mini        367616       32768
(Wiro) wiro/qwen-4-35b-a3b                    999424      131072
(Wiro) xai/grok-4-1-fast                     2000000       65536
(Wiro) xai/grok-4-20                         2000000       65536
(Wiro) xai/grok-4-5                           500000       65536
```

None of this touches Cascade, which keeps using Windsurf's own models. The
editor is Devin, the agent is Cline, and the models are Wiro's.

### OpenClaw

OpenClaw registers the gateway as a custom provider in its own config file.
Everything below lives in one file:

```
~/.openclaw/openclaw.json                     macOS, Linux
%USERPROFILE%\.openclaw\openclaw.json         Windows
```

Set `OPENCLAW_CONFIG_PATH` to put it elsewhere, or run
`openclaw --profile <name>` to keep a separate one under `~/.openclaw-<name>`.

1. **Install**: `npm i -g openclaw`.
2. **Name the provider**: the key under `providers`, `wiro` below, becomes the
   prefix you select a model with, as `wiro/<id>`. Pick any name; the rest of
   this page assumes `wiro`.
3. **Match `api` to the model transport**: read it from
   `GET /v1/models/{owner}/{model}`. `openai-completions` and
   `openai-responses` take the `/v1` base; `anthropic-messages` takes the
   origin, `https://llm.wiro.ai`, with no `/v1`. One provider block per
   transport if you mix them.
4. **Fill `apiKey`**: `YOUR_API_KEY:YOUR_API_SECRET` for a Signature project,
   `YOUR_API_KEY` alone for API Key Only.
5. **List the models**: each entry takes an `id` and a display `name`. The
   `id` is what reaches the gateway, so the `(Wiro)` label is optional there
   and stripped on arrival; the `name` is only ever shown to you. Both carry it
   below so the CLI and the picker read the same. The limits come from
   `GET /v1/models/{owner}/{model}`: `contextWindow` is `context_length`,
   `contextTokens` is `max_input_tokens` where the model admits less input than
   its window, `maxTokens` is `max_tokens`, and `input` adds `image` where
   `capabilities.input_modalities` lists it. A Wiro-hosted model's window is its
   `context_length` plus `max_tokens`, since its answer comes on top of the
   input it admits. Nine rows answer inside their window instead: Qwen4 35B-A3B
   (1,000,000 tokens), its Uncensored and Obliterated versions (1,048,576),
   Gemma 4 31B and Qwen3.8 27B Uncensored (262,144), Ripple-65B Preview
   (470,272), SenseNova Loop 9B (524,288), Inkling 2 Mini (368,640) and Muse
   Glimmer 1.5 30B (409,600). Their `contextWindow` is that window, and their
   `contextTokens` keeps `max_tokens` of it for the answer. Leave them out and
   OpenClaw assumes a 200,000-token window, 32,768 output tokens and text only.
6. **Run a turn**:
   `openclaw agent --local --model "wiro/(Wiro) xai/grok-4-1-fast" -m "your prompt"`.
   `--local` runs the embedded agent against these credentials; without it the
   turn goes through an OpenClaw gateway instead.

Every model the gateway serves today, ready to paste as the whole `models`
array. The same set is in the catalog and behind `GET /v1/models`.

```json
{
  "models": {
    "providers": {
      "wiro": {
        "baseUrl": "https://llm.wiro.ai/v1",
        "apiKey": "YOUR_API_KEY:YOUR_API_SECRET",
        "api": "openai-completions",
        "models": [
          { "id": "(Wiro) alibaba/qwen-4-max", "name": "(Wiro) Qwen 4 Max", "contextWindow": 1000000, "contextTokens": 983616, "maxTokens": 262144, "input": ["text", "image"] },
          { "id": "(Wiro) amazon/ergo-v1", "name": "(Wiro) Ergo 1.0", "contextWindow": 1048568, "contextTokens": 1048400, "maxTokens": 131072, "input": ["text"] },
          { "id": "(Wiro) bytedance/seed-v2-1-turbo", "name": "(Wiro) Seed V2.1 Turbo", "contextWindow": 256000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) bytedance/seed-v2-pro", "name": "(Wiro) Seed V2 Pro", "contextWindow": 256000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) claude/fable-5", "name": "(Wiro) Fable 5", "contextWindow": 1000000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) claude/fable-5-1", "name": "(Wiro) Fable 5.1", "contextWindow": 1000000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) claude/fable-5-2", "name": "(Wiro) Fable 5.2", "contextWindow": 1000000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) claude/opus-5", "name": "(Wiro) Opus 5", "contextWindow": 1000000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) claude/opus-5-5", "name": "(Wiro) Opus 5.5", "contextWindow": 1000000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) claude/opus-5-6", "name": "(Wiro) Opus 5.6", "contextWindow": 1000000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) claude/sonnet-5", "name": "(Wiro) Sonnet 5", "contextWindow": 1000000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) claude/sonnet-5-6", "name": "(Wiro) Sonnet 5.6", "contextWindow": 1000000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) deepseek/v4-1-flash", "name": "(Wiro) DeepSeek V4.1 Flash", "contextWindow": 1000000, "maxTokens": 384000, "input": ["text", "image"] },
          { "id": "(Wiro) deepseek/v4-1-flash-economy", "name": "(Wiro) DeepSeek V4.1 Flash Economy", "contextWindow": 1000000, "maxTokens": 384000, "input": ["text", "image"] },
          { "id": "(Wiro) deepseek/v4-flash", "name": "(Wiro) DeepSeek V4 Flash", "contextWindow": 1048576, "contextTokens": 1048566, "maxTokens": 384000, "input": ["text"] },
          { "id": "(Wiro) deepseek/v4-pro", "name": "(Wiro) DeepSeek V4 Pro", "contextWindow": 1048576, "contextTokens": 1048566, "maxTokens": 384000, "input": ["text"] },
          { "id": "(Wiro) glm/5-2", "name": "(Wiro) GLM 5.2", "contextWindow": 1048576, "contextTokens": 1048566, "maxTokens": 131072, "input": ["text"] },
          { "id": "(Wiro) glm/5-3", "name": "(Wiro) GLM 5.3", "contextWindow": 1048576, "contextTokens": 1048566, "maxTokens": 131072, "input": ["text", "image"] },
          { "id": "(Wiro) glm/5-4", "name": "(Wiro) GLM 5.4", "contextWindow": 1048576, "contextTokens": 1048566, "maxTokens": 131072, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-3-5-flash", "name": "(Wiro) Gemini 3.5 Flash", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-3-5-flash-lite", "name": "(Wiro) Gemini 3.5 Flash-Lite", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-3-6-flash", "name": "(Wiro) Gemini 3.6 Flash", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-3-7-flash", "name": "(Wiro) Gemini 3.7 Flash", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-3-8-flash", "name": "(Wiro) Gemini 3.8 Flash", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-3-flash", "name": "(Wiro) Gemini 3 Flash", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-3-pro", "name": "(Wiro) Gemini 3 Pro", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-4-carbon", "name": "(Wiro) Gemini 4 Carbon", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-4-helium", "name": "(Wiro) Gemini 4 Helium", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-4-hydrogen", "name": "(Wiro) Gemini 4 Hydrogen", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemini-4-neon", "name": "(Wiro) Gemini 4 Neon", "contextWindow": 1048576, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) google/gemma-4-31b-it", "name": "(Wiro) Gemma 4 31B IT", "contextWindow": 262144, "contextTokens": 245760, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) meta-llama/llama-3-2-3b-instruct", "name": "(Wiro) Llama 3.2 3B Instruct", "contextWindow": 53248, "contextTokens": 51200, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) meta/muse-glimmer-1-5-30b", "name": "(Wiro) Muse Glimmer 1.5 30B", "contextWindow": 409600, "contextTokens": 344064, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) mistralai/mistral-7b-instruct-v0-3", "name": "(Wiro) Mistral 7B Instruct v0.3", "contextWindow": 19456, "contextTokens": 17408, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) mistralai/mistral-nemo-instruct-2407", "name": "(Wiro) Mistral Nemo Instruct", "contextWindow": 37888, "contextTokens": 35840, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) moonshot/kimi-k3-1-pro", "name": "(Wiro) Kimi K3.1 Pro", "contextWindow": 1048576, "maxTokens": 1048576, "input": ["text", "image"] },
          { "id": "(Wiro) moonshot/kimi-k3-1-pro-prime", "name": "(Wiro) Kimi K3.1 Pro Prime", "contextWindow": 1048576, "maxTokens": 1048576, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-5-2", "name": "(Wiro) GPT-5.2", "contextWindow": 400000, "contextTokens": 272000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-5-4", "name": "(Wiro) GPT-5.4", "contextWindow": 1050000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-5-4-mini", "name": "(Wiro) GPT-5.4 Mini", "contextWindow": 400000, "contextTokens": 272000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-5-4-nano", "name": "(Wiro) GPT-5.4 Nano", "contextWindow": 400000, "contextTokens": 272000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-5-5", "name": "(Wiro) GPT-5.5", "contextWindow": 1050000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-5-6-luna", "name": "(Wiro) GPT-5.6 Luna", "contextWindow": 1050000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-5-6-sol", "name": "(Wiro) GPT-5.6 Sol", "contextWindow": 1050000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-5-6-terra", "name": "(Wiro) GPT-5.6 Terra", "contextWindow": 1050000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-6-1-sol", "name": "(Wiro) GPT-6.1 Sol", "contextWindow": 1050000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-6-1-terra", "name": "(Wiro) GPT-6.1 Terra", "contextWindow": 1050000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-6-2-astra", "name": "(Wiro) GPT-6.2 Astra", "contextWindow": 1050000, "contextTokens": 922000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-6-2-sol", "name": "(Wiro) GPT-6.2 Sol", "contextWindow": 1050000, "contextTokens": 922000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-6-3-astra", "name": "(Wiro) GPT-6.3 Astra", "contextWindow": 1050000, "contextTokens": 922000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-6-astra", "name": "(Wiro) GPT-6 Astra", "contextWindow": 1050000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-6-luna", "name": "(Wiro) GPT-6 Luna", "contextWindow": 1050000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) openai/gpt-6-sol", "name": "(Wiro) GPT-6 Sol", "contextWindow": 1050000, "maxTokens": 128000, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen2-5-0-5b-instruct", "name": "(Wiro) Qwen2.5 0.5B Instruct", "contextWindow": 34816, "contextTokens": 32768, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen2-5-1-5b-instruct", "name": "(Wiro) Qwen2.5 1.5B Instruct", "contextWindow": 34816, "contextTokens": 32768, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen2-5-14b-instruct", "name": "(Wiro) Qwen2.5 14B Instruct", "contextWindow": 31744, "contextTokens": 29696, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen2-5-32b-instruct", "name": "(Wiro) Qwen2.5 32B Instruct", "contextWindow": 19456, "contextTokens": 17408, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen2-5-3b-instruct", "name": "(Wiro) Qwen2.5 3B Instruct", "contextWindow": 34816, "contextTokens": 32768, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen2-5-7b-instruct", "name": "(Wiro) Qwen2.5 7B Instruct", "contextWindow": 34816, "contextTokens": 32768, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen2-5-coder-32b-instruct", "name": "(Wiro) Qwen2.5 Coder 32B Instruct", "contextWindow": 19456, "contextTokens": 17408, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen2-5-coder-7b-instruct", "name": "(Wiro) Qwen2.5 Coder 7B Instruct", "contextWindow": 34816, "contextTokens": 32768, "maxTokens": 2048, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen3-30b-a3b", "name": "(Wiro) Qwen3 30B A3B", "contextWindow": 11264, "contextTokens": 7168, "maxTokens": 4096, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen3-30b-a3b-thinking-2507", "name": "(Wiro) Qwen3 30B A3B Thinking", "contextWindow": 11264, "contextTokens": 7168, "maxTokens": 4096, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen3-32b", "name": "(Wiro) Qwen3 32B", "contextWindow": 21504, "contextTokens": 17408, "maxTokens": 4096, "input": ["text"] },
          { "id": "(Wiro) qwen/qwen3-5-27b", "name": "(Wiro) Qwen3.5 27B", "contextWindow": 41984, "contextTokens": 25600, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen3-5-27b-heretic", "name": "(Wiro) Qwen3.5 27B Heretic", "contextWindow": 41984, "contextTokens": 25600, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen3-5-4b", "name": "(Wiro) Qwen3.5 4B", "contextWindow": 89088, "contextTokens": 72704, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen3-5-4b-heretic", "name": "(Wiro) Qwen3.5 4B Heretic", "contextWindow": 89088, "contextTokens": 72704, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen3-5-9b", "name": "(Wiro) Qwen3.5 9B", "contextWindow": 41984, "contextTokens": 25600, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen3-5-9b-heretic", "name": "(Wiro) Qwen3.5 9B Heretic", "contextWindow": 41984, "contextTokens": 25600, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen3-6-27b", "name": "(Wiro) Qwen3.6 27B", "contextWindow": 41984, "contextTokens": 25600, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen3-8-27b", "name": "(Wiro) Qwen3.8 27B", "contextWindow": 41984, "contextTokens": 25600, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen3-8-27b-obliterated", "name": "(Wiro) Qwen3.8 27B Obliterated", "contextWindow": 41984, "contextTokens": 25600, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen3-8-27b-uncensored", "name": "(Wiro) Qwen3.8 27B Uncensored", "contextWindow": 262144, "contextTokens": 245760, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen4-35b-a3b-obliterated", "name": "(Wiro) Qwen4 35B-A3B Obliterated", "contextWindow": 1048576, "contextTokens": 983040, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) qwen/qwen4-35b-a3b-uncensored", "name": "(Wiro) Qwen4 35B-A3B Uncensored", "contextWindow": 1048576, "contextTokens": 983040, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) ricursiveai/ripple-65b-preview", "name": "(Wiro) Ripple-65B Preview", "contextWindow": 470272, "contextTokens": 453888, "maxTokens": 16384, "input": ["text"] },
          { "id": "(Wiro) sensenova/sensenova-loop-9b", "name": "(Wiro) SenseNova Loop 9B", "contextWindow": 524288, "contextTokens": 507904, "maxTokens": 16384, "input": ["text", "image"] },
          { "id": "(Wiro) thinkingmachines/inkling-2-mini", "name": "(Wiro) Inkling 2 Mini", "contextWindow": 368640, "contextTokens": 335872, "maxTokens": 32768, "input": ["text", "image"] },
          { "id": "(Wiro) wiro/qwen-4-35b-a3b", "name": "(Wiro) Qwen4 35B-A3B", "contextWindow": 1000000, "contextTokens": 868928, "maxTokens": 131072, "input": ["text", "image"] },
          { "id": "(Wiro) xai/grok-4-1-fast", "name": "(Wiro) Grok 4.1 Fast", "contextWindow": 2000000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) xai/grok-4-20", "name": "(Wiro) Grok 4.20", "contextWindow": 2000000, "maxTokens": 65536, "input": ["text", "image"] },
          { "id": "(Wiro) xai/grok-4-5", "name": "(Wiro) Grok 4.5", "contextWindow": 500000, "maxTokens": 65536, "input": ["text", "image"] }
        ]
      }
    }
  }
}
```

Tool calling works through the gateway, so the agent can run its own tools
across as many turns as the task needs.

### Hermes

#### Install the Wiro AI plugin

On Hermes 0.22.6 or later, the
[`wiro` plugin](https://github.com/wiroai/Wiro-Hermes/tree/main/wiro) adds the
gateway as a model provider. Install it, set your key and pick a model:

```bash
hermes plugins install wiro
hermes config set WIRO_API_KEY YOUR_API_KEY:YOUR_API_SECRET
hermes model
```

Use `YOUR_API_KEY` alone for API Key Only. In `hermes model`, select
**Wiro AI**; the list comes from `GET /v1/models`. For one run,
`hermes chat --provider wiro -m claude/sonnet-5`. The
[`wiro-media` plugin](https://github.com/wiroai/Wiro-Hermes/tree/main/wiro-media)
in the same repository adds image, video, speech, music, transcription and 3D
tools with the same key.

#### Or set it up as a custom provider

Hermes Agent, from Nous Research, reaches the gateway as a custom provider.
Its whole configuration is one file:

```
~/.hermes/config.yaml
```

Set `HERMES_HOME` to put it elsewhere; the project's own Docker image already
points it at `/opt/data`. The file the repository ships as
`cli-config.yaml.example` is read under the name `config.yaml`.

1. **Install**: `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash`
   on macOS, Linux and WSL2; `iex (irm https://hermes-agent.nousresearch.com/install.ps1)`
   in PowerShell. The repository also carries a `Dockerfile` and a
   `docker-compose.yml`.
2. **Choose the custom provider**: `provider: "custom"` is Hermes' name for any
   OpenAI-compatible endpoint; `ollama`, `vllm` and `llamacpp` are aliases of
   it. With it, `base_url` is what decides where the request goes.
3. **Fill `api_key`**: `YOUR_API_KEY:YOUR_API_SECRET` for a Signature project,
   `YOUR_API_KEY` alone for API Key Only.
4. **Name the model**: `model.default` takes one ID from the list below.
   Hermes holds a single default rather than a list, so the `(Wiro)` label is
   there for your own benefit; the gateway strips it either way.
5. **Run a turn**: `hermes -z "your prompt"` for one shot, `hermes chat` for a
   session. Add `--yolo` when you want the agent to use its tools without
   stopping for approval.
6. **Switch models**: `hermes -m "(Wiro) xai/grok-4-1-fast" -z "your prompt"`
   overrides the default for one run; `hermes model` changes it for good.

```yaml
model:
  default: "(Wiro) openai/gpt-5-6-sol"
  provider: "custom"
  base_url: "https://llm.wiro.ai/v1"
  api_key: "YOUR_API_KEY:YOUR_API_SECRET"
```

Every model the gateway serves today. The same set is in the catalog and behind
`GET /v1/models`.

```
(Wiro) alibaba/qwen-4-max
(Wiro) amazon/ergo-v1
(Wiro) bytedance/seed-v2-1-turbo
(Wiro) bytedance/seed-v2-pro
(Wiro) claude/fable-5
(Wiro) claude/fable-5-1
(Wiro) claude/fable-5-2
(Wiro) claude/opus-5
(Wiro) claude/opus-5-5
(Wiro) claude/opus-5-6
(Wiro) claude/sonnet-5
(Wiro) claude/sonnet-5-6
(Wiro) deepseek/v4-1-flash
(Wiro) deepseek/v4-1-flash-economy
(Wiro) deepseek/v4-flash
(Wiro) deepseek/v4-pro
(Wiro) glm/5-2
(Wiro) glm/5-3
(Wiro) glm/5-4
(Wiro) google/gemini-3-5-flash
(Wiro) google/gemini-3-5-flash-lite
(Wiro) google/gemini-3-6-flash
(Wiro) google/gemini-3-7-flash
(Wiro) google/gemini-3-8-flash
(Wiro) google/gemini-3-flash
(Wiro) google/gemini-3-pro
(Wiro) google/gemini-4-carbon
(Wiro) google/gemini-4-helium
(Wiro) google/gemini-4-hydrogen
(Wiro) google/gemini-4-neon
(Wiro) google/gemma-4-31b-it
(Wiro) meta-llama/llama-3-2-3b-instruct
(Wiro) meta/muse-glimmer-1-5-30b
(Wiro) mistralai/mistral-7b-instruct-v0-3
(Wiro) mistralai/mistral-nemo-instruct-2407
(Wiro) moonshot/kimi-k3-1-pro
(Wiro) moonshot/kimi-k3-1-pro-prime
(Wiro) openai/gpt-5-2
(Wiro) openai/gpt-5-4
(Wiro) openai/gpt-5-4-mini
(Wiro) openai/gpt-5-4-nano
(Wiro) openai/gpt-5-5
(Wiro) openai/gpt-5-6-luna
(Wiro) openai/gpt-5-6-sol
(Wiro) openai/gpt-5-6-terra
(Wiro) openai/gpt-6-1-sol
(Wiro) openai/gpt-6-1-terra
(Wiro) openai/gpt-6-2-astra
(Wiro) openai/gpt-6-2-sol
(Wiro) openai/gpt-6-3-astra
(Wiro) openai/gpt-6-astra
(Wiro) openai/gpt-6-luna
(Wiro) openai/gpt-6-sol
(Wiro) qwen/qwen2-5-0-5b-instruct
(Wiro) qwen/qwen2-5-1-5b-instruct
(Wiro) qwen/qwen2-5-14b-instruct
(Wiro) qwen/qwen2-5-32b-instruct
(Wiro) qwen/qwen2-5-3b-instruct
(Wiro) qwen/qwen2-5-7b-instruct
(Wiro) qwen/qwen2-5-coder-32b-instruct
(Wiro) qwen/qwen2-5-coder-7b-instruct
(Wiro) qwen/qwen3-30b-a3b
(Wiro) qwen/qwen3-30b-a3b-thinking-2507
(Wiro) qwen/qwen3-32b
(Wiro) qwen/qwen3-5-27b
(Wiro) qwen/qwen3-5-27b-heretic
(Wiro) qwen/qwen3-5-4b
(Wiro) qwen/qwen3-5-4b-heretic
(Wiro) qwen/qwen3-5-9b
(Wiro) qwen/qwen3-5-9b-heretic
(Wiro) qwen/qwen3-6-27b
(Wiro) qwen/qwen3-8-27b
(Wiro) qwen/qwen3-8-27b-obliterated
(Wiro) qwen/qwen3-8-27b-uncensored
(Wiro) qwen/qwen4-35b-a3b-obliterated
(Wiro) qwen/qwen4-35b-a3b-uncensored
(Wiro) ricursiveai/ripple-65b-preview
(Wiro) sensenova/sensenova-loop-9b
(Wiro) thinkingmachines/inkling-2-mini
(Wiro) wiro/qwen-4-35b-a3b
(Wiro) xai/grok-4-1-fast
(Wiro) xai/grok-4-20
(Wiro) xai/grok-4-5
```

Tool calling works through the gateway, so the agent can run its own tools
across as many turns as the task needs.

### goose

goose reaches the gateway as a custom provider. The whole definition is one
JSON file in its `custom_providers` folder:

```
~/.config/goose/custom_providers/wiro.json
```

That path is for macOS and Linux. On Windows the folder is
`%APPDATA%\Block\goose\config\custom_providers`.

1. **Save the file**: paste the JSON below into `wiro.json` in that folder.
   goose Desktop and the goose CLI read the same file, and Wiro AI then shows
   up in the provider list.
2. **Set the key**: `WIRO_API_KEY` takes `YOUR_API_KEY:YOUR_API_SECRET` for a
   Signature project, `YOUR_API_KEY` alone for API Key Only. Export it in your
   shell, or enter it once under **Settings > Models > Configure providers >
   Wiro AI** in goose Desktop (`goose configure` > **Configure Providers** in
   the CLI) to keep it in the keychain.
3. **Pick a model**: with `dynamic_models` on, goose reads `GET /v1/models`
   when you configure the provider, so every gateway model is selectable. The
   `models` array is the fallback list, with each model's context window.
4. **Run a turn**: `goose run --provider wiro --model claude/opus-5-5 -t "your prompt"`
   for one shot, or `goose session` after choosing Wiro AI as the provider.

```json
{
  "name": "wiro",
  "engine": "openai",
  "display_name": "Wiro AI",
  "description": "Hosted OpenAI-compatible gateway for Claude, GPT, Gemini, Grok, DeepSeek, Kimi, GLM and more, billed per call from a prepaid Wiro wallet.",
  "api_key_env": "WIRO_API_KEY",
  "base_url": "https://llm.wiro.ai/v1",
  "dynamic_models": true,
  "models": [
    { "name": "claude/opus-5-5", "context_limit": 1000000 },
    { "name": "claude/opus-5-6", "context_limit": 1000000 },
    { "name": "claude/sonnet-5", "context_limit": 1000000 },
    { "name": "claude/sonnet-5-6", "context_limit": 1000000 },
    { "name": "claude/fable-5-2", "context_limit": 1000000 },
    { "name": "openai/gpt-6-1-sol", "context_limit": 1050000 },
    { "name": "openai/gpt-5-5", "context_limit": 1050000 },
    { "name": "google/gemini-4-carbon", "context_limit": 1048576 },
    { "name": "google/gemini-3-8-flash", "context_limit": 1048576 },
    { "name": "xai/grok-4-5", "context_limit": 500000 },
    { "name": "xai/grok-4-1-fast", "context_limit": 2000000 },
    { "name": "deepseek/v4-pro", "context_limit": 1048576 },
    { "name": "moonshot/kimi-k3-1-pro", "context_limit": 1048576 },
    { "name": "glm/5-3", "context_limit": 1048576 }
  ],
  "supports_streaming": true,
  "requires_auth": true,
  "model_doc_link": "https://wiro.ai/models?categories=llm-tool-call",
  "setup_steps": [
    "Create a project at https://wiro.ai/panel/project/new and copy its API key",
    "For a Signature project, enter YOUR_API_KEY:YOUR_API_SECRET; for API Key Only, the key alone",
    "Paste it above as WIRO_API_KEY"
  ]
}
```

Tool calling works through the gateway, so goose can run its extensions across
as many turns as the task needs.

### OpenAI SDK

The official `openai` package talks to the gateway unchanged. Only
`baseURL` moves. Everything below was run against the gateway.

1. **Install**: `npm i openai`. The Python package works the same way with
   `base_url`.
2. **Point the client at the gateway**: `baseURL` is
   `https://llm.wiro.ai/v1`. `apiKey` takes `YOUR_API_KEY:YOUR_API_SECRET`
   for a Signature project, `YOUR_API_KEY` alone for API Key Only.
3. **Name a model**: any ID from the list below. The `(Wiro)` label is
   optional and stripped on arrival, so `openai/gpt-5-6-sol` works just as
   well.
4. **Give reasoning models room**: `max_completion_tokens` covers reasoning as
   well as the answer. Too small a budget returns `finish_reason: "length"`
   with empty content. That is not an error, just a spent budget. A model that
   reasons by default can use several hundred tokens before it starts the
   answer, so raise the budget or lower `reasoning_effort` when that happens.

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "YOUR_API_KEY:YOUR_API_SECRET",
  baseURL: "https://llm.wiro.ai/v1",
});

const completion = await client.chat.completions.create({
  model: "(Wiro) openai/gpt-5-6-sol",
  max_completion_tokens: 512,
  messages: [{ role: "user", content: "Hello" }],
});

console.log(completion.choices[0].message.content);
```

`client.models.list()` returns the same catalog, and
`client.responses.create()` reaches the Responses route. Streaming works on
both.

Tool calling runs the whole loop (the call, the result, and further turns
after it):

```javascript
const tools = [{
  type: "function",
  function: {
    name: "get_weather",
    description: "Get weather",
    parameters: {
      type: "object",
      properties: { city: { type: "string" } },
      required: ["city"],
    },
  },
}];

const messages = [{ role: "user", content: "Weather in Istanbul?" }];
const first = await client.chat.completions.create({
  model: "(Wiro) openai/gpt-5-6-sol", max_completion_tokens: 512, tools, messages,
});

const call = first.choices[0].message.tool_calls[0];
messages.push(first.choices[0].message, {
  role: "tool",
  tool_call_id: call.id,
  content: JSON.stringify({ temperature_c: 21 }),
});

const second = await client.chat.completions.create({
  model: "(Wiro) openai/gpt-5-6-sol", max_completion_tokens: 512, tools, messages,
});
```

Every model the gateway serves today. The same set is in the catalog and behind
`GET /v1/models`.

```
(Wiro) alibaba/qwen-4-max
(Wiro) amazon/ergo-v1
(Wiro) bytedance/seed-v2-1-turbo
(Wiro) bytedance/seed-v2-pro
(Wiro) claude/fable-5
(Wiro) claude/fable-5-1
(Wiro) claude/fable-5-2
(Wiro) claude/opus-5
(Wiro) claude/opus-5-5
(Wiro) claude/opus-5-6
(Wiro) claude/sonnet-5
(Wiro) claude/sonnet-5-6
(Wiro) deepseek/v4-1-flash
(Wiro) deepseek/v4-1-flash-economy
(Wiro) deepseek/v4-flash
(Wiro) deepseek/v4-pro
(Wiro) glm/5-2
(Wiro) glm/5-3
(Wiro) glm/5-4
(Wiro) google/gemini-3-5-flash
(Wiro) google/gemini-3-5-flash-lite
(Wiro) google/gemini-3-6-flash
(Wiro) google/gemini-3-7-flash
(Wiro) google/gemini-3-8-flash
(Wiro) google/gemini-3-flash
(Wiro) google/gemini-3-pro
(Wiro) google/gemini-4-carbon
(Wiro) google/gemini-4-helium
(Wiro) google/gemini-4-hydrogen
(Wiro) google/gemini-4-neon
(Wiro) google/gemma-4-31b-it
(Wiro) meta-llama/llama-3-2-3b-instruct
(Wiro) meta/muse-glimmer-1-5-30b
(Wiro) mistralai/mistral-7b-instruct-v0-3
(Wiro) mistralai/mistral-nemo-instruct-2407
(Wiro) moonshot/kimi-k3-1-pro
(Wiro) moonshot/kimi-k3-1-pro-prime
(Wiro) openai/gpt-5-2
(Wiro) openai/gpt-5-4
(Wiro) openai/gpt-5-4-mini
(Wiro) openai/gpt-5-4-nano
(Wiro) openai/gpt-5-5
(Wiro) openai/gpt-5-6-luna
(Wiro) openai/gpt-5-6-sol
(Wiro) openai/gpt-5-6-terra
(Wiro) openai/gpt-6-1-sol
(Wiro) openai/gpt-6-1-terra
(Wiro) openai/gpt-6-2-astra
(Wiro) openai/gpt-6-2-sol
(Wiro) openai/gpt-6-3-astra
(Wiro) openai/gpt-6-astra
(Wiro) openai/gpt-6-luna
(Wiro) openai/gpt-6-sol
(Wiro) qwen/qwen2-5-0-5b-instruct
(Wiro) qwen/qwen2-5-1-5b-instruct
(Wiro) qwen/qwen2-5-14b-instruct
(Wiro) qwen/qwen2-5-32b-instruct
(Wiro) qwen/qwen2-5-3b-instruct
(Wiro) qwen/qwen2-5-7b-instruct
(Wiro) qwen/qwen2-5-coder-32b-instruct
(Wiro) qwen/qwen2-5-coder-7b-instruct
(Wiro) qwen/qwen3-30b-a3b
(Wiro) qwen/qwen3-30b-a3b-thinking-2507
(Wiro) qwen/qwen3-32b
(Wiro) qwen/qwen3-5-27b
(Wiro) qwen/qwen3-5-27b-heretic
(Wiro) qwen/qwen3-5-4b
(Wiro) qwen/qwen3-5-4b-heretic
(Wiro) qwen/qwen3-5-9b
(Wiro) qwen/qwen3-5-9b-heretic
(Wiro) qwen/qwen3-6-27b
(Wiro) qwen/qwen3-8-27b
(Wiro) qwen/qwen3-8-27b-obliterated
(Wiro) qwen/qwen3-8-27b-uncensored
(Wiro) qwen/qwen4-35b-a3b-obliterated
(Wiro) qwen/qwen4-35b-a3b-uncensored
(Wiro) ricursiveai/ripple-65b-preview
(Wiro) sensenova/sensenova-loop-9b
(Wiro) thinkingmachines/inkling-2-mini
(Wiro) wiro/qwen-4-35b-a3b
(Wiro) xai/grok-4-1-fast
(Wiro) xai/grok-4-20
(Wiro) xai/grok-4-5
```

### Vercel AI SDK

[`@wiro-ai/wiro-llm`](https://www.npmjs.com/package/@wiro-ai/wiro-llm) is
Wiro's provider for the [AI SDK](https://ai-sdk.dev) from Vercel. Its chat
models use this gateway, and its image, speech, transcription and video models
use the [Run API](/docs/run-a-model), with the same key. It reads the key from
`WIRO_API_KEY`, reports token usage on streamed calls, sends an `Output.object`
schema as `json_schema`, and returns the cost of each call in
`providerMetadata.wiro`. The examples below were tested with
`@wiro-ai/wiro-llm` 0.2.0, `ai` 7.0.170 and `zod` 4.6.7.

1. **Install**: `npm i @wiro-ai/wiro-llm ai zod`. The package needs Node.js 22
   or later, like AI SDK 7. `zod` is only needed for tools and structured
   output.
2. **Keep the key on the server**: put the project credential in `WIRO_API_KEY`
   (`YOUR_API_KEY` for an API Key Only project, `YOUR_API_KEY:YOUR_API_SECRET`
   for a Signature project). Image, speech, transcription and video calls sign
   every request of a Signature project with the secret, and the secret itself
   is never sent. Call Wiro from server code so the key never reaches a
   browser.
3. **Name a model**: chat models take any ID from the catalog or
   `GET /v1/models`, such as `openai/gpt-6-luna` or `deepseek/v4-1-flash`.
   Image, speech, transcription and video models take the `owner/model` ID of a
   model in the [model catalog](https://wiro.ai/models), such as
   `pruna/p-image`.

```javascript
import { wiro } from "@wiro-ai/wiro-llm";
import { generateText } from "ai";

const { text, providerMetadata } = await generateText({
  model: wiro("openai/gpt-6-luna"),
  prompt: "Explain what an API gateway does in one sentence.",
});

console.log(text);
console.log(providerMetadata?.wiro?.cost);
```

`wiro` reads `WIRO_API_KEY` when it sends a request. `createWiro` builds a
provider with your own `apiKey`, `baseURL`, `runBaseURL`, `poll`, `headers` or
`fetch`:

```javascript
import { createWiro } from "@wiro-ai/wiro-llm";

const wiro = createWiro({ apiKey: process.env.MY_WIRO_KEY });
```

`streamText` streams the answer. When a model thinks before it answers, its
reasoning comes separately in `reasoningText`, and the token counts and the
cost arrive at the end:

```javascript
import { streamText } from "ai";

const result = streamText({
  model: wiro("deepseek/v4-1-flash"),
  prompt: "Write a two-line poem about routing requests.",
});

for await (const part of result.textStream) {
  process.stdout.write(part);
}

console.log(await result.usage);
console.log((await result.providerMetadata)?.wiro?.cost);
```

Tools run as a loop: the model calls the tool, the SDK runs `execute` and
sends the result back, and the model writes the answer. `stopWhen` caps the
number of steps. Each step is a separate request, and each entry in `steps`
carries its own `providerMetadata.wiro.cost`:

```javascript
import { generateText, isStepCount, tool } from "ai";
import { z } from "zod";

const { text } = await generateText({
  model: wiro("openai/gpt-6-luna"),
  tools: {
    getWeather: tool({
      description: "Get the current weather for a city",
      inputSchema: z.object({ city: z.string() }),
      execute: async ({ city }) => ({ city, temperatureC: 21 }),
    }),
  },
  stopWhen: isStepCount(3),
  prompt: "What is the weather in Istanbul right now?",
});
```

Structured output needs a model whose `structured_output_modes` include
`json_schema`:

```javascript
import { generateText, Output } from "ai";
import { z } from "zod";

const { output } = await generateText({
  model: wiro("openai/gpt-6-luna"),
  output: Output.object({
    schema: z.object({ name: z.string(), country: z.string(), population: z.number() }),
  }),
  prompt: "Give me the largest city in Turkey.",
});
```

On reasoning models, `providerOptions: { wiro: { reasoningEffort: "low" } }`
sends `reasoning_effort`. Use it only on models that list `reasoning_effort` in
`supported_parameters`.

Its chat models are built on the AI SDK's OpenAI Compatible provider, which
also works on its own: `createOpenAICompatible` from
`@ai-sdk/openai-compatible` with base URL `https://llm.wiro.ai/v1`,
`includeUsage: true` and `supportsStructuredOutputs: true`.

The gateway's other two routes work with the AI SDK's own providers:
`@ai-sdk/openai` reaches the Responses route and `@ai-sdk/anthropic` reaches
Anthropic Messages. Both take the same `/v1` base URL. Unlike the Anthropic
SDK, `@ai-sdk/anthropic` expects the `/v1` in it. It caps output at 4,096
tokens for model IDs it does not know, so pass `maxOutputTokens` for longer
answers.

```javascript
import { createAnthropic } from "@ai-sdk/anthropic";
import { createOpenAI } from "@ai-sdk/openai";

const openai = createOpenAI({
  baseURL: "https://llm.wiro.ai/v1",
  apiKey: process.env.WIRO_API_KEY,
});

const anthropic = createAnthropic({
  baseURL: "https://llm.wiro.ai/v1",
  apiKey: process.env.WIRO_API_KEY,
});

const viaResponses = openai.responses("openai/gpt-6-luna");
const viaMessages = anthropic("claude/sonnet-5");
```

#### Images

`wiro.image` creates an image model for `generateImage`. `n`, `size`,
`aspectRatio` and `seed` go to the model's own settings, whatever the model
calls them, and a value the model does not offer comes back in `warnings`:

```javascript
import { writeFile } from "node:fs/promises";
import { generateImage } from "ai";

const { image, providerMetadata } = await generateImage({
  model: wiro.image("pruna/p-image"),
  prompt: "A red lighthouse on a rocky coast at dusk, warm light in the windows",
  aspectRatio: "16:9",
  seed: 42,
});

await writeFile("lighthouse.jpg", image.uint8Array);
console.log(providerMetadata.wiro.images[0]); // { taskId, cost, url, mediaType }
```

To edit an image, pass it in `prompt.images` to a model that takes input
images, such as `google/nano-banana`, `openai/gpt-image-2-6-sunburst` or
`wiro/flux-2-dev`. Images can be bytes, base64 strings or public URLs, and
`prompt.mask` goes to models that take a mask:

```javascript
import { readFile } from "node:fs/promises";
import { generateImage } from "ai";

const { image } = await generateImage({
  model: wiro.image("google/nano-banana"),
  prompt: {
    text: "Turn this photo into a soft watercolor painting",
    images: [await readFile("photo.jpg")],
  },
});
```

Each model's own settings, listed on its catalog page, go in
`providerOptions.wiro` as they are, for example
`providerOptions: { wiro: { quality: "high" } }` on `openai/gpt-image-2-6-sunburst`.
Required settings you leave out get the model's default.

#### Speech

`wiro.speech` creates a text-to-speech model for `generateSpeech`. `voice`
matches the model's voices by ID or by name, `language` takes ISO 639-1 codes
such as `en` or `tr`, and `outputFormat`, `instructions` and `speed` go to
models that have them:

```javascript
import { writeFile } from "node:fs/promises";
import { generateSpeech } from "ai";

const { audio, providerMetadata } = await generateSpeech({
  model: wiro.speech("elevenlabs/eleven-v4-turbo"),
  text: "Hello from Wiro AI. This sentence was turned into speech.",
  voice: "alice",
  language: "en",
  outputFormat: "mp3",
});

await writeFile("hello.mp3", audio.uint8Array);
console.log(providerMetadata.wiro); // { taskId, cost, elapsedSeconds, url, mediaType }
```

#### Transcription

`wiro.transcription` creates a speech-to-text model for `transcribe`. Audio can
be bytes, base64 or a URL; a public URL such as
`new URL("https://example.com/talk.mp3")` goes to Wiro as it is, so the file
never passes through your server. `segments` holds the timings a model writes:

```javascript
import { readFile } from "node:fs/promises";
import { transcribe } from "ai";

const { text, segments } = await transcribe({
  model: wiro.transcription("openai/whisper-large-v3"),
  audio: await readFile("hello.mp3"),
});

console.log(text);
console.log(segments); // [{ text, startSecond, endSecond }]
```

#### Video

`wiro.video` creates a video model for `experimental_generateVideo`. A start
image goes in `prompt: { image, text }`, and `aspectRatio`, `resolution`,
`duration`, `fps`, `seed` and `generateAudio` go to the model's matching
settings:

```javascript
import { writeFile } from "node:fs/promises";
import { experimental_generateVideo as generateVideo } from "ai";

const { video, providerMetadata } = await generateVideo({
  model: wiro.video("bytedance/seedance-v1-pro-fast"),
  prompt: "A paper boat drifting on a calm pond, soft morning light",
  resolution: "864x480",
  duration: 5,
});

await writeFile("boat.mp4", video.uint8Array);
console.log(providerMetadata.wiro.videos[0]); // { taskId, cost, url, mediaType }
```

Video calls use the AI SDK's start and status flow, so the `poll` and `webhook`
options, `experimental_startVideo` and `experimental_getVideoStatus` work with
them.

#### Tasks and cost

Image, speech, transcription and video calls run as Wiro [tasks](/docs/tasks):
the provider starts the run, waits for the task and downloads the result. The
task ID and what it cost, in USD, are in `providerMetadata.wiro`: for each
image and video under `images` and `videos`, and at the top level for speech
and transcription. Image, speech and transcription calls wait up to 10 minutes;
`createWiro({ poll: { timeoutMs } })` changes that. A task that ends without a
result throws a `WiroTaskError` with its `taskId` and a `reason`.

#### Start from a Next.js app

[Wiro-Next-Starter](https://github.com/wiroai/Wiro-Next-Starter) is a Next.js
app built on this provider: a Playground for any model in the catalog, image,
video and audio tools, chat with the gateway's models and a run history.
Deploy it on Vercel or Railway with your `WIRO_API_KEY`.

## Discover models and capabilities

### **GET** /v1/models

```bash
curl "https://llm.wiro.ai/v1/models?search=openai%2Fgpt-5-6-sol&limit=1"
```

Model discovery needs no API key. A request that sends a key is still checked,
so a wrong key returns `401` as on every other route. `GET /v1/chat/models`
returns the same list. This gateway catalog is separate from the full
website/model catalog at `POST /v1/Tool/List`.

```json
{
  "object": "list",
  "data": [
    {
      "id": "openai/gpt-5-6-sol",
      "canonical_slug": "openai/gpt-5-6-sol",
      "name": "(Wiro) GPT 5.6 Sol by OpenAI (Vision)",
      "description": "OpenAI’s GPT 5.6 Sol is a flagship reasoning model that can analyze images and produce detailed text answers for coding, research, and visual Q&A.",
      "context_length": 1050000,
      "architecture": {
        "modality": "text+image+file->text",
        "input_modalities": ["text", "image", "file"],
        "output_modalities": ["text"]
      },
      "pricing": {
        "prompt": "0.000005",
        "completion": "0.00003"
      },
      "top_provider": {
        "context_length": 1050000,
        "max_completion_tokens": 65536,
        "min_completion_tokens": 16
      },
      "supported_parameters": [
        "max_completion_tokens",
        "max_tokens",
        "parallel_tool_calls",
        "reasoning_effort",
        "response_format",
        "structured_outputs",
        "tool_choice",
        "tools"
      ],
      "default_parameters": {
        "reasoning_effort": "medium"
      },
      "object": "model",
      "type": "model",
      "created": 1783670833,
      "created_at": "2026-07-10T08:07:13.000Z",
      "owned_by": "openai",
      "display_name": "(Wiro) GPT 5.6 Sol by OpenAI (Vision)",
      "max_input_tokens": 1050000,
      "max_tokens": 65536,
      "min_tokens": 16,
      "capabilities": {
        "endpoints": ["anthropic", "chat", "responses"],
        "input_modalities": ["text", "image", "document"],
        "output": ["text", "function_calls", "custom_tool_calls"],
        "function_tools": true,
        "custom_tools": true,
        "structured_outputs": true,
        "structured_output_modes": ["json_object", "json_schema"],
        "strict_json_schema": true,
        "generation_controls": ["max_output_tokens", "reasoning_effort", "verbosity"]
      },
      "x_wiro": {
        "pricing_source": {
          "name": "wiro-pricing-catalog",
          "schema_version": 1,
          "revision": "0123456789abcdef0123456789abcdef01234567",
          "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
          "source_model": "openai/gpt-5.6-sol",
          "basis": "local-rate"
        },
        "pricing_tiers": null
      }
    }
  ],
  "total_count": 1,
  "links": {
    "next": null
  },
  "has_more": false,
  "first_id": "openai/gpt-5-6-sol",
  "last_id": "openai/gpt-5-6-sol"
}
```

The example is intentionally explicit about nullable values that have a Wiro
source. Context, modalities, and pricing come from Wiro's model catalog; live
Run parameters and capability flags come from the selected model's current
`Tool/Detail` contract. Fields Wiro does not publish are omitted.
`pricing.prompt` and `pricing.completion` are USD-per-token strings.
Models with tiered rates expose those exact bands in `x_wiro.pricing_tiers`.
Pricing and context fields can be `null` when the catalog has no value for
them. `pricing` is `null` for models that are not billed at a fixed token
rate: Wiro-hosted models are billed by processing time, and models whose
`x_wiro.pricing_source.basis` is `provider-reported-usd-ticks` are billed
from the cost the provider reports for each call. Every response still carries
its billed amount in `usage.cost`.

`top_provider.min_completion_tokens` and `min_tokens` are the smallest output
cap the model runs with, beside the largest in `max_completion_tokens` and
`max_tokens`. A smaller cap is raised to that value (see OpenAI Chat
Completions below), and both are `null` when the model takes no output cap. On
models with an effort setting, `default_parameters.reasoning_effort` is the
effort a request runs at when it sends none.

The list accepts:

- `search` (at most 256 bytes), `order=asc|desc`, and `limit=1..1000`
- `after`/`after_id` or `before`/`before_id` cursors

The default order is ascending and the default limit is `1000`. `total_count`
counts the filtered catalog. `links.next` is a relative next-page URL or
`null`.

The discovery list contains the models verified with the `llm-tool-call`
category. It is not filtered by Model Access rules: a model a rule blocks is
still listed, but calling it fails. Other LLMs are not advertised by this
endpoint; when you already know an exact `owner/model` ID, you can still submit
it to a compatible Direct LLM route or use the normal Run API.

Before each request:

1. Confirm `anthropic`, `chat`, or `responses` in `capabilities.endpoints`.
2. Use `supported_parameters` to gate optional public request controls.
   Required protocol fields such as `model`, `input`, `messages`, or Anthropic
   `max_tokens` are not repeated there.
3. Check `capabilities.input_modalities` for canonical `text`, `image`,
   `video`, or `document`. OpenRouter-style `architecture.input_modalities`
   represents documents as `file`. A model that lists `document` reads PDF,
   DOCX, PPTX, XLSX, IPYNB, TXT, MD and CSV files. A Wiro-hosted model's limits
   hold for the whole request, earlier turns included: up to 10 pictures on one
   that lists `image`, one video on Muse Glimmer 1.5 30B, and up to 50 files in
   all on one that lists `document`. Any other model reads as many Word,
   PowerPoint, Excel and notebook files in one request as the Input Files field
   on its page takes, from 10 to 50.
4. Check `capabilities.output`, `function_tools`, `custom_tools`,
   `structured_outputs`, `structured_output_modes`, `strict_json_schema`, and
   `generation_controls`.
5. Treat `context_length`, `max_input_tokens`, `max_tokens`, pricing, and usage
   as model-specific. A nullable field is not permission to infer a value from
   another model.

Every discoverable model currently publishes the same endpoint labels.
Capability differences are expressed through modalities, supported parameters,
tool flags, structured-output flags, reasoning controls, and limits.

Structured-output support is per model, not per family: read
`structured_output_modes` and `strict_json_schema` on the model you are about
to call. Some models declare both `json_object` and `json_schema`, some declare
only one of them, and some declare no structured output at all. A model whose
runtime cannot constrain decoding can promise a valid JSON document but nothing
about the schema, so it declares `json_object` alone. `strict_json_schema` is
separate again: a model can accept `json_schema` and still refuse
`"strict": true`.

### **GET** /v1/models/{owner}/{model}

```bash
curl "https://llm.wiro.ai/v1/models/openai/gpt-5-6-sol"
```

The detail route returns the same complete model object as the matching list
entry. Query parameters are rejected on detail routes. An unavailable or
non-gateway model returns `model_not_found`. Model Access rules are checked when
the model runs, not on this route.

## Generic finite task completion

`POST /v1/Run/{owner}/{project}/sync` lives on `https://api.wiro.ai/v1`, not
this gateway. See [Run a Model](/docs/run-a-model) for JSON wait, SSE, and
timeout recovery. Direct LLM clients should use Chat, Responses, or Messages
below.

## Usage contract

When the upstream model reports usage, Wiro returns normalized counters in the
selected protocol's native shape:

- Chat uses `prompt_tokens`, optional `prompt_tokens_details`,
  `completion_tokens`, optional `completion_tokens_details`, and
  `total_tokens`.
- Responses uses `input_tokens`, `input_tokens_details`, `output_tokens`,
  `output_tokens_details`, and `total_tokens`.
- Anthropic Messages uses cache-exclusive `input_tokens`, `output_tokens`,
  optional `cache_read_input_tokens`, optional
  `cache_creation_input_tokens`, and optional five-minute/one-hour
  `cache_creation` detail.

For Chat and Responses, input/prompt totals are cache-inclusive. Their input
detail objects (optional on Chat, always present on Responses) can
identify `cached_tokens`, `cache_write_tokens`,
`cache_write_5m_tokens`, `cache_write_1h_tokens`, and reported
text/audio/image/video tokens. Output/completion totals are
reasoning-inclusive; the corresponding output detail can identify
`reasoning_tokens`, reported text/audio/image/video tokens, and
accepted/rejected prediction tokens. Cache TTL values are subsets of
`cache_write_tokens`, and all detail counters are already included in their
parent total. Never add them to `total_tokens`.

There is intentionally no `cached_output_tokens` field. Provider prompt caches
reuse input context; they do not report previously generated output as cached
output usage.

Optional `server_tool_use` values count requests, not tokens. Providers omit
unsupported counters, so clients must not require every detail key. Chat,
Responses and Anthropic Messages expose Wiro's billed amount as `usage.cost`.
Anthropic Messages also keeps the same value under `usage.cost_usd`, and a
streamed Messages call carries both on its final `message_delta`. The
asynchronous Run/Task contract keeps the billed amount at task-level
`chargedcost`.

## Files compatibility

The gateway's Files routes are a compatibility view over the authenticated
Wiro project's existing upload folder. Uploads, lists, retrieval, and deletion
use the same storage as `File/Upload`, `File/List`, and `File/Delete` on
`api.wiro.ai`. Like every upload, Wiro keeps these files for 1 month: a file
that nobody has used for 1 month is deleted (see
[How Long Files Are Kept](/docs/files#files-retention)). A
[Data Retention](/docs/data-retention) rule deletes a file sooner, with the last
request that used it.

The supported routes are:

- `POST /v1/files` uploads one multipart field named `file`.
- `GET /v1/files` lists files in the authenticated project's upload folder.
- `GET /v1/files/{file_id}` returns file metadata.
- `GET /v1/files/{file_id}/content` checks ownership, then redirects with
  `307` to the file's public URL, on `cdn1.wiro.ai` or, for a file
  [stored in Istanbul](/docs/data-storage#data-storage-links), on `api.wiro.ai`.
- `DELETE /v1/files/{file_id}` deletes the project file.

File IDs use `file-...` form and are valid only inside the project whose
credentials created or listed them. A missing, deleted, or foreign ID returns
`file_not_found`; the gateway never falls back to another project.

With a Run Access key, only `POST /v1/files` works: the other Files routes, and
a `file-...` ID in a model request, answer HTTP `403` (see
[Errors](/docs/completions-api#gateway-errors)). A Read Access key can't use the
Files routes (see [Key Access](/docs/completions-api#gateway-key-access)).

### OpenAI Files

OpenAI clients use Bearer authentication. The only supported OpenAI purpose is
`assistants`:

```javascript
import fs from 'node:fs';
import OpenAI from 'openai';

const client = new OpenAI({
  apiKey: process.env.WIRO_BEARER_CREDENTIAL,
  baseURL: 'https://llm.wiro.ai/v1',
});

const file = await client.files.create({
  file: fs.createReadStream('input.png'),
  purpose: 'assistants',
});

const page = await client.files.list({ limit: 20, order: 'desc' });
const metadata = await client.files.retrieve(file.id);
const content = await client.files.content(file.id);
await client.files.delete(file.id);
```

OpenAI list queries accept `after`/`after_id`, `before`/`before_id`,
`limit=1..1000`, `order=asc|desc`, and `purpose=assistants`. The default limit
is `20` and the default order is descending. File metadata uses OpenAI's
`object: "file"`, `bytes`, Unix `created_at`, `filename`, `purpose`,
`status`, and `status_details` fields.

### Anthropic Files

Anthropic SDKs use origin `https://llm.wiro.ai` and send the required
`anthropic-version` header (`2023-06-01` or `2026-10-21`); that header selects
the Anthropic file metadata shape:

```javascript
import fs from 'node:fs';
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({
  baseURL: 'https://llm.wiro.ai',
  apiKey: process.env.WIRO_API_KEY,
  authToken: null,
});

const file = await client.files.upload({
  file: fs.createReadStream('context.pdf'),
});

const page = await client.files.list({ limit: 20 });
const metadata = await client.files.retrieveMetadata(file.id);
const content = await client.files.download(file.id);
await client.files.delete(file.id);
```

Anthropic list queries accept `page`, legacy `after_id`/`before_id`, and
`limit=1..1000`. The response includes `next_page`, `has_more`, `first_id`,
and `last_id`. Metadata uses ISO `created_at`, `filename`, `mime_type`,
`size_bytes`, `type: "file"`, `downloadable`, and `expires_at`. `expires_at`
is `null` because a file has no fixed expiry date.

### Limits and model input

Gateway uploads are limited to 50 MiB per file. Empty files, multiple file
parts, unknown multipart fields, and filenames over 1024 bytes are rejected.
ZIP uploads are rejected because Wiro's standard File API extracts archives,
which cannot represent the one-upload/one-file contract expected by these SDKs.
The compatibility catalog reads at most 10,000 project files; that safety bound
is not a storage quota. The original Wiro File API has its own documented
limits.

Use the returned ID only where the selected protocol accepts file references.
For example, OpenAI Responses image input can use
`{ "type": "input_image", "file_id": "file-..." }`, while Anthropic document
input uses `{ "type": "file", "file_id": "file-..." }` inside its `source`
object. Before Run, the gateway verifies project ownership and MIME type, then
replaces the Wiro file ID with its existing public URL. Image references accept
GIF, JPEG, PNG, or WebP; document references accept PDF, DOCX, PPTX, XLSX,
IPYNB, TXT, MD and CSV files. Invalid MIME combinations return
`invalid_media_type` before model execution.

Public HTTPS URLs and validated data/base64 content remain available when the
model advertises the corresponding modality. A Wiro `file-...` ID is not a
provider file ID and is never forwarded to OpenAI, Anthropic, xAI, or another
provider.

A document is a `file` part on Chat Completions, an `input_file` part on
Responses and a `document` block on Anthropic Messages. Send its name with it
(`filename`, or `title` on Messages): the name decides the type when the media
type does not. A Chat Completions message with a Word file:

```json
{
  "role": "user",
  "content": [
    { "type": "text", "text": "Summarize this report." },
    {
      "type": "file",
      "file": {
        "filename": "report.docx",
        "file_data": "data:application/vnd.openxmlformats-officedocument.wordprocessingml.document;base64,UEsDBBQ..."
      }
    }
  ]
}
```

A Word, PowerPoint, Excel or notebook file goes in a user message: a tool result
cannot carry one.

## OpenAI Chat Completions

### **POST** /v1/chat/completions

Use a model that includes `chat` in `capabilities.endpoints`.

```bash
curl -X POST "https://llm.wiro.ai/v1/chat/completions" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-5-6-sol",
    "messages": [
      { "role": "system", "content": "You are a concise assistant." },
      { "role": "user", "content": "What is SSE?" }
    ],
    "stream": false
  }'
```

The endpoint accepts `system`, `developer`, `user`, and `assistant` messages,
plus `tool` results for preceding assistant tool calls. Each request is
client-history: send the required conversation history in `messages`. Calls do
not create a saved Wiro Chat session.

Text is always available. OpenAI-style image and document content parts are
accepted only when the selected model advertises those input modalities. On
this route a model that lists `video` also takes a `video_url` part,
`{"type": "video_url", "video_url": {"url": "https://..."}}`, with an MP4,
QuickTime or WebM file by public HTTPS URL or as a `data:video/mp4;base64,...`
URL. A Wiro-hosted model sees each picture, video and document where it stands
in the conversation, earlier turns included. The files of the latest user
message always go in; earlier ones follow, newest first, while the model's
limits allow, and one left out reaches the model as a short placeholder,
counted in the `x-wiro-omitted-media` response header (for example
`image=2`). Gateway output is text; this route is not an image, audio, or
video generation API. Remote media must use a public HTTPS URL or a validated
data/base64 source; supported Wiro gateway file IDs may also be used.
Private-network and non-HTTP fetch targets are rejected. Provider-native file
IDs are not accepted as Wiro file IDs.

Generation fields such as `temperature`, `top_p`, `max_tokens`,
`max_completion_tokens`, penalties, `seed`, `stop`, `reasoning`, and
`response_format` are capability-gated. `n` must be `1`, `logprobs` must be
`false`, and `stop` accepts at most four non-empty values without semicolons.
Use `capabilities.structured_outputs` before requesting a non-text
`response_format`, then match the exact mode: `json_object` and `json_schema`
are declared independently in `capabilities.structured_output_modes`, and
`"strict": true` inside a `json_schema` request additionally requires
`capabilities.strict_json_schema`. A mode the model does not declare is refused
with HTTP 400, code `unsupported_capability` and `param: "response_format"`,
before any task is created or billed.

A sampling control the selected model does not declare, such as
`temperature`, `top_p`, `seed`, or `stop`, is left out of the run rather
than refused, and the response names it in the `x-wiro-dropped-parameters`
header. On every route the same goes for a request field the gateway has no
use for, such as a client's own metadata field or an option written for
another provider: it is left out and named in that header, so clients that
add fields of their own work unchanged. An empty `stop` list is read as no
stop sequence. A control that reached the model with a different value, such
as an effort the model does not offer moved to one it does, is listed in
`x-wiro-adjusted-parameters` as `name=applied` entries, for example
`reasoning.effort=low`. Responses and Anthropic Messages send the same two
headers.

An output cap below the model's `min_tokens` is raised to that value rather
than refused. A cap the gateway changed is listed in
`x-wiro-adjusted-parameters` under the field you sent, for example
`max_tokens=128` or `max_completion_tokens=128`, and `max_output_tokens=128`
on Responses. On some models that always think first, such as Kimi K3.1 Pro
and most Gemini models, `min_tokens` leaves room for that thinking at the
default effort plus a short answer, so raise the cap when you ask for more
effort. On other reasoning models, `min_tokens` is only the smallest cap the
model accepts, so leave room for the reasoning as well as the answer.

Structured output uses OpenAI's two `response_format` shapes. `json_object`
asks only for a valid JSON document:

```json
{ "response_format": { "type": "json_object" } }
```

`json_schema` is nested: the definition sits under a `json_schema` key rather
than beside `type`.

```json
{
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "person",
      "schema": {
        "type": "object",
        "properties": { "full_name": { "type": "string" } },
        "required": ["full_name"],
        "additionalProperties": false
      },
      "strict": true
    }
  }
}
```

The definition accepts `name`, `schema`, `description`, and `strict`, and
rejects any other key. `name` is required and must match
`^[A-Za-z0-9_-]{1,64}$`; a missing or invalid name returns `invalid_schema`.
`schema` must have an object root, may reference only local `#` fragments, and
may nest at most 24 levels. `json_object` guarantees parseable JSON but
guarantees nothing about which keys appear, so use `json_schema` when the key
names matter.

Standard OpenAI function tools use `tools`, `tool_choice`, and
`parallel_tool_calls`. Returned function calls use
`{ "id": "...", "type": "function", "function": { "name": "...", "arguments": "..." } }`
entries in `message.tool_calls`. Execute calls only when `finish_reason` is
`tool_calls`; a `length` or `content_filter` turn can contain partial tool data
that must not be executed. Preserve the returned assistant message unchanged,
then append matching `role: "tool"` results with `tool_call_id`. Wiro does not
execute tools on the caller's behalf.

When the model advertises `custom_tools`, Chat also accepts the nested custom
tool shape:

```json
{
  "type": "custom",
  "custom": {
    "name": "airport_code",
    "format": {
      "type": "grammar",
      "syntax": "regex",
      "definition": "[A-Z]{3}"
    }
  }
}
```

Use a matching nested custom `tool_choice`. Returned custom calls use
`{ "id": "...", "type": "custom", "custom": { "name": "...", "input": "..." } }`
entries in `message.tool_calls`. Execute them client-side and append
`role: "tool"` results with the same `tool_call_id`, just as for function calls.

Reasoning is model-specific. Public model reasoning can appear in
`message.reasoning` and `message.reasoning_details`; use the advertised
reasoning controls and supported efforts. Tool/reasoning combinations are also
model-specific, so do not infer support from another model.

Final responses use `chat.completion`. Native `usage` is conditional: a
successful completion is still returned when usage counters remain
unavailable.

For streaming, set body-level `"stream": true`. Text arrives in
`choices[0].delta.content`, reasoning in `delta.reasoning` and
`reasoning_details`, and function calls in `delta.tool_calls`. Concatenate tool
argument fragments by call `index`. The stream terminates with:

```text
data: [DONE]
```

With `stream_options.include_usage: true`, Wiro emits a final empty-choices
usage chunk before `[DONE]` only when native counters are available.

If a failure happens after Chat SSE has started, Wiro emits an OpenAI error
object in a `data:` frame, then `data: [DONE]`, and closes the connection.

The official `openai` package reaches this route with nothing changed but
`baseURL`; the full setup, with tool calling and the model list, is under
OpenAI SDK above.

## OpenAI Responses

### **POST** /v1/responses

Use a model that includes `responses` in `capabilities.endpoints`. `input` can
be a string or Responses items; `instructions`, tools, `text.format` structured
output, multimodal input, reasoning, and generation controls are
capability-gated. Remote media follows the same
public-HTTPS/data/base64/Wiro-file-ID restrictions as Chat.

```bash
curl -X POST "https://llm.wiro.ai/v1/responses" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-5-6-sol",
    "instructions": "Answer in one paragraph.",
    "input": "Explain server-sent events.",
    "store": true,
    "stream": false
  }'
```

Structured output on this route is `text.format`, and it uses the flat shape
rather than Chat's nested one: `name`, `schema`, and `strict` sit beside
`type`.

```json
{
  "text": {
    "format": {
      "type": "json_schema",
      "name": "person",
      "schema": {
        "type": "object",
        "properties": { "full_name": { "type": "string" } },
        "required": ["full_name"],
        "additionalProperties": false
      },
      "strict": true
    }
  }
}
```

`{ "text": { "format": { "type": "json_object" } } }` is also accepted. The
same `capabilities.structured_output_modes` and
`capabilities.strict_json_schema` gates apply; the `responses` endpoint label
does not by itself mean structured output is available. A top-level
`response_format` is accepted as an alternative to `text.format`, but sending
both returns HTTP 400 with `param: "text"`.

Final responses use the official `response` object with an opaque ID such as
`resp_...` and an `output` item array. Items can include messages, public reasoning,
function calls, and custom tool calls. Execute only tool items with
`status: "completed"` from a completed response; never execute tool items from
an incomplete response. Native `usage` can be absent.

### Stored response continuation

`store` defaults to `true` for OpenAI compatibility. Set `store: false` for a
one-off response that will not be used as `previous_response_id`. A request
with a [PII Protection](/docs/completions-api#gateway-pii-protection) level above `"off"`,
its own or one a rule sets, is never stored.

Use the ID of a stored `completed` or `incomplete` response as
`previous_response_id`. Never execute partial tool calls from an incomplete
parent:

```json
{
  "model": "openai/gpt-5-6-sol",
  "previous_response_id": "resp_2221",
  "input": [{
    "type": "message",
    "role": "user",
    "content": [{
      "type": "input_text",
      "text": "Give me one concrete example."
    }]
  }],
  "store": true
}
```

`previous_response_id` is the public continuation field for this gateway route.
Do not send `previousTaskToken` to `/v1/responses`. Direct Run clients use
`previousTaskToken` as described in [Run a Model](/docs/run-a-model).
`session_id` is not accepted by Responses; use stored
`previous_response_id` continuation instead.

A stored response can be continued for up to 30 days by the same authenticated
user, project, team, and model. A
[Data Retention](/docs/data-retention#data-retention-conversations) rule that
covers the request makes that shorter: a response is deleted when its time is up,
and it never stays longer than the response it continues, so a conversation ends
when its first response is deleted. With a time of `0`, right away, a response is
not stored at all: it says `store: false`, also when the request asked for
`store: true`.
Expired, deleted, unstored, unavailable, or mismatched responses return
`response_not_found`; failed and cancelled responses are not continuable. Chains are limited to 32 responses, and the conversation plus
requested output must fit the selected model's context window.

`store` is not accepted on `/v1/chat/completions`; these persistence rules apply
specifically to `/v1/responses`.

### Stored response retrieval and deletion

Retrieve a stored response with `GET /v1/responses/{response_id}`. Delete it
with `DELETE /v1/responses/{response_id}`; a successful deletion returns HTTP
`204` with an empty body. `POST /v1/responses/{response_id}/cancel` is not
supported and returns `response_cancel_not_supported`.

### Function and custom grammar tools

Responses function tools use the standard top-level `name`, `description`,
`parameters`, and optional `strict` shape. When a function call is returned,
submit its result in the next request as a `function_call_output` input item
with the same `call_id`.

Models with `capabilities.custom_tools: true` also accept free-form or
grammar-constrained tools:

```json
{
  "type": "custom",
  "name": "sql_query",
  "description": "Produce one read-only SQL query.",
  "format": {
    "type": "grammar",
    "syntax": "regex",
    "definition": "^SELECT .+;$"
  }
}
```

Grammar `syntax` is `regex` or `lark`. Use `format: { "type": "text" }` for a
free-form custom tool. When a `custom_tool_call` is returned, submit its result
in the next request as a `custom_tool_call_output` input item with the matching
`call_id`. `function_call_output` and `custom_tool_call_output` are next-request
input types, distinct from the returned `function_call` and
`custom_tool_call` output items. Tool execution always remains in your
application.

### Responses SSE

Set `"stream": true` for official named Responses events, including
`response.created`, `response.in_progress`, output-item/content-part events,
text and reasoning deltas,
`response.function_call_arguments.delta`/`.done`, and
`response.custom_tool_call_input.delta`/`.done`. Every `response.*` payload
carries a monotonically increasing `sequence_number`, starting at `0`. Ignore
`: keep-alive` comments.

The terminal event is `response.completed` or `response.incomplete`. A
midstream failure emits `response.failed`. Wiro then emits `data: [DONE]` and
closes the Responses stream; the official SDK consumes that sentinel.

## Anthropic Messages

### **POST** /v1/messages

Use a model that includes `anthropic` in `capabilities.endpoints`.

Anthropic SDKs normally send:

- `x-api-key: YOUR_API_KEY` for an API Key Only project, or
  `x-api-key: YOUR_API_KEY:YOUR_API_SECRET` for a Signature project
- `anthropic-version: 2023-06-01` or `anthropic-version: 2026-10-21`
- optional `anthropic-beta` labels, comma-separated or repeated

`anthropic-version` is required, and both versions are answered the same way.
The credential can arrive in `x-api-key` or in
an `Authorization: Bearer` header; when both are sent, they must resolve to the
same complete credential. Beta headers identify requested compatibility
features; they do not override model capabilities. `?beta=true` is also
accepted as a beta-route marker.

```bash
curl -X POST "https://llm.wiro.ai/v1/messages" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude/sonnet-5",
    "max_tokens": 1024,
    "system": "Be concise.",
    "messages": [{
      "role": "user",
      "content": "What is SSE?"
    }],
    "stream": false
  }'
```

`max_tokens` is required and positive. Messages use Anthropic `user` and
`assistant` roles; system instructions belong in the top-level `system` field.
Content can include `text`, model-advertised `image` or `document` input,
`tool_use`, `tool_result`, and supported thinking blocks. Remote media uses
validated public HTTPS, data/base64, or Wiro gateway file references.

Messages is client-history: resend the prior `user`/`assistant` content and
tool blocks required for each turn. It does not use Responses storage or
`previous_response_id`.

Anthropic function tools use `name`, `description`, and `input_schema`.
`tool_choice` supports Anthropic `auto`, `any`, `tool`, and `none` choices.
Anthropic's optional `type: "custom"` still denotes an ordinary client
function tool with `input_schema`; it is not OpenAI's free-form custom grammar
shape. Tool calls are returned as `tool_use`; your application executes them
and sends `tool_result`. Provider-hosted tools, hosted containers, and remote
MCP servers are rejected by this release. Execute `tool_use` blocks only when
`stop_reason` is `tool_use`; do not execute tool data from `max_tokens` or
`refusal` turns.

Structured output uses `output_config`, not `response_format`. This route
accepts `json_schema` only, and always requests it strictly:

```bash
curl -X POST "https://llm.wiro.ai/v1/messages" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude/sonnet-5",
    "max_tokens": 1024,
    "messages": [{
      "role": "user",
      "content": "Who wrote Dune, and in what year?"
    }],
    "output_config": {
      "format": {
        "type": "json_schema",
        "schema": {
          "type": "object",
          "properties": {
            "author": { "type": "string" },
            "year": { "type": "integer" }
          },
          "required": ["author", "year"],
          "additionalProperties": false
        }
      }
    }
  }'
```

`output_config.format` takes exactly `type` and `schema`. Both are required,
and any other key is rejected, including OpenAI's `name` and `strict`. The
gateway applies strict JSON Schema output on this route unconditionally, so the
model must declare `capabilities.strict_json_schema` as well as `json_schema`
in `capabilities.structured_output_modes`. `{"type": "json_object"}` is refused
here for every model. `output_config.effort` is the separate reasoning control
and can be sent alongside `format`. A top-level `response_format` is not a
Messages field and is rejected as an unsupported parameter. Anthropic error
bodies carry only `type` and `message`, so a capability refusal arrives here
without the `code` and `param` fields the OpenAI routes return.

Thinking controls use:

```json
{ "thinking": { "type": "enabled", "budget_tokens": 2048 } }
```

`type` can be `enabled`, `adaptive`, or `disabled`. `thinking` and
`output_config.effort` are this route's names for the model's own
reasoning control, which `capabilities.generation_controls` lists as
`reasoning_effort`, `reasoning_enabled`, or `reasoning_max_tokens`.
`supported_parameters` uses the OpenAI Chat names, so it never lists
`thinking`. Without a `reasoning_max_tokens` control, `budget_tokens`
becomes an effort where the model has one (up to 4,096 tokens is `low`, up
to 16,384 is `medium`, above that `high`) and is left out otherwise; the
response names both changes in `x-wiro-adjusted-parameters` and
`x-wiro-dropped-parameters`. `disabled` is refused with
`unsupported_capability` on a model that cannot turn reasoning off. Check
`capabilities.output` for reasoning output. Do not fabricate or alter
signature or redacted-thinking blocks returned by the model.

Final responses use the Anthropic `message` object with opaque `msg_...` request
IDs; they are not Wiro task IDs. Public output content contains `text` and
`tool_use` blocks. Internal model reasoning is not projected as Anthropic
`thinking` or `redacted_thinking` output. Usage is included only when native
counters are available.

For streaming, set `"stream": true`. The SSE sequence uses Anthropic events
such as `message_start`, `content_block_start`, `content_block_delta`,
`content_block_stop`, `message_delta`, and `message_stop`, with
`: keep-alive` comments while the model works. A midstream failure emits
Anthropic's native `error` event and
closes the connection. A successful stream ends with `message_stop` and
connection close; it does not emit `[DONE]`. Text blocks use `text_delta`, and
`tool_use` blocks use `input_json_delta`. The gateway does not emit
`thinking_delta`.

### Anthropic SDKs and Claude Code

The official Node and Python SDKs must use origin `https://llm.wiro.ai`, not
the OpenAI `/v1` base:

```javascript
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({
  baseURL: 'https://llm.wiro.ai',
  apiKey: process.env.WIRO_API_KEY,
  authToken: null,
});
const message = await client.messages.create({
  model: 'claude/sonnet-5',
  max_tokens: 1024,
  messages: [{ role: 'user', content: 'Hello' }],
});
```

`WIRO_API_KEY` is `YOUR_API_KEY` for an API Key Only project or
`YOUR_API_KEY:YOUR_API_SECRET` for a Signature project. `authToken: null`
keeps an `ANTHROPIC_AUTH_TOKEN` set in the environment out of the request:
some SDK versions send it as a Bearer token beside the key, and two
different credentials return `401`. Python uses the equivalent `base_url`
and `api_key` options; leave `ANTHROPIC_AUTH_TOKEN` unset in the process
that creates the client.

For Claude Code with a Signature project:

```bash
ANTHROPIC_BASE_URL="https://llm.wiro.ai" \
ANTHROPIC_API_KEY="YOUR_API_KEY:YOUR_API_SECRET" \
ANTHROPIC_MODEL="claude/sonnet-5" \
CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1 \
claude
```

For an API Key Only project, set `ANTHROPIC_API_KEY` to `YOUR_API_KEY`.
Model discovery uses Wiro's `/v1/models` route with `limit=1000`.
Claude Code adds only discovered IDs containing
`claude` or `anthropic` to its picker; set `ANTHROPIC_MODEL` explicitly for
any other compatible ID. Native Messages, client tools,
streaming, beta headers, thinking continuation, and token-counting calls remain
subject to the selected model's advertised capabilities. Provider-hosted tools
remain outside this release even when a client beta can describe them.

### **POST** /v1/messages/count_tokens

```bash
curl -X POST "https://llm.wiro.ai/v1/messages/count_tokens" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude/sonnet-5",
    "system": "Be concise.",
    "messages": [{ "role": "user", "content": "Hello" }]
  }'
```

```json
{ "input_tokens": 141 }
```

This is a local preflight estimate over the submitted Anthropic payload, not
authoritative billing or provider-native usage. It is computed from the size
of the request and errs high, so use it to check that a request fits the
model's context window; the billed `input_tokens` of the same request are
usually lower. The response says so in
`x-wiro-token-count-mode: conservative-estimate-v1`. The estimate endpoint is
part of the Anthropic compatibility route; the model catalog does not label
it as native token counting.
## PII Protection

Every protocol route takes the [PII Protection](/docs/pii-protection) levels:
`"off"`, `"ai"`, `"client"` and `"live"`. The gateway passes the level to the
run it starts, so a request at a level gets the masking a
[Run](/docs/run-a-model#run-pii-protection) at that level gets, with the same
checks and refusals. A request that names no level runs at `"off"`. When a
[PII Protection rule](/docs/pii-protection#pii-protection-rules) covers the
request, `"ai"` is the lowest level: a request that names no level, or `"off"`,
runs at `"ai"`.

Name the level in either of two ways:

- the body field `piiprotection` on Chat Completions, Responses and Messages;
  the OpenAI Python SDK sends it through `extra_body`;
- the header `x-wiro-pii-protection`, for a client that can add a header but
  not a body field: `defaultHeaders` in the OpenAI SDK (`default_headers` in
  Python), `"ANTHROPIC_CUSTOM_HEADERS": "x-wiro-pii-protection: ai"` in Claude
  Code's settings `env`, or `headers` in the AI SDK.

The body field is read as Run reads it: `""` and `null` name no level, and a
value that is not a level, `true`, `false` and one of only spaces included,
gets HTTP `400` `invalid_parameter` on `piiprotection`. The header names a
level or is left out: an empty one, or one that is not a level, gets HTTP
`400` `invalid_header` on `x-wiro-pii-protection`. A body field and a header
that name different levels get HTTP `400` on `piiprotection`. `piimap` (at `"ai"`) and `piinew` (at
`"client"` and `"live"`) go to the run as you send them.
`/v1/messages/count_tokens` runs no model: it leaves the three fields out,
names them in `x-wiro-dropped-parameters`, and ignores the header.

```bash
curl -X POST "https://llm.wiro.ai/v1/chat/completions" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "x-wiro-pii-protection: ai" \
  -d '{
    "model": "openai/gpt-5-6-sol",
    "messages": [
      { "role": "user", "content": "Write a two-line welcome note to Maya Lopez, maya.lopez@example.com." }
    ]
  }'
```

The answer adds the run's PII result at the top level, by Run's names:
`piiprotection` (the level applied), `piimasked` (how many different
placeholders the run's text holds) and, when they apply, `piiwarning`,
`piinames` and `piiadded`. Chat has them on the completion and on the first
chunk of a stream, Responses on the `response` object and in every streamed
event that carries it, and Messages on the message and on `message_start`. At
`"off"` there are none.

```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "model": "openai/gpt-5-6-sol",
  "piiprotection": "ai",
  "piimasked": 2,
  "choices": [{
    "index": 0,
    "message": {
      "role": "assistant",
      "content": "Welcome aboard, Maya Lopez! We sent your sign-in link to maya.lopez@example.com."
    },
    "finish_reason": "stop"
  }]
}
```

- At `"ai"` the model reads placeholders such as `[PERSON_1]`, and the text you
  get back carries the values again, in tool-call arguments too, streamed or
  not.
- At `"client"` and `"live"` Wiro keeps no value. Mask the text in your own
  client and list your placeholders in `piinew`. The answer holds
  placeholders, `piinames` gives each of yours its final name, and `piiadded`
  lists once the values Wiro masked in transit. Keep them: Wiro does not. The
  steps are in
  [PII Protection in your own client](/docs/agent-chat-integration#pii-client-and-live).
- Each request asks for protection itself: unless a rule covers your requests,
  send the level on every turn, or that turn's text reaches the model as it is.
- Send the same `session_id` on every turn of a Chat or Messages conversation:
  at `"ai"` a value then keeps its placeholder from turn to turn.
- A protected Responses turn is never stored: `store` left out reads as
  `false`, and `store: true` gets HTTP `400` on `store`. Continue the
  conversation by sending it again in `input`. A request that only a rule
  protects isn't refused for `store: true`: it gets its answer, which says
  `store: false`.

A refused request runs nothing and is not billed:

| Refusal | HTTP | `code` and `param` |
| --- | --- | --- |
| A level, `piimap` or `piinew` that is not valid | `400` | `invalid_parameter` on that field (`invalid_header` for the header) |
| A level on a model that does not take PII Protection | `400` | `unsupported_parameter` on `piiprotection` |
| More than 2,000,000 characters of text, or more than 5,000 separate texts | `400` | `context_length_exceeded` |
| Messages Wiro could not read | `400` | `invalid_request` on `messages` (`input` on Responses) |
| PII Protection could not be applied | `503` | `pii_protection_unavailable`; send the request again |

Anthropic routes carry each refusal in their own error shape, with type
`invalid_request_error` for the `400`s and `api_error` for the `503`, and word
the size refusal `prompt is too long`, as Anthropic's clients expect. On a
streamed Responses request, a refusal from the run ends the stream with
`response.failed` carrying the code; the gateway's own checks, such as a level
that is not valid or `store: true`, answer HTTP `400` before the stream starts.

## Generation metadata

### **GET** /v1/generation?id=

Look up terminal metadata using the exact public ID emitted by the protocol
route: the response `id` for Chat or Responses, and the `request-id`
response header for Messages. The equivalent path form is
`GET /v1/generation/{public-id}`.

```bash
curl "https://llm.wiro.ai/v1/generation?id=resp_01HZX7Y8Q9" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

```json
{
  "data": {
    "id": "resp_01HZX7Y8Q9",
    "model": "openai/gpt-5-6-sol",
    "protocol": "responses",
    "status": "completed",
    "created_at": "2026-08-21T12:00:00.000Z",
    "completed_at": "2026-08-21T12:00:03.000Z",
    "usage": {
      "input_tokens": 20,
      "input_tokens_details": {
        "cached_tokens": 0,
        "cache_write_tokens": 0
      },
      "output_tokens": 12,
      "output_tokens_details": {
        "reasoning_tokens": 4
      },
      "total_tokens": 32
    },
    "upstream_metered_cost": 0.0021,
    "upstream_elapsed_seconds": 3
  }
}
```

`protocol` is `chat`, `messages`, or `responses`. `status` is
`completed`, `failed`, or `incomplete`. `created_at` and `completed_at` are ISO
8601 strings.

When token counters are available, `usage` follows the selected protocol:

- `responses`: `input_tokens`, `input_tokens_details` with `cached_tokens` and
  `cache_write_tokens`, `output_tokens`,
  `output_tokens_details.reasoning_tokens`, and `total_tokens`.
- `chat`: `prompt_tokens`, optional `prompt_tokens_details`,
  `completion_tokens`, optional `completion_tokens_details`, and
  `total_tokens`.
- `messages`: `input_tokens`, `output_tokens`, and nullable
  `cache_creation_input_tokens` and `cache_read_input_tokens`. This shape does
  not add `total_tokens`.

`usage` is `null` when no valid counters were recorded.
`upstream_metered_cost` and `upstream_elapsed_seconds` are finite upstream task
counters when available, otherwise `null`; cost is not duplicated inside
metadata `usage`.

Only the owning authenticated project can read a generation. Missing, expired,
and foreign IDs all return `generation_not_found`. This endpoint is terminal
observability metadata, not task output: it does not return a Wiro task ID,
generated content, or continuation state. Read generated content from the
original protocol JSON or SSE response.

## Deliberate boundaries

The Direct LLM Gateway does not currently provide:

- provider-hosted web search, file search, code interpreter, computer-use, or
  remote MCP tool execution; Wiro returns tool calls for your client to run
- a native Gemini `generateContent` protocol
- embeddings or reranking
- automatic model routing or fallback routing
- bring-your-own-provider-key (BYOK) execution
- dedicated image, audio, or video generation through the Chat, Responses, or
  Messages routes
- the legacy `/v1/completions` endpoint

Use Wiro's normal [Run or /sync APIs](/docs/run-a-model) for supported finite
media-generation models. Image, video and document **input** to an LLM is
distinct from media generation and remains available when the selected model
advertises it.
Remote media fetches must use public HTTPS; validated data/base64 sources and
Wiro gateway file IDs are accepted only where the selected protocol/model
supports them. Provider-native file IDs are not interchangeable.

## Errors

Error responses preserve the selected public protocol:

- Chat, Responses, model, and generation errors use the
  OpenAI-style `{ "error": { "message", "type", "param", "code" } }` shape.
- Anthropic routes use
  `{ "type": "error", "error": { "type", "message" } }`.

Generic `/sync` waits on `api.wiro.ai` use the normal Wiro `result`/`errors`
envelope.

After a stream starts, inspect SSE events rather than the HTTP status: Chat emits an error `data:` frame followed by `[DONE]`, Responses emits
`response.failed`, and Anthropic emits `error`.

A model that a [Model Access](/docs/model-access) rule of the key's workspace
blocks (Wiro error code `92`) is refused before it runs with HTTP `403` and
Wiro's message, which names the rule. Chat and Responses return type
`permission_error`, code `model_not_allowed` and param `model`; Anthropic routes
return type `permission_error`. Nothing runs and nothing is charged, and sending
the request again does not help: use a model the rules allow, or ask someone who
manages the rule to change it. A streamed Responses request ends with
`response.failed` carrying code `model_not_allowed` instead, like other errors
that happen when the run is submitted.

```json
{
  "error": {
    "message": "The LLM gateway can only use selected models, and openai/gpt-6-2-astra is not one of them. Model Access rules decide which models can run.",
    "type": "permission_error",
    "code": "model_not_allowed",
    "param": "model"
  }
}
```

A run refused by a [spend limit](/docs/spend-limits) of
the key's workspace (Wiro error code `93`) gets HTTP `402` with Wiro's message,
which names the limit and when it resets. Chat and Responses return type
`insufficient_quota`, code `spend_limit_reached` and param `null`; Anthropic
routes return type `billing_error`. Nothing runs and nothing is charged, and
SDKs do not retry it: send the request again only after the limit resets or is
raised. A streamed Responses request ends with `response.failed` carrying code
`spend_limit_reached` instead, like other errors that happen when the run is
submitted.

```json
{
  "error": {
    "message": "This API key's monthly spend limit is reached ($50.20 of $50.00). It resets on December 1, 2026 at 00:00 UTC.",
    "type": "insufficient_quota",
    "code": "spend_limit_reached",
    "param": null
  }
}
```

A request the project's [Key Access](/docs/projects#key-access) does not allow,
such as a model request with a Read Access key or a file list with a Run Access
key, gets HTTP `403` with type `permission_error` and the message `The project
is not permitted to perform this request.` OpenAI-shaped errors also carry code
`permission_denied`. Nothing runs and nothing is charged, and sending the
request again does not help: use a project whose Key Access allows the request
(see [Key Access](/docs/completions-api#gateway-key-access)).

```json
{
  "error": {
    "message": "The project is not permitted to perform this request.",
    "type": "permission_error",
    "code": "permission_denied",
    "param": null
  }
}
```

A run refused for what the request holds (Wiro error code `120`, `121` or `122`)
gets HTTP `400`. Chat and Responses return Wiro's message with type
`invalid_request_error` and code `invalid_request` for `120` (a parameter that
is missing or not valid), `context_length_exceeded` for `121` (messages, tools
or tool outputs over Run's size limits) and `continuation_state_unavailable` for
`122` (the earlier turn a continuation points at can no longer be used); a
Responses request that sent `previous_response_id` gets code
`previous_response_not_found` with param `previous_response_id` instead.
Anthropic routes return type `invalid_request_error` with Wiro's message, except
that a `121` message there starts with `prompt is too long`. Nothing runs and
nothing is charged, and the same request fails the same way: change it before
sending it again. A streamed Responses request ends with `response.failed`
carrying the same code instead, like other errors that happen when the run is
submitted.

Common codes include `invalid_model`, `model_not_found`,
`unsupported_model_type`, `unsupported_parameter`, `response_not_found`,
`response_chain_too_deep`, `invalid_generation_id`, `generation_not_found`,
`completion_timeout`, `model_execution_failed`, `task_cancelled`,
`unsupported_capability`, and `media_limit_exceeded`. Files routes can also
return `file_not_found`, `file_too_large`, `invalid_multipart`, `missing_file`,
`invalid_filename`, `invalid_media_type`, `invalid_pagination`,
`invalid_query`, `file_catalog_too_large`, `file_content_unavailable`,
`file_api_unavailable`, and `invalid_file_response`.

`completion_timeout` means the model was still running when the gateway's
40-minute limit ran out; the limit applies to streamed requests too. A streamed
request ends with the error event above, and Anthropic routes report type
`timeout_error`. A non-streamed request, or a streamed one that had not sent any
output yet, is stopped and is not billed. Once a streamed request has sent part
of its answer (text, reasoning or a tool call), the run is billed as usual: the
model finishes it, but the stream has ended and the rest is not sent. When an
answer can take longer, ask for a shorter one with a lower `max_tokens`,
`max_completion_tokens` or `max_output_tokens`, or split the work across
requests. A Wiro-hosted model does not run into this limit: it stops writing a
few minutes before it and returns what it has written with finish reason
`length`, billed as usual.

A non-streamed request that is still running after 60 seconds gets its HTTP
`200` headers early, then a newline every 15 seconds, so proxies do not close
the quiet connection. The JSON body follows the newlines and parses as usual. A
failure after that point, `completion_timeout` included, arrives as the error
object in that `200` body, whatever status it would otherwise have had, and SDKs
neither raise nor retry it. Check the body for `error` before reading the
result, and decide retries from `error.code`. Streaming reports failures as
events instead.

Anthropic-route error bodies, streamed or not, carry no code; key on
`error.type` there. `overloaded_error` is `provider_overloaded` and
`timeout_error` is `completion_timeout`, while `gateway_shutting_down`,
`provider_unavailable`, `authentication_service_unavailable` and
`pii_protection_unavailable` read `api_error`, like other server failures.

`gateway_shutting_down` (HTTP `503`, or in the `200` body of a non-streamed
response that has started) means the gateway was restarting. A request that
arrived during the restart did not run, and one that was already running was
stopped. Neither is billed; send the same request again.

`unsupported_capability` means the model does not declare something the request
asked for. A structured-output mode missing from
`capabilities.structured_output_modes` carries `param: "response_format"` and
the message `Model '<id>' does not support json_object structured output`;
`"strict": true` on a model without `capabilities.strict_json_schema` uses the
same code with `does not support strict JSON Schema output`; tool controls on a
model that declares neither `function_tools` nor `custom_tools` carry
`param: "tool_choice"`. The request is refused during validation, so no task is
created and nothing is billed. Anthropic routes report the same refusal in the
Anthropic error shape, which carries only `type` and `message`.

A picture, video or document in the latest message that the model does not read
gets the same code with `does not support image input`,
`does not support video input` or `does not support document input`; one in an
earlier turn reaches the model as a short placeholder instead.
`media_limit_exceeded` (HTTP `400`) means the latest message carries more
pictures, videos or files than the model reads in one request, and the message
names the limit, as in
`reads at most 1 video in one request, and this turn has 2`. Both are refused
before any run, so nothing is billed.

Gateway-origin and upstream execution failures use HTTP `500` with their
specific error code; the public protocol does not return HTTP `502`. Other
statuses carry their code the same way: `completion_timeout` is `504`;
`provider_overloaded` is `503` (`529` on Anthropic routes); and
`provider_unavailable`, `authentication_service_unavailable`,
`pii_protection_unavailable` and `gateway_shutting_down` are `503`. The `503` and `529` errors can be retried.
Once a non-streamed response has started, every failure arrives in its `200`
body instead.
Responses under `/v1` include `ratelimit-limit`, `ratelimit-remaining`,
`ratelimit-reset`, `request-id`, and `x-request-id`. A request over that rate
limit gets HTTP `429` with code `rate_limit_exceeded` and a `retry-after`
header. A run refused at your Wiro concurrency limit (error code `96`) also
arrives as HTTP `429`, with error type `rate_limit_error`, Wiro's
message and `retry-after`; a streamed Responses request ends with
`response.failed` carrying code `rate_limit_exceeded` instead, like other errors
that happen when the run is submitted. See
[Concurrency Limits](/docs/concurrency-limits#concurrency-handling-code-96).

`concurrent_execution_limit` (HTTP `429`, type `rate_limit_error`) means too
many requests were already running when this one arrived, usually from the
same API key. The request is refused before the model runs, on every route and
with or without streaming, so no task is created and nothing is billed. The
response has no `retry-after` header: send the request again after a short
wait that grows with each attempt, for example 1, 2, 4 and 8 seconds, or run
fewer requests at once.

Protocol execution POST bodies must be JSON and are limited to 40 MiB. The
messages, tools and tool outputs in one request are limited to 32 MiB
together; some models take less, and the error message names the limit. One
text block, text document or tool output is limited to 16 MiB. A request over
the body or conversation limit gets HTTP `400` with code
`context_length_exceeded` (on Anthropic routes, a message that starts with
`prompt is too long`), so an agent can compact its history and send it again.
A single block over 16 MiB gets HTTP `400` with code `payload_too_large`. Files
uploads are multipart and use the separate 50 MiB file limit.

Unsupported fields that could change execution fail instead of being silently
accepted. A model task can also fail after HTTP validation; preserve the
protocol error and status rather than treating every `2xx` task creation as a
successful model answer.
