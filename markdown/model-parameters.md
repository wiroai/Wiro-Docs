# Model Parameters

Understand parameter types, content types, and how to send inputs to any model.

## Discovering Parameters

Every model has its own set of input parameters. Use the `/Tool/Detail` endpoint to retrieve a model's parameter definitions. The response includes a `parameters` array where each item describes a parameter group with its items:

```json
{
  "parameters": [
    {
      "title": "Input",
      "items": [
        {
          "id": "prompt",
          "type": "textarea",
          "label": "Prompt",
          "required": true,
          "placeholder": "Describe what you want...",
          "note": "Text description of the desired output"
        },
        {
          "id": "inputImage",
          "type": "fileinput",
          "label": "Input Image",
          "required": true,
          "note": "Upload an image or provide a URL"
        }
      ]
    }
  ]
}
```

## Parameter Types

| Type | Description | Example Parameters |
|------|-------------|-------------------|
| `text` | Single-line text input | URLs, names, short strings |
| `textarea` | Multi-line text input | `prompt`, `negative_prompt`, descriptions |
| `select` | Dropdown with predefined options | `outputType`, `language`, `style` |
| `range` | Numeric value (slider) | `width`, `height`, `scale`, `strength` |
| `fileinput` | Single file upload (1 file or 1 URL) | `inputImage`, `inputAudio` |
| `multifileinput` | Multiple files (up to N files/URLs) | `inputDocumentMultiple` |
| `combinefileinput` | Up to N entries (files, URLs, or mixed) | `inputImageClothes`, `inputAll` |

## JSON vs Multipart

The content type depends on whether the model requires file inputs:

| Condition | Content-Type | When to Use |
|-----------|-------------|-------------|
| No file parameters | `application/json` | Text-only models (LLMs, image generation from prompt) |
| Has file parameters | `multipart/form-data` | Models that accept image, audio, video, or document uploads |

> **Tip:** For `fileinput` parameters, use the `{id}Url` suffix to send a URL (e.g., `inputImageUrl`). For `multifileinput`, send comma-separated URLs in the field that puts `Url` before `Multiple` (e.g., `inputDocumentUrlMultiple` for `inputDocumentMultiple`). For `combinefileinput`, pass URLs directly in the original parameter. No suffix is needed. A `fileinput` or `multifileinput` with no URL field takes the URL, or the comma-separated list, in the parameter itself. Every URL must be a public `http(s)` address, and so must any address it redirects to: Wiro doesn't fetch a URL whose host is, or resolves to, a private, loopback or link-local address.

## File Upload Patterns

### Single File (fileinput)

For parameters like `inputImage`, send either a file or a URL. When using multipart, always include both the `{id}` and `{id}Url` fields and leave one empty:

```bash
# Option 1: Upload file — send file in {id}, empty {id}Url
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "inputImage=@/path/to/photo.jpg" \
  -F "inputImageUrl="

# Option 2: Send URL via {id}Url — send empty {id}, URL in {id}Url
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "inputImage=" \
  -F "inputImageUrl=https://example.com/photo.jpg"
```

### Multiple Files (multifileinput)

For parameters like `inputDocumentMultiple`, send either up to N files or a comma-separated list of URLs. The URL list goes in the field that puts `Url` before `Multiple`: `inputDocumentUrlMultiple`. When using multipart, include both fields and leave one empty:

```bash
# Option 1: Upload files in {id}, leave inputDocumentUrlMultiple empty
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "inputDocumentMultiple=@doc1.pdf" \
  -F "inputDocumentMultiple=@doc2.pdf" \
  -F "inputDocumentUrlMultiple="

# Option 2: Send comma-separated URLs in inputDocumentUrlMultiple, leave {id} empty
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "inputDocumentMultiple=" \
  -F "inputDocumentUrlMultiple=https://example.com/doc1.pdf,https://example.com/doc2.pdf"
```

### Combined (combinefileinput)

For parameters like `inputImageClothes`, files and URLs go directly in the same `{id}` field, with no `{id}Url` suffix:

```bash
# Option 1: Upload files — each as a separate {id} entry
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "inputImageClothes=@shirt.jpg" \
  -F "inputImageClothes=@pants.jpg"

# Option 2: Send URLs — each directly in {id}
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "inputImageClothes=https://example.com/shirt.jpg" \
  -F "inputImageClothes=https://example.com/pants.jpg"

# Option 3: Mixed — files and URLs in the same {id} field
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "inputImageClothes=@shirt.jpg" \
  -F "inputImageClothes=https://example.com/pants.jpg"
```

## Common Model Patterns

### Image Generation (text-to-image)

Models like Stable Diffusion, Flux (JSON body, no file uploads):

```json
{
  "prompt": "A futuristic city at sunset",
  "negative_prompt": "blurry, low quality",
  "width": 1024,
  "height": 1024
}
```

### Image-to-Image (upscaler, style transfer)

Models that take an input image (multipart with file upload):

```bash
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "inputImage=@photo.jpg" \
  -F "scale=4"
```

### Virtual Try-On

Multiple image inputs (multipart with multiple files):

```bash
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "inputImageHuman=@person.jpg" \
  -F "inputImageClothes=@shirt.jpg"
```

### LLM / Document Processing

Text prompt with optional document uploads:

```bash
curl -X POST "https://api.wiro.ai/v1/Run/{owner-slug}/{model-slug}" \
  -H "x-api-key: YOUR_API_KEY" \
  -F "inputDocumentMultiple=@resume.pdf" \
  -F "prompt=Extract the candidate name and skills" \
  -F "outputType=json" \
  -F "language=en"
```

