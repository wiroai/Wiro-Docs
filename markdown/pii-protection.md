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

An image, video or audio model may draw or say the placeholder, as here: it never saw the name, so it cannot put it in. A text model answers with the placeholder, and the name is filled back in where your level allows. A placeholder the model writes without its brackets, such as `PERSON_1`, stays as the model wrote it.

## What each level keeps

| Level | The model gets | Wiro keeps | Your results show |
| --- | --- | --- | --- |
| Off (`"off"`) | Your text as written | Your text as written | Your text |
| Hide from AI (`"ai"`) | Placeholders | The values, to put them back for you | The values, for you and your team |
| This Browser Only (`"client"`) | Placeholders | Placeholders only | The values in this browser, placeholders anywhere else |
| Live Only (`"live"`) | Placeholders | Placeholders only | The values while the page is open, placeholders after a reload |

On an agent, Hide from AI still lets the agent's connectors use the values, for example to send an email. At the two browser levels the agent cannot use them; send a value it should use at Hide from AI.
