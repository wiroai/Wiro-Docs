# Realtime Text to Speech

Build streaming text-to-speech apps with realtime AI models.

## Overview

Realtime text-to-speech models convert text into streaming audio. Unlike standard TTS that processes a full prompt and returns an audio file, realtime TTS streams AI-generated speech as a continuous PCM audio stream over a WebSocket connection, in real time. The text prompt is submitted via [POST /Run](/docs/run-a-model), not over the WebSocket. The WebSocket carries only task events (`task_info`, `task_stream_ready`, etc.), binary audio frames, and control messages (`task_session_end`).

No microphone is required. The flow is one-directional: text goes in, audio comes out.

The flow is:

1. **Run** the realtime TTS model via [POST /Run](/docs/run-a-model) with your text prompt in the parameters
2. **Connect** to the WebSocket and send `task_info` with your `socketaccesstoken`
3. **Wait** for `task_stream_ready`: the model has loaded and is generating audio
4. **Receive** AI audio as binary frames and play them
5. **End** the session with `task_session_end` or wait for the stream to finish naturally

## How It Differs from Realtime Voice Conversation

| | Realtime Voice Conversation | Realtime Text to Speech |
|---|---|---|
| Input | Microphone audio (streamed) | Text (sent with the run request) |
| Output | AI audio + transcripts | AI audio only |
| Direction | Bidirectional (client ↔ server) | Server → client only |
| Microphone | Required | Not required |
| Transcripts | `TRANSCRIPT_USER:` / `TRANSCRIPT_AI:` via `task_output` | None |
| Use case | Interactive voice chat | Narration, voiceover, assistants |

## Run Parameters

Each realtime TTS model has its own set of parameters. Use [POST /Tool/Detail](/docs/models) to discover the exact parameters for a specific model. See [Model Parameters](/docs/model-parameters) for parameter types.

