# Realtime Music

Play an instrument and hear a live part play along with you, in step, over a WebSocket.

## Overview

Realtime music models play along with you while you play. You stream your instrument to the server as audio frames, and a part (bass, drums, piano, strings, other instruments or any mix of them, in the style you describe) streams back in step with you, one chunk for every frame you send. You can change what plays and the style while you play. When the session ends, it saves the mix, the part and your own track as MP3 files.

The flow is:

1. **Run** the model via [POST /Run](/docs/run-a-model) with what to play and the style to start in
2. **Connect** to the WebSocket and send `task_info` with your `socketaccesstoken`
3. **Wait** for `task_stream_ready`: the session is ready for your first frame
4. **Stream** your instrument as one 40 ms audio frame every 40 ms, and play each chunk of the part that comes back
5. **Change** what plays and the style whenever you like, with a change record
6. **End** the session with `task_session_end` and get the saved files from `task_postprocess_end`

> **Use headphones.** Through speakers, your microphone picks up the part and sends it back as if you played it. Ask the browser for the microphone with echo cancellation, noise suppression and automatic gain control turned off: they are made for voices and change the sound of an instrument.

## How It Differs from Realtime Voice Conversation

| | Realtime Voice Conversation | Realtime Music |
|---|---|---|
| Input | Microphone audio (streamed) | Your instrument (streamed), 48 kHz mono |
| Output | AI audio + transcripts | A part that plays along, 48 kHz stereo |
| Timing | A reply after each turn of speech | One chunk for every frame you send, in step with you |
| Sending | Chunks of any size | One 40 ms frame every 40 ms, silence included |
| Client frames | `tasktoken\|pcm_audio_data` | `tasktoken\|` and records: audio or a change |
| During the session | Interrupt a reply (some models) | Change what plays and the style |
| Transcripts | `TRANSCRIPT_USER:` / `TRANSCRIPT_AI:` via `task_output` | None |
| Use case | Interactive voice chat | Jamming, practice, live accompaniment |

## Run Parameters

Each realtime music model has its own set of parameters. Use [POST /Tool/Detail](/docs/models) to discover the exact parameters for a specific model. See [Model Parameters](/docs/model-parameters) for parameter types.