> **Note:** LLM responses are available as structured content in `outputs` (with `contenttype: "raw"` containing `prompt`, `raw`, `thinking`, and `answer` fields) and as merged plain text in `debugoutput`. See [Tasks](/docs/tasks) for details.

### Realtime Voice Conversation

Realtime voice models accept configuration parameters (voice, system instructions, audio format, etc.) as JSON. Parameters vary per model. Use `/Tool/Detail` to discover them. The actual audio interaction happens over [WebSocket](/docs/realtime-voice-conversation) after the task starts:

Available realtime models include:
- [openai/gpt-realtime-2-1-mini](https://wiro.ai/models/openai/gpt-realtime-2-1-mini)
- [openai/gpt-realtime-2-1](https://wiro.ai/models/openai/gpt-realtime-2-1)
- [elevenlabs/realtime-conversational-ai](https://wiro.ai/models/elevenlabs/realtime-conversational-ai)

```json
// Example: OpenAI GPT Realtime
{
  "voice": "marin",
  "system_instructions": "You are a helpful voice assistant.",
  "input_audio_format": "audio/pcm",
  "output_audio_format": "audio/pcm",
  "input_audio_rate": "24000",
  "output_audio_rate": "24000"
}
```

### Realtime Text to Speech

Realtime TTS models stream synthesized audio back over [WebSocket](/docs/realtime-text-to-speech) as binary frames. Text is required. Reference audio is optional for voice cloning.

Available realtime TTS models include:
- [openmoss/moss-tts-realtime](https://wiro.ai/models/openmoss/moss-tts-realtime)

```json
{
  "text": "Hello, this is a test of real-time text to speech.",
  "inputAudio": "",
  "temperature": 0.8,
  "topP": 0.6,
  "topK": 30,
  "repetitionPenalty": 1.1,
  "repetitionWindow": 50,
  "maxLength": 3000
}
```

### Realtime Speech to Text

Realtime STT models transcribe audio streamed from the microphone over [WebSocket](/docs/realtime-speech-to-text). No text input is needed: audio is streamed from the microphone. The `transcriptionDelay` controls the speed vs accuracy trade-off.

Available realtime STT models include:
- [mistralai/voxtral-mini-4b-realtime-2602](https://wiro.ai/models/mistralai/voxtral-mini-4b-realtime-2602)

```json
{
  "transcriptionDelay": "balanced"
}
```

### Realtime Music

Realtime music models play a part along with an instrument you stream over [WebSocket](/docs/realtime-music). The run sets what plays and the style to start in; both can change while you play.

Available realtime music models include:
- [google/magenta-realtime-3](https://wiro.ai/models/google/magenta-realtime-3)

```json
{
  "play": ["Bass", "Drums"],
  "style": "Laid-back soul, warm upright bass, brushes"
}
```

## Webhook Callback

All models support an optional `callbackUrl` parameter. When provided, Wiro will POST the task result to your URL when the task completes, so you do not need to poll:

```json
{
  "prompt": "A sunset over mountains",
  "callbackUrl": "https://your-server.com/webhook/wiro"
}
```

Wiro sends a `POST` request with a JSON body (`Content-Type: application/json`) once the task has finished, whether it succeeded or failed: check `pexit` in the body. The body is the task as [`Task/Detail`](/docs/tasks#task-detail) returns it to you, with its parameters and outputs. Like `Task/Detail`, it never says where or how Wiro ran the task (no worker, process or command), and a model's log in `debugoutput` comes without the paths of Wiro's storage. One difference: for a run that failed (`pexit` other than `"0"`), the body's `totalcost` still shows the run's price, while nothing was charged and `Task/Detail` shows `"0"`; a copy of that webhook sent again later can show `"0"` too.

- **A 2xx answer within 30 seconds counts as delivered.** Each try waits at most 30 seconds for your endpoint's answer. Answer with a 2xx as soon as the request arrives, and do slower work after that. Wiro reads only your status code and then closes the connection, so do that work outside the request: work tied to the request, such as its context or cancellation signal, stops when Wiro disconnects.
- **Up to 3 tries.** When your endpoint answers with anything other than a 2xx, does not answer within 30 seconds, or the connection to it fails, Wiro tries again 2 seconds later, up to 3 tries in all.
- **The same webhook can arrive more than once.** An endpoint that took the request but answered late, or with an error, receives it again on the next try, with the same body. Use the task ID (`id` in the body, `taskid` in the Run answer) together with `endtime` to handle each result once: a repeat carries the same `endtime`. If Wiro runs a task again, such as one that failed, more than one webhook can come for the same task ID, each with its own `endtime`: the one with the latest `endtime` carries the task's current result, the one `Task/Detail` returns.
- **Redirects are not followed.** A 3xx answer counts as not delivered, so pass the final address.
- **No authorization header from Wiro.** To check that a webhook comes from your own run, match its task ID with your records.
- **Links to files come as they are.** The `url` of an output begins with `https://cdn1.wiro.ai/`, or with `https://api.wiro.ai/v1/File/` for a file [stored in Istanbul](/docs/data-storage#data-storage-links). If your endpoint checks where a link leads, allow both.
- **The webhook goes out before anything is deleted.** When a [Data Retention](/docs/data-retention) rule covers the run, Wiro deletes its content only after sending the webhook, so the body has the whole result. The links to files in it stop working when the run's time is up: download the files you want to keep. When all 3 tries fail, the content is still deleted when its time is up, so read it with `Task/Detail` before that.

The `callbackUrl` must be a public `http(s)` address. A host that is, or resolves to, a private, loopback or link-local address, or whose name does not resolve when the task ends, gets no webhook; the task still runs. When a webhook does not arrive, poll [`Task/Detail`](/docs/tasks#task-detail) with the task ID to get the result.
