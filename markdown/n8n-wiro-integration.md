# n8n Wiro Integration

Run any Wiro AI model from your n8n workflows: video, image, audio, LLM, 3D, and more.

## Overview

[n8n](https://n8n.io) is a powerful workflow automation platform. The **Wiro AI** community node, published on npm as `@wiro-ai/n8n-nodes-wiro`, runs any model in the Wiro AI catalog from a single node.

Pick a model from a searchable list and its inputs load into the node with their default values. The node starts a task on Wiro, waits for it to finish and returns the output files, or the reply of a text model. It also works as a tool for an n8n AI Agent.

### Links

- [npm: @wiro-ai/n8n-nodes-wiro](https://www.npmjs.com/package/@wiro-ai/n8n-nodes-wiro)
- [GitHub: wiroai/n8n-nodes-wiro](https://github.com/wiroai/n8n-nodes-wiro)
- [n8n: Wiro AI integration (verified)](https://n8n.io/integrations/wiro-ai/)
- [n8n Community Nodes Installation Guide](https://docs.n8n.io/integrations/community-nodes/installation/)
- [Wiro Model Catalog](https://wiro.ai/models): browse all available models

## Available Model Categories

| Category | Models | Examples |
|----------|--------|----------|
| Video Generation | Text-to-video, image-to-video | Veo 3.1, Kling V3, Seedance, Hailuo, PixVerse, Runway |
| Image Generation | Text-to-image, style transfer | GPT Image 2.6 Sunburst, Flux 2 Pro, Seedream, Nano Banana, Qwen Image |
| Image Editing | Try-on, face swap, background removal | Virtual Try-On, Face Swap, Prompt-based Editing, Style Transfer |
| Audio & Speech | TTS, STT, voice clone, music | ElevenLabs TTS, Gemini TTS, Whisper STT, Voice Clone |
| LLM Chat | Chat completion, document Q&A | GPT-5.2, GPT-6.1 Terra, Gemini 3, Claude Fable 5.2 |
| 3D Generation | Image/text to 3D | Trellis 2, Hunyuan3D 2.1 |
| Translation | Multi-language with image support | Gemma-based (4B, 12B, 27B) |
| E-Commerce | Product photos, ads, templates | Product Photoshoot, Shopify Templates, UGC Creator |
| HR Tools | CV analysis, job descriptions | CV Evaluator, Resume Parser, Culture Fit |

## Wiro AI Node

| Resource | Operation | What it does |
|----------|-----------|--------------|
| Model | Run | Runs a model with your inputs and returns its outputs |
| Task | Get | Reads a task by its ID, with its status and outputs |
| Task | Wait | Waits until a task finishes, then returns its outputs |

- **Model**: pick the model from the searchable list, paste its wiro.ai link, or type it as `owner/model`, such as `pruna/p-image`.
- **Inputs**: the inputs of the model you picked load into the node with their default values. Required inputs are always shown; add advanced ones with **Add input to send**. Fill them in or map them from the incoming item. File inputs take public URLs; separate several URLs with commas.
- **Wait for Completion** is on by default, and the node waits up to 20 minutes (change it with **Max Wait Time**). Turn it off to get the task ID at once, then read the task later with **Task > Get** or **Task > Wait**.

The node returns the task with its output files and cost:

```json
{
  "taskId": "5986221",
  "status": "completed",
  "model": "pruna/p-image",
  "url": "https://cdn1.wiro.ai/xyz/0.png",
  "urls": ["https://cdn1.wiro.ai/xyz/0.png"],
  "costUsd": 0.005,
  "elapsedSeconds": 3
}
```

| Field | What it holds |
|-------|---------------|
| `taskId` | The ID of the Wiro task |
| `status` | `queued`, `running`, `completed`, `failed` or `cancelled` |
| `model` | The model, as `owner/model` |
| `url` | The first output file. The link begins with `https://cdn1.wiro.ai/`, or with `https://api.wiro.ai/v1/File/` for a file [stored in Istanbul](/docs/data-storage#data-storage-links) |
| `urls` | Every output file |
| `text` | The reply of a text model |
| `costUsd` | What the task cost, in US dollars |
| `elapsedSeconds` | How long the task ran |

A task that fails or is cancelled stops the node with an error. To handle it in its own branch, set the node's **On Error** setting to **Continue (using error output)**. A task still running when the wait ends comes back with `status: "running"`: read it later with **Task > Wait** and the same task ID instead of starting it again.

## Installation

Install the community node package in your n8n instance:

### From the nodes panel

The Wiro AI node is [verified by n8n](https://n8n.io/integrations/wiro-ai/). An instance owner can search for **Wiro AI** in the nodes panel of the workflow editor and install it, on n8n Cloud and on self-hosted instances that show verified community nodes. After that, everyone on the instance can add it to their workflows.

### Via n8n UI (Recommended)

1. Open your n8n instance
2. Go to **Settings → Community Nodes**
3. Click **Install a community node**
4. Enter: `@wiro-ai/n8n-nodes-wiro`
5. Click **Install**

### Via Command Line

```bash
npm install @wiro-ai/n8n-nodes-wiro
```

Run it in `~/.n8n/nodes`, then restart n8n.

## Authentication

The node signs in to Wiro with an **API Key**, the default, or with **OAuth2**: pick one in the menu at the top right of the credential window. Workflows built before OAuth2 existed keep their API key.

### API Key

Works in every n8n, with both [Wiro authentication methods](/docs/authentication):

1. Go to **Credentials → Add new → Wiro AI API** in n8n
2. Paste the project's **API Key**. If the project uses signature authentication, also paste its **API Secret**: the node then signs every request with HMAC-SHA256 and never sends the secret.
3. Click **Save**, and n8n checks the key

Get your credentials at [wiro.ai/panel/project](https://wiro.ai/panel/project/new).

### OAuth2 (n8n Cloud, or n8n at localhost)

Sign in with your Wiro account instead of pasting a key:

1. In the Wiro AI node, open **Credential** and choose **Create new credential**
2. In the menu at the top right of the credential window, pick **OAuth2**
3. Click **Connect** and sign in to Wiro
4. Pick the project the node runs models in and how long the connection lasts, then click **Allow**

Pick a project whose API key has Run or Full access. A project with an IP whitelist can't be picked, on n8n Cloud or at localhost: the sign-in page shows it but doesn't let you pick it. To use one, connect with the API key instead, from an n8n whose address is on the whitelist. The connection lasts 90 days unless you pick another length, from 7 days to unlimited, and n8n renews its access until then. Change it or disconnect it under [Projects, Connected Apps](https://wiro.ai/panel/project?view=apps) in the panel.

Sign-in with Wiro works on n8n Cloud and in n8n at localhost, where the credential's **OAuth Redirect URL** starts with `http://localhost` or `http://127.0.0.1`. Self-hosted n8n at any other address signs in with the API key. Sign-in with Wiro needs version 1.1.0 of the node or later, and n8n Cloud installs the latest version that n8n has verified.

With either method, runs are billed to the wallet of the project's workspace.

## Usage

Search the node picker for "Wiro AI" and add the node with the **Run a model** action, then pick the model.

### Example: Generate an Image with P-Image

1. Add the **Wiro AI** node with the **Run a model** action
2. In **Model**, search for `p-image` and pick `pruna/p-image`
3. Under **Inputs**, set **Prompt** to `A red bicycle on a sunny street`
4. Run the workflow: `url` in the output links to the image

### Example: Generate a Video with Kling V3

1. Add the **Wiro AI** node and pick `klingai/kling-v3` in **Model**
2. Set **Prompt** to `A cat astronaut floating in space`, and leave **Duration** and **Ratio** at their defaults or pick others
3. Run the workflow: `url` in the output links to the video

### Example: Turn an LLM Reply into an Image

1. Add a Wiro AI node with `openai/gpt-6-1-terra` and a **Prompt** that asks for one image prompt. Its reply is in `text`
2. Add a second Wiro AI node with `pruna/p-image` and map its **Prompt** to `{{ $json.text }}`
3. Run the workflow: `url` in the second node's output links to the image

The [package README](https://github.com/wiroai/n8n-nodes-wiro#example-workflow) has this workflow as JSON that you can paste into n8n.

## Compatibility

| Requirement | Version |
|-------------|---------|
| n8n | v1.85.0+ |
| Package | `@wiro-ai/n8n-nodes-wiro@latest` |
