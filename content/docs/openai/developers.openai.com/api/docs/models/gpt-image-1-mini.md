# GPT Image 1 mini

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

> Retired image generation model

Model ID: `gpt-image-1-mini`

Status: Shut down

OpenAI shut down `gpt-image-1-mini` on December 1, 2026. For the Image API, use [GPT-Image-2.6 Sunburst](/api/docs/models/gpt-image-2.6-sunburst) or [GPT-Image-2.6 Flare](/api/docs/models/gpt-image-2.6-flare). For the Responses API, see the [image generation tool guide](/api/docs/guides/tools-image-generation). See the [deprecation notice](/api/docs/deprecations#2026-06-02-gpt-image-model-deprecations).

## Model details

- Default snapshot: `gpt-image-1-mini`
- Input modalities: text, image
- Output modalities: image

## Endpoints

| Endpoint | Route | Support |
| --- | --- | --- |
| Live | `v1/live/sessions` | Not supported |
| Chat Completions | `v1/chat/completions` | Not supported |
| Responses | `v1/responses` | Not supported |
| Realtime | `v1/realtime` | Not supported |
| Realtime translation | `v1/realtime/translations` | Not supported |
| Realtime transcription | `v1/realtime/transcription_sessions` | Not supported |
| Assistants | `v1/assistants` | Not supported |
| Batch | `v1/batch` | Supported |
| Fine-tuning | `v1/fine-tuning` | Not supported |
| Embeddings | `v1/embeddings` | Not supported |
| Image generation | `v1/images/generations` | Supported |
| Videos | `v1/videos` | Not supported |
| Image edit | `v1/images/edits` | Supported |
| Speech generation | `v1/audio/speech` | Not supported |
| Transcription | `v1/audio/transcriptions` | Not supported |
| Translation | `v1/audio/translations` | Not supported |
| Moderation | `v1/moderations` | Not supported |
| Completions (legacy) | `v1/completions` | Not supported |

## Snapshots

Snapshots let you lock in a specific version of the model so that performance and behavior remain consistent. Below is a list of all available snapshots and aliases for GPT Image 1 mini.

- `gpt-image-1-mini` — Shut down

## Rate limits

Rate limits ensure fair and reliable access to the API by placing specific caps on requests, tokens, audio duration, or other usage within a given time period. Your usage tier determines how high these limits are set and automatically increases as you send more requests and spend more on the API.

### default

| Tier | IPM | TPM |
| --- | ---: | ---: |
| Build | 20 | 250,000 |
| Launch | 150 | 3,000,000 |
| Grow | 250 | 8,000,000 |