Browse available realtime TTS models on the [models page](https://wiro.ai/models) (filter by **Realtime TTS** category). Common parameters typically include the input text and an optional reference audio clip for voice cloning. Example run for MOSS-TTS-Realtime:

```bash
curl -X POST "https://api.wiro.ai/v1/Run/openmoss/moss-tts-realtime" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "text": "Hello, this is a realtime text-to-speech demo."
  }'
```

> **Important:** Parameters vary per model. Always check the model's detail page or use `/Tool/Detail` to get the exact parameter list before integrating. The run response returns a `socketaccesstoken` used to subscribe to the WebSocket.

## Connection & Registration

After running the task, connect to the WebSocket and register with `task_info`:

```javascript
var ws = new WebSocket("wss://socket.wiro.ai/v1");

ws.onopen = function() {
  ws.send(JSON.stringify({
    type: "task_info",
    tasktoken: "YOUR_SOCKET_ACCESS_TOKEN"
  }));
};
```

> **Note:** Both standard and realtime models use `type: "task_info"` with `tasktoken` to register on the WebSocket. The registration flow is identical to [Realtime Voice Conversation](/docs/realtime-voice-conversation).

## Realtime Events

During a realtime TTS session, you'll receive these WebSocket events:

| Event | Description |
|-------|-------------|
| `task_stream_ready` | Session is ready: the model is generating audio and will begin sending chunks |
| `task_stream_end` | The model finished generating audio for the current segment |
| `task_output` | Sent only when the session fails: `message` starts with `ERROR:` and says why (see When a Session Fails) |
| `task_cost` | Cost update: includes `turnCost`, `cumulativeCost`, and `usage` (raw cost breakdown from the model provider) |
| `task_session_stopped` | The server is ending the session after the turn that reached a spend limit or used up the balance: `reason` is `spend_limit` or `balance`, with `code` and `message`. The closing events follow (see Ending a Session) |
| `task_end` | The model process has exited. Post-processing follows. Wait for `task_postprocess_end` to close the connection. |
| `task_postprocess_end` | Post-processing is complete. Safe to close the WebSocket connection. |

The lifecycle events listed on the [WebSocket](/docs/websocket) page arrive too: `task_accept` to `task_assign` before `task_stream_ready`, then `task_start`, `task_output_full` and `task_postprocess_start` after the audio. In a TTS session `task_start` comes after `task_stream_end`, so it is not the sign that audio is coming: `task_stream_ready` is.

> **`task_output` means the session failed.** Unlike voice conversation, TTS sessions do not produce transcript events. The input text is already known (you provided it), and the AI output is audio, not text. The only `task_output` a TTS session sends is an error.

### Event Sequence

A typical TTS session produces events in this order:

```
task_stream_ready       ← model is ready, audio chunks start arriving
[binary frames]         ← PCM audio data (many frames)
task_stream_end         ← audio generation complete for this segment
task_start              ← lifecycle event, sent after the audio
task_output_full        ← lifecycle event
task_end                ← model process exited
task_cost               ← cost for this segment
task_postprocess_start  ← final output preparation
task_postprocess_end    ← last event: safe to close the WebSocket
```

`task_cost` can also come right after `task_postprocess_start`. `task_postprocess_end` is always the last event.

### When a Session Fails

A TTS session that fails sends a `task_output` event whose `message` is `ERROR:` followed by the reason:

```json
{
  "type": "task_output",
  "id": "534574",
  "message": "ERROR:Text is empty: provide a text to synthesize.",
  "result": true,
  "success": null,
  "terminal": false,
  "exitCode": null
}
```

A request the model cannot speak, such as an empty text, is refused before `task_stream_ready`, so no audio arrives. A failure during generation comes after `task_stream_ready`, when some audio may already have arrived. Either way no more audio follows, `task_stream_end` may not come, and the session closes with the usual events. For the empty text above they are:

```
task_start
task_output             ← the ERROR: line above
task_start              ← sent a second time
task_output_full
task_end
task_postprocess_start
task_postprocess_end    ← success true, exitCode 0
```

`task_postprocess_end` still reports `success` `true` and `exitCode` `0`, so the `ERROR:` line is the only sign that the session failed. Treat it as the failure: show the text after `ERROR:` and keep listening until `task_postprocess_end`. A session can also fail the standard way, with `task_postprocess_end` reporting `success` `false` and a non-zero `exitCode`, so check for both.

## Audio Format

Audio flows in one direction only: **server → client**. The client does not send any audio.

| Property | Value |
|----------|-------|
| Format | PCM (raw, uncompressed) |
| Bit depth | 16-bit signed integer (Int16) |
| Sample rate | 24,000 Hz (24 kHz) |
| Channels | Mono (1 channel) |
| Byte order | Little-endian |
| Chunk size | Variable (typically 200 ms = 4,800 samples = 9,600 bytes) |

### Binary Frame Format

Every binary WebSocket frame from the server is structured as:

```
[task id]|[PCM audio data]
```

The frame starts with the task's `id` as text, the same value as the `id` field of the JSON events (for example `534574`). The pipe character `|` (0x7C) separates it from the raw audio bytes. Your socket access token is not in the frame. To extract the audio:

1. Find the first `|` byte in the binary frame
2. Everything after it is raw PCM Int16 audio data
3. Convert Int16 samples to your playback format (e.g., Float32 for Web Audio API)

If one socket follows several tasks, the `id` before the `|` tells you which task a frame belongs to.

> **Client → server:** In TTS mode, you do not send binary audio frames. The only messages you send are `task_info` (to register) and `task_session_end` (to end the session).

## Receiving AI Audio

AI speech arrives as binary WebSocket frames in PCM Int16 24 kHz format. To play them:

1. Check if the incoming message is binary (a `Blob` in JavaScript, `bytes` in Python) before attempting JSON parse
2. Find the pipe `|` separator and extract audio data after it
3. Convert Int16 → Float32 and create an `AudioBuffer`
4. Schedule gapless playback using `AudioBufferSourceNode` to avoid clicks between chunks

### Gapless Playback

Audio arrives in many small chunks. To play them seamlessly:

- Track a `nextPlayTime` variable initialized to `0`
- For each chunk, schedule it at `max(audioContext.currentTime, nextPlayTime)`
- Advance `nextPlayTime` by the chunk's duration
- This ensures chunks play back-to-back with no gaps or overlaps

## Ending a Session

To gracefully end a realtime TTS session, send `task_session_end`:

```json
{
  "type": "task_session_end",
  "tasktoken": "YOUR_SOCKET_ACCESS_TOKEN"
}
```

After sending this, the server will finish any in-progress generation, send final cost events, and then emit `task_postprocess_end`. Wait for `task_postprocess_end` before closing the WebSocket.

For TTS sessions, the stream often ends naturally when the model finishes generating audio for the provided text. In this case, you'll receive `task_stream_end` and then the closing events (see Event Sequence) without needing to send `task_session_end`. However, it's good practice to send it explicitly for a clean shutdown, especially if you want to stop playback early.

The server can also end a session on its own, after the turn that uses up your balance or reaches a [spend limit](/docs/spend-limits). It then sends the same closing events, ending with `task_postprocess_end`.

When a spend limit or the balance ends the session, the server first sends `task_session_stopped`, right after that turn's `task_cost`:

```json
{
  "type": "task_session_stopped",
  "id": "534574",
  "reason": "spend_limit",
  "code": 93,
  "message": "This team's monthly spend limit is reached ($50.00 of $50.00). It resets on December 1, 2026 at 00:00 UTC.",
  "result": true,
  "success": null,
  "terminal": false,
  "exitCode": null
}
```

`reason` is `spend_limit`, with `code` `93`, or `balance`, with `code` `97`. For a spend limit, `message` is the refusal [`/Run`](/docs/run-a-model) would give for that limit, which names it and says when it resets. For the balance it is `The balance ran out, so the session ended.` The event is not a failure: the usual closing events follow, and `task_postprocess_end` reports success. When it arrives, let the audio you already have finish playing, show `message` and keep listening until `task_postprocess_end`. You don't need to send `task_session_end`. The event can also come after you sent `task_session_end`, when that last turn uses up the limit or the balance; the session ends either way. No `task_session_stopped` is sent when a session ends for any other reason.

> **Safety:** If the client disconnects without sending `task_session_end`, the server automatically terminates the session to prevent the pipeline from running indefinitely (and the provider from continuing to charge). Always send `task_session_end` explicitly for a clean shutdown.

> **Insufficient balance:** The session is charged turn by turn as it runs. When a charged turn uses up your available balance (the team wallet's balance when you use a team project's API key), the server stops the session right after that turn. That turn is charged in full, and so is any final usage reported while the session closes, so your balance can end slightly below zero. You still receive the final `task_cost` and `task_end` events, and `task_session_stopped` with `reason` `balance` and `code` `97` says why the session ended.

## Code Examples

### JavaScript

```javascript
// Realtime TTS Session — Connect, Receive Audio, and Play

var socketToken = 'YOUR_SOCKET_ACCESS_TOKEN';
var ws = new WebSocket('wss://socket.wiro.ai/v1');

// Audio playback state
var playCtx = new AudioContext({ sampleRate: 24000 });
var nextPlayTime = 0;

ws.onopen = function() {
  ws.send(JSON.stringify({
    type: 'task_info',
    tasktoken: socketToken
  }));
};

ws.onmessage = function(event) {
  if (event.data instanceof Blob) {
    playAudioChunk(event.data); // defined in "Play Audio" section below
    return;
  }

  var msg = JSON.parse(event.data);

  if (msg.type === 'task_stream_ready') {
    console.log('TTS stream ready — audio chunks incoming');
    nextPlayTime = 0;
  }

  if (msg.type === 'task_stream_end') {
    console.log('Audio generation complete');
  }

  // The only task_output in a TTS session is a failure
  if (msg.type === 'task_output' &&
      String(msg.message).indexOf('ERROR:') === 0) {
    console.error('TTS failed:', msg.message.slice(6));
  }

  if (msg.type === 'task_cost') {
    console.log('Turn cost:', msg.turnCost,
      'Total:', msg.cumulativeCost);
  }

  if (msg.type === 'task_end') {
    console.log('Session ended');
  }

  if (msg.type === 'task_postprocess_end') {
    console.log('Post-processing done — closing');
    ws.close();
  }
};

function endSession() {
  ws.send(JSON.stringify({
    type: 'task_session_end',
    tasktoken: socketToken
  }));
}
```

### Play Audio

```javascript
// Receive and play AI audio (PCM Int16 24kHz)
// Gapless scheduling ensures smooth, uninterrupted playback

function playAudioChunk(blob) {
  blob.arrayBuffer().then(function(buffer) {
    var bytes = new Uint8Array(buffer);

    // Find the pipe separator between the task id and the audio
    var pipeIndex = bytes.indexOf(0x7C);
    if (pipeIndex < 0) return;

    var audioData = buffer.slice(pipeIndex + 1);
    if (audioData.byteLength === 0) return;

    // Convert Int16 → Float32 for Web Audio API
    var int16 = new Int16Array(audioData);
    var float32 = new Float32Array(int16.length);
    for (var i = 0; i < int16.length; i++) {
      float32[i] = int16[i] / 32768.0;
    }

    // Create AudioBuffer and schedule gapless playback
    var audioBuf = playCtx.createBuffer(
      1, float32.length, 24000
    );
    audioBuf.getChannelData(0).set(float32);

    var src = playCtx.createBufferSource();
    src.buffer = audioBuf;
    src.connect(playCtx.destination);

    var now = playCtx.currentTime;
    var startAt = Math.max(now, nextPlayTime);
    src.start(startAt);
    nextPlayTime = startAt + audioBuf.duration;
  });
}
```

### Python

```python
import asyncio
import json
import websockets
import pyaudio

SOCKET_TOKEN = 'YOUR_SOCKET_ACCESS_TOKEN'
SAMPLE_RATE = 24000

async def tts_session():
    uri = 'wss://socket.wiro.ai/v1'
    async with websockets.connect(uri) as ws:
        # Register
        await ws.send(json.dumps({
            'type': 'task_info',
            'tasktoken': SOCKET_TOKEN
        }))

        # Audio output setup (speaker only — no mic needed)
        pa = pyaudio.PyAudio()
        speaker = pa.open(
            format=pyaudio.paInt16,
            channels=1,
            rate=SAMPLE_RATE,
            output=True
        )

        session_active = True

        async def receive():
            nonlocal session_active
            async for msg in ws:
                if isinstance(msg, bytes):
                    # Binary frame: taskid|pcm_data
                    pipe = msg.find(0x7C)
                    if pipe == -1:
                        continue
                    audio = msg[pipe + 1:]
                    speaker.write(audio)
                    continue

                data = json.loads(msg)
                t = data['type']

                if t == 'task_stream_ready':
                    print('TTS stream ready', flush=True)

                elif t == 'task_stream_end':
                    print('Audio generation complete', flush=True)

                elif t == 'task_output' and str(data.get('message')).startswith('ERROR:'):
                    # The only task_output in a TTS session is a failure
                    print('TTS failed:', data['message'][6:], flush=True)

                elif t == 'task_cost':
                    print(f'Cost: {data["cumulativeCost"]}', flush=True)

                elif t == 'task_postprocess_end':
                    print('Session ended', flush=True)
                    session_active = False
                    break

        try:
            await receive()
        finally:
            speaker.stop_stream()
            speaker.close()
            pa.terminate()

asyncio.run(tts_session())
```

### Node.js

```javascript
const WebSocket = require('ws');

const SOCKET_TOKEN = 'YOUR_SOCKET_ACCESS_TOKEN';
const ws = new WebSocket('wss://socket.wiro.ai/v1');

var audioChunks = [];

ws.on('open', () => {
  ws.send(JSON.stringify({
    type: 'task_info',
    tasktoken: SOCKET_TOKEN
  }));
});

ws.on('message', (data, isBinary) => {
  if (isBinary) {
    const buf = Buffer.from(data);
    const pipe = buf.indexOf(0x7C);
    if (pipe !== -1) {
      const audio = buf.slice(pipe + 1);
      audioChunks.push(audio);
      console.log('Audio chunk:', audio.length, 'bytes');
    }
    return;
  }

  const msg = JSON.parse(data.toString());

  if (msg.type === 'task_stream_ready') {
    console.log('TTS stream ready — receiving audio');
    audioChunks = [];
  }

  if (msg.type === 'task_stream_end') {
    console.log('Audio complete:',
      audioChunks.length, 'chunks received');
    // Concatenate and save or pipe to speaker
    var total = Buffer.concat(audioChunks);
    console.log('Total audio:', total.length, 'bytes',
      '(' + (total.length / 2 / 24000).toFixed(1) + 's)');
  }

  // The only task_output in a TTS session is a failure
  if (msg.type === 'task_output' &&
      String(msg.message).startsWith('ERROR:')) {
    console.error('TTS failed:', msg.message.slice(6));
  }

  if (msg.type === 'task_cost') {
    console.log('Cost:', msg.cumulativeCost);
  }

  if (msg.type === 'task_end') {
    console.log('Done');
  }

  if (msg.type === 'task_postprocess_end') {
    ws.close();
  }
});

// End session early (optional — stream ends naturally)
function endSession() {
  ws.send(JSON.stringify({
    type: 'task_session_end',
    tasktoken: SOCKET_TOKEN
  }));
}
```

### Format

```json
{
  "audio_format": {
    "codec": "PCM",
    "bit_depth": "16-bit Int16",
    "sample_rate": 24000,
    "channels": 1,
    "byte_order": "little-endian"
  },
  "binary_frame": {
    "direction": "server → client",
    "format": "taskid|pcm_audio_data",
    "separator": "|",
    "separator_byte": "0x7C"
  },
  "typical_chunk": {
    "samples": 4800,
    "duration_ms": 200,
    "bytes": 9600
  },
  "events": {
    "task_stream_ready": "Audio generation started",
    "task_stream_end": "Audio generation complete",
    "task_output": "Only when the session fails: ERROR:<reason>",
    "task_cost": "Cost per turn + cumulative",
    "task_session_stopped": "A spend limit or the balance is ending the session",
    "task_session_end": "Send to end session early",
    "task_end": "Server ended session",
    "task_postprocess_end": "Post-processing complete — safe to close"
  }
}
```
