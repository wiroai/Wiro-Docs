# Realtime Voice

Build interactive voice conversation apps with realtime AI models.

## Overview

Realtime voice models enable two-way audio conversations with AI. Unlike standard model runs that process a single input and return a result, realtime sessions maintain a persistent WebSocket connection where you stream microphone audio and receive AI speech in real time.

The flow is:

1. **Run** the realtime model via [POST /Run](/docs/run-a-model) to get a `socketaccesstoken`
2. **Connect** to the WebSocket and send `task_info` with your token
3. **Wait** for `task_stream_ready`: the model is ready to receive audio
4. **Stream** microphone audio as binary frames
5. **Receive** AI audio as binary frames and play them
6. **End** the session with `task_session_end`

## Run Parameters

Each realtime model has its own set of parameters. Use [POST /Tool/Detail](/docs/models) to discover the exact parameters for a specific model. See [Model Parameters](/docs/model-parameters) for details on parameter types.

Available realtime conversation models include:
- [openai/gpt-realtime-mini](https://wiro.ai/models/openai/gpt-realtime-mini): GPT Mini Realtime Voice Assistant
- [openai/gpt-realtime](https://wiro.ai/models/openai/gpt-realtime): GPT Realtime Voice Assistant
- [elevenlabs/realtime-conversational-ai](https://wiro.ai/models/elevenlabs/realtime-conversational-ai): ElevenLabs Conversational AI

Common parameters across realtime models typically include voice selection, system instructions, and audio format settings. Example run for an OpenAI realtime model:

```bash
curl -X POST "https://api.wiro.ai/v1/Run/openai/gpt-realtime-mini" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "voice": "marin",
    "system_instructions": "You are a friendly assistant.",
    "input_audio_format": "audio/pcm",
    "output_audio_format": "audio/pcm",
    "input_audio_rate": "24000",
    "output_audio_rate": "24000"
  }'
```

> **Important:** Parameters vary per model. Always check the model's detail page or use `/Tool/Detail` to get the exact parameter list before integrating.

## Connection & Registration

After running the task, connect to the WebSocket and register with `task_info` :

```javascript
var ws = new WebSocket("wss://socket.wiro.ai/v1");

ws.onopen = function() {
  ws.send(JSON.stringify({
    type: "task_info",
    tasktoken: "YOUR_SOCKET_ACCESS_TOKEN"
  }));
};
```

> **Note:** Both standard and realtime models use `type: "task_info"` with `tasktoken` to register on the WebSocket.

## Realtime Events

During a realtime session, you'll receive these WebSocket events:

| Event | Direction | Description |
|-------|-----------|-------------|
| `task_stream_ready` | server → client | Session is ready: start sending microphone audio |
| `task_stream_end` | server → client | AI finished speaking for this turn: you can speak again |
| `task_cost` | server → client | Cost update per turn: includes `turnCost`, `cumulativeCost`, and `usage` (raw cost breakdown from the model provider). On models priced by tokens a turn is one reply; on models priced by time it is the time since the previous update. |
| `task_output` | server → client | Transcript messages prefixed with `TRANSCRIPT_USER:` or `TRANSCRIPT_AI:` |
| `task_session_stopped` | server → client | The server is ending the session after the turn that reached a spend limit or used up the balance: `reason` is `spend_limit` or `balance`, with `code` and `message`. The closing events follow (see Ending a Session) |
| `task_end` | server → client | The model process has exited. Post-processing follows. Wait for `task_postprocess_end` to close the connection. |
| `task_postprocess_end` | server → client | Post-processing complete: safe to close the WebSocket connection |
| `task_session_end` | client → server | Gracefully end the session |
| `task_session_interrupt` | client → server | Stop the current reply on Wiro-hosted models such as PersonaPlex (see Interrupting AI Speech) |

## Audio Format

Both directions (microphone → server, server → client) use the same format:

| Property | Value |
|----------|-------|
| Format | PCM (raw, uncompressed) |
| Bit depth | 16-bit signed integer (Int16) |
| Sample rate | 24,000 Hz (24 kHz) |
| Channels | Mono (1 channel) |
| Byte order | Little-endian |
| Chunk size | Any size. The examples on this page send 4,800 samples (200 ms) = 9,600 bytes. |

The server passes each microphone frame to the model as it arrives. Smaller chunks, such as 20 ms (480 samples, 960 bytes), reach the model sooner, so it notices sooner when the user starts talking.

### Binary Frame Format

Every binary WebSocket frame is a text prefix, the pipe character `|` (0x7C), then the raw audio bytes. The prefix depends on the direction:

```
client → server:  [tasktoken]|[PCM audio data]
server → client:  [task id]|[PCM audio data]
```

Frames you send start with your socket access token, the `tasktoken` you registered with. Frames the server sends start with the task's `id`, the same value as the `id` field of the JSON events; your token is not in them.

## Sending Microphone Audio

Capture microphone at 24 kHz using the Web Audio API with an AudioWorklet. Convert Float32 samples to Int16, prepend your task token, and send as a binary frame.

Key steps:

1. Request microphone with `getUserMedia` (enable echo cancellation and noise suppression)
2. Create an `AudioContext` at 24,000 Hz sample rate
3. Use an AudioWorklet to buffer and convert samples to Int16
4. Send each chunk as `tasktoken|pcm_data` binary frame

## Receiving AI Audio

AI responses arrive as binary WebSocket frames in the same PCM Int16 24 kHz format. To play them:

1. Check if the message is a `Blob` (binary) before parsing as JSON
2. Find the pipe `|` separator and extract audio data after it
3. Convert Int16 → Float32 and create an `AudioBuffer`
4. Schedule gapless playback using `AudioBufferSourceNode`

## Transcripts

Both user and AI speech are transcribed automatically. Transcripts arrive as `task_output` messages with a string prefix:

- `TRANSCRIPT_USER:` for what the user said
- `TRANSCRIPT_AI:` for what the AI said

```json
// Example task_output message
{
  "type": "task_output",
  "message": "TRANSCRIPT_USER:What's the weather like today?"
}

{
  "type": "task_output",
  "message": "TRANSCRIPT_AI:I'd be happy to help, but I don't have access to real-time weather data."
}
```

Each message is final: a later message never repeats or corrects an earlier one. A user message usually holds one turn of speech, and an AI message the reply for that turn, so show each message as a new line.

## Interrupting AI Speech

The user can talk over the AI to take over the conversation. How the reply stops depends on the model:

- **Models with their own barge-in** (the OpenAI realtime family, Gemini Live and ElevenLabs) stop the reply on their own when they hear the user. Keep streaming microphone audio while the AI talks. No message is needed.
- **Wiro-hosted realtime models** such as PersonaPlex stop the reply when you send `task_session_interrupt`.

```json
{
  "type": "task_session_interrupt",
  "tasktoken": "YOUR_SOCKET_ACCESS_TOKEN"
}
```

When a Wiro-hosted model receives this:
- The AI immediately stops generating audio
- A final `task_stream_end` is sent for the interrupted turn
- The session continues: the user can speak and the AI will respond to the next input

With either kind of model, stop your own audio playback as soon as the user starts talking. Audio that has already reached the client keeps playing until you stop it.

## Ending a Session

To gracefully end a realtime session, send `task_session_end`:

```json
{
  "type": "task_session_end",
  "tasktoken": "YOUR_SOCKET_ACCESS_TOKEN"
}
```

After sending this, the server will process any remaining audio, send final cost/transcript events, and then emit `task_postprocess_end`. Wait for `task_postprocess_end` before closing the WebSocket.

The server can also end a session on its own: after a period without speech, after 60 minutes, or after the turn that uses up your balance or reaches a [spend limit](/docs/spend-limits) (see below). It then sends the same closing events, ending with `task_postprocess_end`. The server never sends `task_session_end`; that message only goes from the client to the server.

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

`reason` is `spend_limit`, with `code` `93`, or `balance`, with `code` `97`. For a spend limit, `message` is the refusal [`/Run`](/docs/run-a-model) would give for that limit, which names it and says when it resets. For the balance it is `The balance ran out, so the session ended.` The event is not a failure: the usual closing events follow, and `task_postprocess_end` reports success. When it arrives, stop sending microphone audio, show `message` and keep listening until `task_postprocess_end`. You don't need to send `task_session_end`. The event can also come after you sent `task_session_end`, when that last turn uses up the limit or the balance; the session ends either way. No `task_session_stopped` is sent when a session ends for any other reason.

> **Safety:** If the client disconnects without sending `task_session_end`, the server automatically terminates the session to prevent the pipeline from running indefinitely (and the provider from continuing to charge). Always send `task_session_end` explicitly for a clean shutdown.

> **Insufficient balance:** The session is charged turn by turn as it runs. When a charged turn uses up your available balance (the team wallet's balance when you use a team project's API key), the server stops the session right after that turn. That turn is charged in full, and so is any final usage reported while the session closes, so your balance can end slightly below zero. You still receive the final `task_cost` and `task_end` events, and `task_session_stopped` with `reason` `balance` and `code` `97` says why the session ended.

## Code Examples

### JavaScript

```javascript
// Realtime Voice Session — Connect and Handle Events

var socketToken = 'YOUR_SOCKET_ACCESS_TOKEN';
var ws = new WebSocket('wss://socket.wiro.ai/v1');

ws.onopen = function() {
  ws.send(JSON.stringify({ type: 'task_info', tasktoken: socketToken }));
};

ws.onmessage = function(event) {
  if (event.data instanceof Blob) {
    handleAudioResponse(event.data);
    return;
  }

  var msg = JSON.parse(event.data);

  if (msg.type === 'task_stream_ready') {
    console.log('Session ready — start microphone');
    startMicrophone(ws, socketToken);
  }

  if (msg.type === 'task_stream_end') {
    console.log('AI finished speaking — listening');
  }

  if (msg.type === 'task_cost') {
    console.log('Turn cost:', msg.turnCost,
      'Total:', msg.cumulativeCost);
  }

  if (msg.type === 'task_output' &&
      typeof msg.message === 'string') {
    if (msg.message.startsWith('TRANSCRIPT_USER:')) {
      console.log('You:', msg.message.substring(16));
    }
    if (msg.message.startsWith('TRANSCRIPT_AI:')) {
      console.log('AI:', msg.message.substring(14));
    }
  }

  if (msg.type === 'task_end') {
    console.log('Model process exited — waiting for post-processing');
  }

  if (msg.type === 'task_postprocess_end') {
    console.log('Session ended');
    stopMicrophone();
    ws.close();
  }
};

function interruptAI() {
  ws.send(JSON.stringify({
    type: 'task_session_interrupt',
    tasktoken: socketToken
  }));
}

function endSession() {
  ws.send(JSON.stringify({
    type: 'task_session_end',
    tasktoken: socketToken
  }));
}
```

### Mic Capture

```javascript
// Microphone capture at 24kHz PCM Int16
// Binary frame: tasktoken|pcm_data

var audioCtx, workletNode, micStream;

async function startMicrophone(ws, token) {
  micStream = await navigator.mediaDevices
    .getUserMedia({
      audio: {
        echoCancellation: true,
        noiseSuppression: true
      }
    });

  audioCtx = new AudioContext({ sampleRate: 24000 });

  // Inline AudioWorklet processor
  var code = `
    class P extends AudioWorkletProcessor {
      constructor() { super(); this.buf = new Float32Array(0); }
      process(inputs) {
        var inp = inputs[0] && inputs[0][0];
        if (!inp) return true;
        var nb = new Float32Array(this.buf.length + inp.length);
        nb.set(this.buf);
        nb.set(inp, this.buf.length);
        this.buf = nb;
        while (this.buf.length >= 4800) {
          var c = this.buf.slice(0, 4800);
          this.buf = this.buf.slice(4800);
          var i16 = new Int16Array(c.length);
          for (var i = 0; i < c.length; i++) {
            var s = Math.max(-1, Math.min(1, c[i]));
            i16[i] = s < 0 ? s * 0x8000 : s * 0x7FFF;
          }
          this.port.postMessage(i16.buffer, [i16.buffer]);
        }
        return true;
      }
    }
    registerProcessor('p', P);
  `;
  var blob = new Blob([code], { type: 'application/javascript' });
  await audioCtx.audioWorklet.addModule(
    URL.createObjectURL(blob)
  );

  var src = audioCtx.createMediaStreamSource(micStream);
  workletNode = new AudioWorkletNode(audioCtx, 'p');
  src.connect(workletNode);

  workletNode.port.onmessage = function(e) {
    var tokenBytes = new TextEncoder()
      .encode(token + '|');
    var frame = new Uint8Array(
      tokenBytes.length + e.data.byteLength
    );
    frame.set(tokenBytes, 0);
    frame.set(new Uint8Array(e.data), tokenBytes.length);
    if (ws.readyState === 1) ws.send(frame.buffer);
  };
}

function stopMicrophone() {
  if (workletNode) workletNode.disconnect();
  if (audioCtx) audioCtx.close();
  if (micStream)
    micStream.getTracks().forEach(t => t.stop());
}
```

### Play Audio

```javascript
// Receive and play AI audio (PCM Int16 24kHz)

var playCtx = new AudioContext({ sampleRate: 24000 });
var nextPlayTime = 0;

function handleAudioResponse(blob) {
  blob.arrayBuffer().then(function(buffer) {
    var bytes = new Uint8Array(buffer);

    // Find pipe separator
    var pipeIndex = bytes.indexOf(0x7C);
    if (pipeIndex < 0) return;

    var audioData = buffer.slice(pipeIndex + 1);

    // Convert Int16 → Float32
    var int16 = new Int16Array(audioData);
    var float32 = new Float32Array(int16.length);
    for (var i = 0; i < int16.length; i++) {
      float32[i] = int16[i] / 32768.0;
    }

    // Schedule gapless playback
    var audioBuf = playCtx.createBuffer(
      1, float32.length, 24000
    );
    audioBuf.getChannelData(0).set(float32);

    var src = playCtx.createBufferSource();
    src.buffer = audioBuf;
    src.connect(playCtx.destination);

    var now = playCtx.currentTime;
    var t = Math.max(now, nextPlayTime);
    src.start(t);
    nextPlayTime = t + audioBuf.duration;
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
CHUNK = 4800  # 200ms

async def realtime_session():
    uri = 'wss://socket.wiro.ai/v1'
    async with websockets.connect(uri) as ws:
        # Register
        await ws.send(json.dumps({
            'type': 'task_info',
            'tasktoken': SOCKET_TOKEN
        }))

        # Audio setup
        pa = pyaudio.PyAudio()
        mic = pa.open(format=pyaudio.paInt16,
            channels=1, rate=SAMPLE_RATE,
            input=True, frames_per_buffer=CHUNK)
        speaker = pa.open(format=pyaudio.paInt16,
            channels=1, rate=SAMPLE_RATE,
            output=True)

        is_listening = False
        done = asyncio.Event()

        async def send_audio():
            while not done.is_set():
                if is_listening:
                    data = mic.read(CHUNK,
                        exception_on_overflow=False)
                    token = SOCKET_TOKEN.encode() + b'|'
                    await ws.send(token + data)
                await asyncio.sleep(0.01)

        async def receive():
            nonlocal is_listening
            async for msg in ws:
                if isinstance(msg, bytes):
                    pipe = msg.find(0x7C)
                    if pipe == -1:
                        continue
                    speaker.write(msg[pipe+1:])
                    continue
                data = json.loads(msg)
                t = data['type']
                if t == 'task_stream_ready':
                    print('Session ready')
                    is_listening = True
                elif t == 'task_stream_end':
                    print('AI finished speaking')
                    is_listening = True
                elif t == 'task_cost':
                    print(f'Cost: {data["cumulativeCost"]}')
                elif t == 'task_output':
                    m = data.get('message', '')
                    if m.startswith('TRANSCRIPT_USER:'):
                        print(f'You: {m[16:]}')
                    elif m.startswith('TRANSCRIPT_AI:'):
                        print(f'AI: {m[14:]}')
                elif t == 'task_postprocess_end':
                    print('Session ended')
                    done.set()
                    break

        sender = asyncio.create_task(send_audio())
        try:
            await receive()
        finally:
            sender.cancel()
            try:
                await sender
            except asyncio.CancelledError:
                pass

asyncio.run(realtime_session())
```

### Node.js

```javascript
const WebSocket = require('ws');

const SOCKET_TOKEN = 'YOUR_SOCKET_ACCESS_TOKEN';
const ws = new WebSocket('wss://socket.wiro.ai/v1');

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
      // Play via speaker or save to file
      console.log('Audio chunk:', audio.length, 'bytes');
    }
    return;
  }

  const msg = JSON.parse(data.toString());

  if (msg.type === 'task_stream_ready') {
    console.log('Session ready — start sending audio');
    // Start mic capture and send as binary
  }

  if (msg.type === 'task_cost') {
    console.log('Cost:', msg.cumulativeCost);
  }

  if (msg.type === 'task_output' &&
      typeof msg.message === 'string') {
    if (msg.message.startsWith('TRANSCRIPT_USER:'))
      console.log('You:', msg.message.substring(16));
    if (msg.message.startsWith('TRANSCRIPT_AI:'))
      console.log('AI:', msg.message.substring(14));
  }

  if (msg.type === 'task_end') {
    console.log('Model process exited — waiting for post-processing');
  }

  if (msg.type === 'task_postprocess_end') {
    console.log('Done');
    ws.close();
  }
});

// End session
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
    "client_to_server": "tasktoken|pcm_audio_data",
    "server_to_client": "taskid|pcm_audio_data"
  },
  "example_chunk": {
    "samples": 4800,
    "duration_ms": 200,
    "bytes": 9600
  },
  "events": {
    "task_stream_ready": "Start sending audio",
    "task_stream_end": "AI finished speaking",
    "task_cost": "Cost per turn + cumulative",
    "task_output": "TRANSCRIPT_USER: / TRANSCRIPT_AI:",
    "task_session_stopped": "A spend limit or the balance is ending the session",
    "task_session_interrupt": "Send to stop the current reply (Wiro-hosted models)",
    "task_session_end": "Send to end session",
    "task_end": "Server ended session",
    "task_postprocess_end": "Post-processing complete: safe to close"
  }
}
```