Available realtime music models include [google/magenta-realtime-3](https://wiro.ai/models/google/magenta-realtime-3). Its parameters:

| Parameter | Type | Required | Description |
|---|---|---|---|
| `play` | multiselect | Yes | What plays along with you: one or more of the choices below, in any mix. Send a list (`["Bass", "Drums"]`) or the names joined by commas (`Bass,Drums`), spelled as shown. |
| `style` | string | Yes | The style to start in, 1 to 200 characters, such as `Laid-back soul, warm upright bass, brushes`. |
| `seed` | number | No | A whole number from 1 to 4,294,967,295. Leave it out, empty or at 0 for a random seed. |

The choices for `play`:

| Choice | What plays |
|--------|------------|
| `Bass` | A bass line |
| `Drums` | A drum part |
| `Other` | Instruments that are neither bass nor drums, left to the model, such as keys or guitar; next to any instrument below, it adds nothing |
| `Piano` | A piano part |
| `Strings` | A string section |

Example run for Magenta RealTime 3:

```bash
curl -X POST "https://api.wiro.ai/v1/Run/google/magenta-realtime-3" \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "play": ["Bass", "Drums"],
    "style": "Laid-back soul, warm upright bass, brushes"
  }'
```

The response has the task id and the `socketaccesstoken` used to subscribe to the WebSocket:

```json
{
  "result": true,
  "errors": [],
  "taskid": "534574",
  "socketaccesstoken": "YOUR_SOCKET_ACCESS_TOKEN"
}
```

> **Important:** Parameters vary per model. Always check the model's detail page or use `/Tool/Detail` to get the exact parameter list before integrating. The session checks `play`, `style` and `seed` again when it starts, and refuses one it cannot use with an `ERROR:` line (see When a Session Fails).

## Connection & Registration

After running the task, connect to the WebSocket and register with `task_info`:

```javascript
var ws = new WebSocket("wss://socket.wiro.ai/v1");
ws.binaryType = "arraybuffer";

ws.onopen = function() {
  ws.send(JSON.stringify({
    type: "task_info",
    tasktoken: "YOUR_SOCKET_ACCESS_TOKEN"
  }));
};
```

> **Note:** Both standard and realtime models use `type: "task_info"` with `tasktoken` to register on the WebSocket. The registration flow is identical to [Realtime Voice Conversation](/docs/realtime-voice-conversation). With `binaryType` set to `arraybuffer`, each chunk of the part arrives as an `ArrayBuffer` you can read at once.

## Realtime Events

During a realtime music session, you'll receive these WebSocket events:

| Event | Direction | Description |
|-------|-----------|-------------|
| `task_stream_ready` | server → client | The session is ready: start sending frames |
| Binary frame | server → client | One chunk of the part for every audio frame you send (see Playing the Part) |
| `task_output` | server → client | A line from the session: `MUSIC_CONTROL:` for a change it applied, `Warning:` for a change it could not use or a limit that ended the session, `ERROR:` when the session fails, and last the style history (see Session Lines) |
| `task_cost` | server → client | Cost update every 10 seconds of the session: `turnCost`, `cumulativeCost`, and `usage` with the turn's `durationSeconds` (see Pricing) |
| `task_stream_end` | server → client | Streaming stopped: no more chunks arrive, and the session is saving its files |
| `task_session_stopped` | server → client | The server is ending the session after the turn that reached a spend limit or used up the balance: `reason` is `spend_limit` or `balance`, with `code` and `message`. The closing events follow (see Ending a Session) |
| `task_end` | server → client | The session has ended. Post-processing follows. Wait for `task_postprocess_end` before closing. |
| `task_postprocess_end` | server → client | The saved files are in `message` (see Saved Files). Safe to close the WebSocket now. |

The lifecycle events listed on the [WebSocket](/docs/websocket) page arrive too: `task_accept` to `task_assign` before `task_stream_ready`, then `task_start`, `task_output_full` and `task_postprocess_start`. `task_start` comes with the first line the session sends, which can be a `MUSIC_CONTROL:` line in the middle of the session or the style history at its end, and it can come a second time. It is not the sign that the session is live: `task_stream_ready` is.

### Event Sequence

A session with no changes produces events in this order:

```
task_stream_ready       ← start sending frames
[binary frames]         ← one chunk of the part for every frame you send
task_cost               ← every 10 seconds while the session runs
task_stream_end         ← streaming stopped, the files are being saved
task_cost               ← the last, shorter turn
task_start              ← lifecycle event, sent with the first line
task_output             ← the style history: [0:00] Laid-back soul, ...
task_start              ← sent a second time
task_output_full        ← lifecycle event
task_end                ← the session has ended
task_postprocess_start  ← final output preparation
task_postprocess_end    ← last event: the saved files, safe to close
```

`MUSIC_CONTROL:` and `Warning:` lines come between the chunks, as they happen. The Warning that counts skipped frames comes once, before `task_stream_end`. The last `task_cost` can also come later, after the style history. `task_postprocess_end` is always the last event.

### When a Session Fails

A session that fails sends a `task_output` event whose `message` is `ERROR:` followed by the reason. A start the session cannot use is refused before `task_stream_ready`, so no chunks arrive:

```json
{
  "type": "task_output",
  "id": "534574",
  "message": "ERROR:style must be a text of 1 to 200 characters.",
  "result": true,
  "success": null,
  "terminal": false,
  "exitCode": null
}
```

The start is refused with one of these lines:

- `ERROR:play must be one or more of Bass, Drums, Other, Piano and Strings.`
- `ERROR:style must be a text of 1 to 200 characters.`
- `ERROR:seed must be a whole number from 0 to 4294967295, or empty for a random one.`

A failure during the session comes after `task_stream_ready`. No more chunks arrive, `task_stream_end` may not come, and the session closes with the usual events. A frame the session cannot read, such as a record of another type or one longer than its limit, ends it with `ERROR:The stream is out of step:` followed by what was wrong; the files are saved first, so this line comes after the style history. Any other failure sends `ERROR:Music generation failed.` and may save no files.

`task_postprocess_end` can still report `success` `true` and `exitCode` `0`, so treat the `ERROR:` line as the failure: stop sending, show the text after `ERROR:` and keep listening until `task_postprocess_end`. A session can also fail the standard way, with `task_postprocess_end` reporting `success` `false` and a non-zero `exitCode`, so check for both.

## Sending Your Instrument

Every binary frame you send starts with your `socketaccesstoken` and a pipe character `|` (0x7C). One or more records follow:

```
[tasktoken]|[type: 1 byte][length: 4 bytes][payload]
```

| Bytes | Content |
|-------|---------|
| 1 | The record type: `1` for audio, `2` for a change (see Changing What Plays and the Style) |
| 4 | The payload's length in bytes, an unsigned 32-bit integer, big-endian |
| Length | The payload |

The audio is your instrument:

| Property | Value |
|----------|-------|
| Format | PCM (raw, uncompressed) |
| Bit depth | 16-bit signed integer (Int16) |
| Sample rate | 48,000 Hz (48 kHz) |
| Channels | Mono (1 channel) |
| Byte order | Little-endian |
| Frame | 40 ms = 1,920 samples = 3,840 bytes |
| Largest audio record | 19,200 bytes (5 frames) |

Send one frame every 40 ms from `task_stream_ready` on, and keep sending while the session runs, silence included: the part follows your frames, so a gap in your frames is a gap in the part. To mute, send frames of zeros. One frame as one audio record is 3,845 bytes after the `|`: the header `01 00 00 0F 00`, then the audio. The session joins the audio of all your records and cuts it into 40 ms frames, so a record can also hold several frames, up to 19,200 bytes.

Key steps in a browser:

1. Request the microphone with `getUserMedia`, with `echoCancellation`, `noiseSuppression` and `autoGainControl` set to `false`
2. Create an `AudioContext` at 48,000 Hz
3. Cut the input into frames of 1,920 samples and convert the Float32 samples to Int16
4. Send each frame as an audio record as soon as it is ready

> **Records must stay whole.** A record of another type, or one longer than its limit, ends the session with an `ERROR:The stream is out of step:` line. A frame may carry several whole records.

## Playing the Part

The part arrives as binary frames from the server. Each one carries a 40 ms chunk:

| Property | Value |
|----------|-------|
| Format | PCM (raw, uncompressed) |
| Bit depth | 16-bit signed integer (Int16) |
| Sample rate | 48,000 Hz (48 kHz) |
| Channels | Stereo (2 channels), interleaved: left, right |
| Byte order | Little-endian |
| Chunk | 40 ms = 1,920 stereo samples = 7,680 bytes |
| Level | 6 dB of headroom: play it at twice its level |

### Binary Frame Format

```
[task id]|[PCM audio data]
```

The frame starts with the task's `id` as text, the same value as the `id` field of the JSON events (for example `534574`). The pipe character `|` (0x7C) separates it from the audio. Your socket access token is not in the frame.

### In Step with You

- Exactly one chunk comes back for every audio frame you send, in the same order. The first chunk is silence.
- Chunk *n* answers your frame *n* and belongs 9,610 samples (200.2 ms) after that frame ended. Keep the time each frame you sent ended, and start chunk *n* 200.2 ms after it to stay in time with what you played.
- For a simpler player, schedule the chunks back to back a little ahead of the clock: start each one at `max(nextStart, currentTime + 0.06)` and add its 40 ms to `nextStart`.
- Play the part at a gain of 2 behind a limiter to hear it at full level. The saved files are already at full level.

> **Falling behind:** When more than 25 of your frames (one second) are waiting, such as after your connection stalls, the oldest are skipped. Each skipped frame still gets a silent chunk, so the counts keep matching, and it is still saved in your track. Before the stream ends, one line counts them: `Warning: some audio arrived more than 1 second late, so the part was left silent for N frames (X seconds).` N is how many frames were skipped, and X is N × 0.04.

## Changing What Plays and the Style

Send a change as a record of type `2` in a binary frame. Its payload is UTF-8 JSON of at most 4,096 bytes, with a `style`, a `play` list or both:

```json
{ "style": "Half-time groove, heavier drums", "play": ["bass", "drums", "piano"] }
```

| Key | Value |
|-----|-------|
| `style` | The new style, 1 to 200 characters once extra spaces are removed |
| `play` | A list of one or more of `bass`, `drums`, `other`, `piano` and `strings` |

A change applies between your frames: after the frames you sent before it and before the ones after it. The session echoes each change it applied as a `task_output` line:

```
MUSIC_CONTROL:{"frame":250,"at":10.0,"style":"Half-time groove, heavier drums","play":["bass","drums","piano"]}
```

| Field | Meaning |
|-------|---------|
| `frame` | How many of your frames the session had taken when it applied the change |
| `at` | The same point in seconds: `frame` × 0.04 |
| `style` | The style playing now |
| `play` | What plays now, in the order `bass`, `drums`, `other`, `piano`, `strings` |

A new style starts in the track 7 frames after the frame in the echo: a change echoed at frame 250 starts 10.28 seconds into the track, (250 + 7) × 40 ms. A change before your first frame replaces the opening style. When two changes come between the same two frames, the later one plays.

A change the session cannot use keeps the old value and sends a `Warning:` line instead of an echo (see Session Lines).

## Session Lines

Besides the chunks, the session sends text lines as `task_output` events. `message` is the line:

| Line | When |
|------|------|
| `MUSIC_CONTROL:{...}` | A change was applied (see Changing What Plays and the Style) |
| `Warning: ...` | A change could not be used, frames were skipped, or a limit ended the session |
| `ERROR:...` | The session failed or refused its start, and ends (see When a Session Fails) |
| `[0:00] ...` | The style history, sent last, once the files are saved |

### Warnings

- A change record that is not JSON, or has neither key: `Warning: a control came that is not a JSON object with a style or a play list, so it was ignored.`
- A style that is empty or longer than 200 characters, so the style stays: `Warning: a style change was empty or longer than 200 characters, so the style stayed as it was.`
- A play list that names no part, or a name that is not one of the choices, so the parts stay: `Warning: a play change named no part, or a part that is not Bass, Drums, Other, Piano or Strings, so the parts stayed as they were.`
- Frames were skipped, counted once at the end of the session (see Playing the Part): `Warning: some audio arrived more than 1 second late, so the part was left silent for N frames (X seconds).`
- The session reached its time limit and saves its files: `Warning: the session reached its limit of 30 minutes, so it ended.`
- No sound came in for two minutes, and the session saves its files: `Warning: no sound came in for 120 seconds, so the session ended.`

A change record that carries both keys applies the one it can use and warns about the other.

### Style History

The last line lists every style that played and where it started in the track:

```
[0:00] Laid-back soul, warm upright bass, brushes [0:10.28] Half-time groove, heavier drums
```

Times are minutes and seconds into the track, with hundredths when needed, and hours past the first hour, such as `[1:02:05.5]`. A session that got no frames sends no history.

## Saved Files

When the session ends, it saves three files and lists them in the `message` of `task_postprocess_end`. [Task/Detail](/docs/tasks) returns them too.

| File | Content |
|------|---------|
| `mix.mp3` | Your instrument and the part together |
| The part, such as `bass-drums.mp3` | The part alone, named after every part that played during the session: `bass.mp3`, `bass-drums.mp3`, `bass-drums-other.mp3`, `bass-piano.mp3`, `piano-strings.mp3` and so on |
| `track.mp3` | Your instrument as it came in |

All three are 320 kbps, 48 kHz stereo MP3 files of the same length, so they line up with each other. A session that got no frames saves no files.

```json
{
  "type": "task_postprocess_end",
  "id": "534574",
  "message": [
    { "id": "3b9e1c7a5d2f4e8a9c0b6d1e2f3a4b5c", "name": "mix.mp3", "contenttype": "audio/mpeg", "size": "601965", "url": "https://cdn1.wiro.ai/.../mix.mp3" },
    { "id": "8d4f2a6c1e9b3d7f0a5c2e8b4d6f1a3c", "name": "bass-drums.mp3", "contenttype": "audio/mpeg", "size": "601965", "url": "https://cdn1.wiro.ai/.../bass-drums.mp3" },
    { "id": "c2a7e5f1b8d3a6c9e0f4b2d7a1c5e8f3", "name": "track.mp3", "contenttype": "audio/mpeg", "size": "601965", "url": "https://cdn1.wiro.ai/.../track.mp3" }
  ],
  "result": true,
  "success": true,
  "terminal": true,
  "exitCode": 0
}
```

The files can come in any order: find them by `name`. Each `url` begins with `https://cdn1.wiro.ai/`, or with `https://api.wiro.ai/v1/File/` for a file [stored in Istanbul](/docs/data-storage#data-storage-links).

## Ending a Session

To end the session and save the files, send `task_session_end`:

```json
{
  "type": "task_session_end",
  "tasktoken": "YOUR_SOCKET_ACCESS_TOKEN"
}
```

After sending this, stop sending frames. The server stops the stream (`task_stream_end`), sends the last cost, saves the files, sends the style history and then emits `task_postprocess_end` with the files. Wait for `task_postprocess_end` before closing the WebSocket.

The session also ends on its own:

- at its time limit of 30 minutes, with a `Warning:` line
- after 120 seconds in which no sound came in, with a `Warning:` line. Frames of silence count toward this, so a two-minute mute ends the session.
- after 30 seconds in which no frame came in, such as when the connection drops
- when the WebSocket closes
- after the turn that uses up your balance or reaches a [spend limit](/docs/spend-limits) (see below)

Whichever way it ends, the session saves the files as long as frames came in, and only a failure can leave them unsaved (see When a Session Fails). The same closing events follow, ending with `task_postprocess_end`. If your socket closed, read the files with [Task/Detail](/docs/tasks). The server never sends `task_session_end`; that message only goes from the client to the server. `task_session_interrupt` has no effect in a music session.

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

`reason` is `spend_limit`, with `code` `93`, or `balance`, with `code` `97`. For a spend limit, `message` is the refusal [`/Run`](/docs/run-a-model) would give for that limit, which names it and says when it resets. For the balance it is `The balance ran out, so the session ended.` The event is not a failure: the usual closing events follow, the files are saved, and `task_postprocess_end` reports success. When it arrives, stop sending frames, let the part you already have play out, show `message` and keep listening until `task_postprocess_end`. You don't need to send `task_session_end`. The event can also come after you sent `task_session_end`, when that last turn uses up the limit or the balance; the session ends either way. No `task_session_stopped` is sent when a session ends for any other reason.

> **Safety:** If the client disconnects without sending `task_session_end`, the server ends the session on its own and saves what came in. Always send `task_session_end` explicitly for a clean shutdown.

> **Insufficient balance:** The session is charged turn by turn as it runs. When a charged turn uses up your available balance (the team wallet's balance when you use a team project's API key), the server stops the session right after that turn. That turn is charged in full, and so is the last, shorter turn charged while the session closes, so your balance can end slightly below zero. You still receive the final `task_cost` and `task_end` events, and `task_session_stopped` with `reason` `balance` and `code` `97` says why the session ended.

## Pricing

Magenta RealTime 3 costs $0.12 per minute of the session, charged in 10-second turns of about $0.02 each while the session runs, and a last, shorter turn when it ends. A full 30-minute session costs at most $3.60.

The time counts from your first frame, so nothing is charged before it, and a session that gets no frames costs nothing. When you send frames faster than real time, a turn counts the frames it got, 40 ms each. Each turn sends a `task_cost` event:

```json
{
  "type": "task_cost",
  "id": "534574",
  "turnCost": 0.01984,
  "cumulativeCost": 0.01984,
  "usage": { "durationSeconds": 9.92 },
  "result": true,
  "success": null,
  "terminal": false,
  "exitCode": null
}
```

`turnCost` is the turn's `durationSeconds` ÷ 60 × $0.12, and `cumulativeCost` is the session's total so far. See [Pricing](/docs/pricing) for the `per-realtime-turn` method.

## Code Examples

### JavaScript

```javascript
// Realtime Music: send your instrument, hear the part play along,
// and change what plays and the style while it plays.
// Start a run first (POST /Run): its response has the socket access token.

var socketToken = 'YOUR_SOCKET_ACCESS_TOKEN';
var ws = new WebSocket('wss://socket.wiro.ai/v1');
ws.binaryType = 'arraybuffer';
var streaming = false;

ws.onopen = function() {
  ws.send(JSON.stringify({ type: 'task_info', tasktoken: socketToken }));
};

ws.onmessage = function(event) {
  // Binary frames carry the part (see "Play Part")
  if (event.data instanceof ArrayBuffer) {
    playPart(event.data);
    return;
  }

  var msg = JSON.parse(event.data);

  if (msg.type === 'task_stream_ready') {
    streaming = true; // start sending frames now (see "Send Instrument")
  }

  // The session's lines: changes it applied, warnings, errors, the style history
  if (msg.type === 'task_output') {
    var line = typeof msg.message === 'string'
      ? msg.message
      : (msg.message && msg.message.raw) || '';
    if (line.indexOf('MUSIC_CONTROL:') === 0) {
      var change = JSON.parse(line.slice('MUSIC_CONTROL:'.length));
      console.log('From frame', change.frame, '(' + change.at + ' s):',
        change.style, change.play);
    } else if (/^warning:/i.test(line)) {
      console.warn(line);
    } else if (line.indexOf('ERROR:') === 0) {
      streaming = false;
      console.error('Session failed:', line.slice('ERROR:'.length));
    } else if (line.indexOf('[0:00]') === 0) {
      console.log('Styles played:', line);
    }
  }

  if (msg.type === 'task_cost') {
    console.log('Turn cost:', msg.turnCost, 'Total:', msg.cumulativeCost);
  }

  // A spend limit (code 93) or the balance (code 97) is ending the session
  if (msg.type === 'task_session_stopped') {
    streaming = false;
    console.log('Session stopped:', msg.code, msg.message);
  }

  if (msg.type === 'task_stream_end') {
    streaming = false; // the session is saving its files
  }

  if (msg.type === 'task_postprocess_end') {
    // mix.mp3, the part (such as bass-drums.mp3) and track.mp3
    (msg.message || []).forEach(function(file) {
      console.log(file.name, file.url);
    });
    ws.close();
  }
};

// Change what plays (any of 'bass', 'drums', 'other', 'piano', 'strings') and the style
function setPlay(parts) {
  sendChange({ play: parts });
}

function setStyle(style) {
  sendChange({ style: style }); // 1 to 200 characters
}

// End the session: it saves its files, then the task ends
function endSession() {
  streaming = false;
  ws.send(JSON.stringify({ type: 'task_session_end', tasktoken: socketToken }));
}
```

### Send Instrument

```javascript
// Every binary frame you send is "<socket access token>|" and then records:
//   1 byte type, 4 bytes length (big-endian), then the payload.
//   Type 1: audio, PCM Int16 little-endian, mono, 48 kHz.
//           Send 1,920 samples (40 ms, 3,840 bytes) every 40 ms.
//   Type 2: a change, as JSON: { "style": "...", "play": ["bass", "drums"] }
// Keep sending from task_stream_ready on, silence included:
// the part follows your frames.

var encoder = new TextEncoder();

function socketFrame(type, payload) {
  var head = encoder.encode(socketToken + '|');
  var frame = new Uint8Array(head.length + 5 + payload.byteLength);
  frame.set(head, 0);
  var view = new DataView(frame.buffer);
  view.setUint8(head.length, type);
  view.setUint32(head.length + 1, payload.byteLength, false); // big-endian
  frame.set(new Uint8Array(payload), head.length + 5);
  return frame.buffer;
}

function sendChange(change) {
  ws.send(socketFrame(2, encoder.encode(JSON.stringify(change)).buffer));
}

// An instrument, not a voice: turn the browser's voice processing off,
// and use headphones. Create the context from a click, so it can start.
var context = new AudioContext({ sampleRate: 48000, latencyHint: 'interactive' });

navigator.mediaDevices.getUserMedia({
  audio: { echoCancellation: false, noiseSuppression: false, autoGainControl: false }
}).then(function(stream) {
  var source = context.createMediaStreamSource(stream);
  // 2,048 samples a callback: cut them into 1,920-sample frames
  var processor = context.createScriptProcessor(2048, 1, 1);
  var pending = new Float32Array(0);
  processor.onaudioprocess = function(event) {
    var input = event.inputBuffer.getChannelData(0);
    var joined = new Float32Array(pending.length + input.length);
    joined.set(pending, 0);
    joined.set(input, pending.length);
    var at = 0;
    for (; at + 1920 <= joined.length; at += 1920) {
      var pcm = new Int16Array(1920);
      for (var i = 0; i < 1920; i++) {
        var s = Math.max(-1, Math.min(1, joined[at + i]));
        pcm[i] = s < 0 ? s * 0x8000 : s * 0x7fff;
      }
      if (streaming) ws.send(socketFrame(1, pcm.buffer));
    }
    pending = joined.slice(at);
  };
  source.connect(processor);
  processor.connect(context.destination);
});
```

### Play Part

```javascript
// The part comes back as binary frames: "<task id>|" and 7,680 bytes,
// 1,920 stereo samples of PCM Int16 little-endian, interleaved
// (left, right), 48 kHz. One chunk comes for every frame you send,
// and the first is silence. Chunk n answers your frame n and belongs
// 9,610 samples (200.2 ms) after that frame ended.
// The part leaves 6 dB of headroom: a gain of 2 behind a limiter
// plays it at full level.

var partGain = context.createGain();
partGain.gain.value = 2;
var limiter = context.createDynamicsCompressor();
limiter.threshold.value = -1;
limiter.ratio.value = 20;
partGain.connect(limiter);
limiter.connect(context.destination);

var nextStart = 0;

function playPart(buffer) {
  var bytes = new Uint8Array(buffer);
  var bar = bytes.indexOf(0x7c); // '|'
  if (bar < 0) return;
  var samples = new DataView(buffer, bar + 1);
  var frames = samples.byteLength / 4;
  var audio = context.createBuffer(2, frames, 48000);
  var left = audio.getChannelData(0);
  var right = audio.getChannelData(1);
  for (var i = 0; i < frames; i++) {
    left[i] = samples.getInt16(i * 4, true) / 32768;
    right[i] = samples.getInt16(i * 4 + 2, true) / 32768;
  }
  var source = context.createBufferSource();
  source.buffer = audio;
  source.connect(partGain);
  // Back to back, a little ahead of the clock. To place each chunk
  // exactly, keep the time each frame you sent ended and start
  // chunk n 200.2 ms after it.
  var start = Math.max(nextStart, context.currentTime + 0.06);
  source.start(start);
  nextStart = start + audio.duration;
}
```

### Python

```python
# Play a recording along: stream instrument.wav (48 kHz, mono, 16-bit)
# in real time, save the part that comes back to part.wav, change the
# style 30 seconds in, then end the session and print the saved files.
import asyncio
import json
import struct
import time
import wave

import websockets

SOCKET_TOKEN = 'YOUR_SOCKET_ACCESS_TOKEN'
FRAME_SAMPLES = 1920  # 40 ms at 48 kHz
FRAME_BYTES = FRAME_SAMPLES * 2


def socket_frame(kind, payload):
    # "<token>|", then a record: 1 byte type, 4 bytes length (big-endian), payload
    return SOCKET_TOKEN.encode() + b'|' + struct.pack('!BI', kind, len(payload)) + payload


async def send_track(ws, ready, stop):
    await ready.wait()
    with wave.open('instrument.wav', 'rb') as track:
        assert track.getframerate() == 48000
        assert track.getnchannels() == 1 and track.getsampwidth() == 2
        started = time.monotonic()
        sent = 0
        while not stop.is_set():
            pcm = track.readframes(FRAME_SAMPLES)
            if not pcm:
                break
            await ws.send(socket_frame(1, pcm.ljust(FRAME_BYTES, b'\0')))
            sent += 1
            if sent == 750:  # 30 seconds in
                change = {'style': 'Half-time groove, heavier drums'}
                await ws.send(socket_frame(2, json.dumps(change).encode()))
            # One frame every 40 ms
            await asyncio.sleep(max(0.0, started + sent * 0.04 - time.monotonic()))
    if not stop.is_set():
        await ws.send(json.dumps({'type': 'task_session_end', 'tasktoken': SOCKET_TOKEN}))


async def main():
    async with websockets.connect('wss://socket.wiro.ai/v1') as ws:
        await ws.send(json.dumps({'type': 'task_info', 'tasktoken': SOCKET_TOKEN}))
        ready, stop = asyncio.Event(), asyncio.Event()
        sender = asyncio.create_task(send_track(ws, ready, stop))
        part = wave.open('part.wav', 'wb')  # 48 kHz stereo, at half level
        part.setnchannels(2)
        part.setsampwidth(2)
        part.setframerate(48000)
        try:
            async for msg in ws:
                if isinstance(msg, bytes):
                    # The part: "<task id>|" and 7,680 bytes of stereo PCM
                    bar = msg.find(b'|')
                    if bar != -1:
                        part.writeframes(msg[bar + 1:])
                    continue

                data = json.loads(msg)
                kind = data.get('type')

                if kind == 'task_stream_ready':
                    ready.set()
                elif kind == 'task_output':
                    line = data.get('message')
                    if isinstance(line, dict):
                        line = line.get('raw', '')
                    # MUSIC_CONTROL:, Warning:, ERROR: or the style history
                    print(line, flush=True)
                    if str(line).startswith('ERROR:'):
                        stop.set()
                elif kind in ('task_stream_end', 'task_session_stopped'):
                    stop.set()
                elif kind == 'task_cost':
                    print('Cost:', data['turnCost'], 'Total:', data['cumulativeCost'], flush=True)
                elif kind == 'task_postprocess_end':
                    # mix.mp3, the part (such as bass-drums.mp3) and track.mp3
                    for file in data.get('message') or []:
                        print(file['name'], file['url'], flush=True)
                    break
        finally:
            stop.set()
            sender.cancel()
            part.close()

asyncio.run(main())
```

### Node.js

```javascript
// Play a recording along: stream instrument.pcm (raw PCM Int16
// little-endian, mono, 48 kHz) in real time, save the part to part.pcm
// (stereo, 48 kHz), change the style 30 seconds in, then end the session.
const fs = require('fs');
const WebSocket = require('ws');

const SOCKET_TOKEN = 'YOUR_SOCKET_ACCESS_TOKEN';
const FRAME_BYTES = 3840; // 1,920 samples: 40 ms
const track = fs.readFileSync('instrument.pcm');
const part = fs.createWriteStream('part.pcm'); // at half level
let stopped = false;

const ws = new WebSocket('wss://socket.wiro.ai/v1');

// "<token>|", then a record: 1 byte type, 4 bytes length (big-endian), payload
function socketFrame(type, payload) {
  const head = Buffer.alloc(5);
  head.writeUInt8(type, 0);
  head.writeUInt32BE(payload.length, 1);
  return Buffer.concat([Buffer.from(SOCKET_TOKEN + '|'), head, payload]);
}

function streamTrack() {
  const started = Date.now();
  let sent = 0;
  const next = () => {
    if (stopped || ws.readyState !== WebSocket.OPEN) return;
    const at = sent * FRAME_BYTES;
    if (at >= track.length) {
      ws.send(JSON.stringify({ type: 'task_session_end', tasktoken: SOCKET_TOKEN }));
      return;
    }
    const pcm = Buffer.alloc(FRAME_BYTES); // the last frame is padded with silence
    track.copy(pcm, 0, at, Math.min(at + FRAME_BYTES, track.length));
    ws.send(socketFrame(1, pcm));
    sent++;
    if (sent === 750) { // 30 seconds in
      const change = { style: 'Half-time groove, heavier drums' };
      ws.send(socketFrame(2, Buffer.from(JSON.stringify(change))));
    }
    // One frame every 40 ms
    setTimeout(next, Math.max(0, started + sent * 40 - Date.now()));
  };
  next();
}

ws.on('open', () => {
  ws.send(JSON.stringify({ type: 'task_info', tasktoken: SOCKET_TOKEN }));
});

ws.on('message', (data, isBinary) => {
  if (isBinary) {
    // The part: "<task id>|" and 7,680 bytes of stereo PCM
    const buf = Buffer.from(data);
    const bar = buf.indexOf(0x7c);
    if (bar !== -1) part.write(buf.subarray(bar + 1));
    return;
  }

  const msg = JSON.parse(data.toString());

  if (msg.type === 'task_stream_ready') streamTrack();

  if (msg.type === 'task_output') {
    const line = typeof msg.message === 'string'
      ? msg.message
      : (msg.message && msg.message.raw) || '';
    console.log(line); // MUSIC_CONTROL:, Warning:, ERROR: or the style history
    if (line.startsWith('ERROR:')) stopped = true;
  }

  if (msg.type === 'task_stream_end' || msg.type === 'task_session_stopped') {
    stopped = true;
  }

  if (msg.type === 'task_cost') {
    console.log('Cost:', msg.turnCost, 'Total:', msg.cumulativeCost);
  }

  if (msg.type === 'task_postprocess_end') {
    // mix.mp3, the part (such as bass-drums.mp3) and track.mp3
    for (const file of msg.message || []) console.log(file.name, file.url);
    part.end();
    ws.close();
  }
});
```

### Format

```json
{
  "up": {
    "direction": "client → server",
    "frame": "tasktoken|records",
    "record": "type (1 byte) + length (4 bytes, big-endian) + payload",
    "audio": {
      "type": 1,
      "codec": "PCM",
      "bit_depth": "16-bit Int16",
      "sample_rate": 48000,
      "channels": 1,
      "byte_order": "little-endian",
      "frame_samples": 1920,
      "frame_ms": 40,
      "frame_bytes": 3840,
      "max_record_bytes": 19200,
      "send": "one frame every 40 ms, silence included"
    },
    "change": {
      "type": 2,
      "payload": "UTF-8 JSON, at most 4,096 bytes",
      "style": "1 to 200 characters",
      "play": ["bass", "drums", "other", "piano", "strings"]
    }
  },
  "down": {
    "direction": "server → client",
    "frame": "taskid|pcm_audio_data",
    "codec": "PCM",
    "bit_depth": "16-bit Int16",
    "sample_rate": 48000,
    "channels": 2,
    "interleaved": "left, right",
    "byte_order": "little-endian",
    "chunk_samples": 1920,
    "chunk_bytes": 7680,
    "chunks": "one for every audio frame sent, in order; the first is silence",
    "timing": "chunk n belongs 9,610 samples (200.2 ms) after frame n ends",
    "headroom_db": 6
  },
  "lines": {
    "MUSIC_CONTROL:{...}": "A change was applied: frame, at, style, play",
    "Warning: ...": "A change was not used, frames were skipped, or a limit ended the session",
    "ERROR:...": "The session failed or refused its start",
    "[0:00] ...": "The style history, sent last"
  },
  "events": {
    "task_stream_ready": "Start sending frames",
    "task_cost": "Every 10 seconds: turnCost, cumulativeCost, usage.durationSeconds",
    "task_session_stopped": "A spend limit (93) or the balance (97) is ending the session",
    "task_session_end": "Send to end the session and save the files",
    "task_stream_end": "Streaming stopped: the files are being saved",
    "task_postprocess_end": "The saved files: mix.mp3, the part, track.mp3"
  }
}
```
