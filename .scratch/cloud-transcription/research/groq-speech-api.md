# Research: Groq speech-to-text API facts (free tier)

Researched 2026-12-18 against Groq's own docs. Sources:

- [S2T] Speech to Text guide: https://console.groq.com/docs/speech-to-text
- [RL] Rate Limits: https://console.groq.com/docs/rate-limits
- [ERR] Error Codes: https://console.groq.com/docs/errors
- [MOD] Models: https://console.groq.com/docs/models
- [API] API reference (OpenAPI schemas embedded in page): https://console.groq.com/docs/api-reference
- [M-V3] https://console.groq.com/docs/model/whisper-large-v3
- [M-TURBO] https://console.groq.com/docs/model/whisper-large-v3-turbo

"Unconfirmed" means the primary docs don't say. No live API calls were made: these are documented facts only.

## Endpoints

| Endpoint | Purpose | Source |
|---|---|---|
| `POST https://api.groq.com/openai/v1/audio/transcriptions` | Audio to text in the source language | [S2T], [API] |
| `POST https://api.groq.com/openai/v1/audio/translations` | Audio to **English** text | [S2T], [API] |

Both take `multipart/form-data` and are OpenAI-compatible. Auth is `Authorization: Bearer $GROQ_API_KEY` [API].

## Request parameters

From the `CreateTranscriptionRequest` / `CreateTranslationRequest` schemas in [API], cross-checked with the table in [S2T].

| Param | Transcriptions | Translations | Notes |
|---|---|---|---|
| `file` | one of file/url | one of file/url | Binary. Formats: flac, mp3, mp4, mpeg, mpga, m4a, ogg, wav, webm. Not allowed in Batch API. |
| `url` | one of file/url | one of file/url | Audio URL, "supports Base64URL". The way to send files over the 25 MB attachment cap. |
| `model` | required | required | Enum `whisper-large-v3`, `whisper-large-v3-turbo` (the schema types it as `anyOf: string \| enum`, so other ids pass schema validation). |
| `language` | optional | present in the [S2T] table only | ISO-639-1; "will improve accuracy and latency". Schema enum lists 100 codes (en, zh, de, ..., yue). [S2T]: "The translations endpoint only supports 'en' as a parameter option." The translation **schema** in [API] has no `language` field. |
| `prompt` | optional | optional | Guides style/spelling, or continues a previous segment. Max **224 tokens** [S2T]. Should match the audio language for transcriptions, and be in English for translations [API]. |
| `response_format` | `json` (default) \| `text` \| `verbose_json` | same | Timestamps need `verbose_json`. |
| `temperature` | 0 to 1, default 0 | same | "If set to 0, the model will use log probability to automatically increase the temperature until certain thresholds are hit" [API]. [S2T] recommends the default. |
| `timestamp_granularities[]` | `segment` (default) and/or `word` | **not in schema** | Requires `verbose_json`. Word timestamps add latency; segment timestamps don't [API]. |

The [S2T] timestamp code sample comment says to set `response_format` to "json". That contradicts both the param table and the schema, which require `verbose_json`.

## Response shapes

From the schemas in [API]:

- **json** (`CreateTranscriptionResponseJson`): `{ "text": string }`. The documented example also includes `"x_groq": { "id": "req_unique_id" }`.
- **text**: the transcript as plain text [S2T].
- **verbose_json** (`CreateTranscriptionResponseVerboseJson`): required fields `language`, `duration` (typed **string** in the schema), and `text`; optional `segments[]` and `words[]`.
  - Each `TranscriptionSegment` has `id`, `seek`, `start`, `end`, `text`, `tokens`, `temperature`, `avg_logprob`, `compression_ratio` and `no_speech_prob`. It may also carry Groq extras: `audio_text`, `chunk_start`, `chunk_end`, `token_scores`.
  - Schema guidance: treat the logprobs as failed if `avg_logprob < -1`, and the compression as failed if `compression_ratio > 2.4`. [S2T] says `no_speech_prob` near 1 means silence.
  - A word entry is `{ word, start, end }` [S2T].
- **Translation verbose_json**: the same shape, except there is no `words`, and `language` is "always `english`" [API].

## Models and per-model differences

From the [S2T] table, plus [M-V3] and [M-TURBO]:

| Model | Transcription | Translation | Price | Speed factor | WER |
|---|---|---|---|---|---|
| `whisper-large-v3` | Yes | **Yes** | $0.111 / audio hour | 189x | 10.3% |
| `whisper-large-v3-turbo` | Yes | **No** | $0.04 / audio hour | 216x | 12% |

- **Only `whisper-large-v3` supports translation**, according to the [S2T] table, and the translation example uses it. The [API] translation schema still lists turbo in the `model` enum, with turbo as its example. Treat [S2T] as authoritative and expect turbo to fail or not translate. What turbo actually returns on `/translations` is **unconfirmed**.
- Both models are multilingual with "99+ languages". Both are "optimized for 30-second audio segments, with a minimum of 10 seconds per segment" [M-V3], [M-TURBO].
- These are the only speech-to-text models: the [API] description says "`whisper-large-v3` and `whisper-large-v3-turbo` are currently available".
- [MOD] lists both under Production Models.
- The `/models` sample in [API] also shows `whisper-large-v3-en` (owned_by "Hugging Face"), but that sample is stale: it still lists llama3-8b-8192 and gemma2-9b-it. [MOD], [RL] and [S2T] don't list it. Treat it as **not current**.
- `distil-whisper` doesn't appear in any current page.

## Audio formats and size limits

All from [S2T]:

- Formats: flac, mp3, mp4, mpeg, mpga, m4a, ogg, wav, webm, either as an upload or by URL. The model pages omit mp4.
- **Max file size: 25 MB on the free tier** (100 MB on the Developer tier).
- **Max attachment size: 25 MB** on every tier. Larger files need the `url` parameter. [MOD] lists "100 MB" max file size under Developer-plan columns.
- Minimum file length: 0.01 seconds.
- Only the first audio track is transcribed.
- The server downsamples audio to 16 kHz mono, so client-side preprocessing only reduces size. Groq suggests WAV for lowest latency and FLAC for lossless compression, and gives an ffmpeg example: `-ar 16000 -ac 1 -map 0:a -c:a flac`.
- For files over the limits, Groq suggests chunking with overlap, with a tutorial in its cookbook.

## Free-tier rate limits

The [RL] page has "Free Plan Limits" and "Developer Plan Limits" tabs. The values below come from the page's `freeRows` and `devRows` data arrays. The free table renders by default.

| Model | Plan | RPM | RPD | ASH (audio s/hour) | ASD (audio s/day) |
|---|---|---|---|---|---|
| whisper-large-v3 | **Free** | **10** | **100** | **1,800** (1.8K) | **7,200** (7.2K) |
| whisper-large-v3-turbo | **Free** | **10** | **100** | **1,800** | **7,200** |
| whisper-large-v3 | Developer | 300 | 200K | 200K | 4M |
| whisper-large-v3-turbo | Developer | 400 | 200K | 400K | 4M |

TPM and TPD are "-" for the speech models.

- Limits apply per **organization**, not per user. Whichever limit is hit first applies. [RL] calls the published values a summary that may have exceptions; an org's exact limits are on its console limits page.
- Since every request bills at least 10 s (see below), short dictations effectively use at least 10 s of ASH/ASD each. Whether the audio-seconds limits count the 10 s billed minimum or the real duration is **unconfirmed**.

### Rate-limit and error responses

- Rate limited: **HTTP 429 Too Many Requests** [RL], [ERR].
- Headers [RL]:
  - `retry-after`: seconds to wait. Sent only on 429.
  - `x-ratelimit-limit-requests`: RPD.
  - `x-ratelimit-limit-tokens`: TPM.
  - `x-ratelimit-remaining-requests`, `x-ratelimit-remaining-tokens`.
  - `x-ratelimit-reset-requests`, `x-ratelimit-reset-tokens`.
  - All but `retry-after` are always sent. **No audio-seconds (ASH/ASD) header is documented**: whether one exists, or whether the token headers mean anything for whisper, is unconfirmed.
- Error body [ERR], the same for every error:
  ```json
  { "error": { "message": "String - description of the specific error", "type": "invalid_request_error" } }
  ```
  The exact `type` and `code` values for a 429 or oversized upload are **unconfirmed**. OpenAI-compatible APIs usually send `rate_limit_exceeded`, but Groq doesn't document it.
- Oversized request: [ERR] defines **413 Request Entity Too Large** ("The request body is too large"). [S2T] doesn't say whether a >25 MB upload returns 413 or 400, so that is **unconfirmed**.
- Others from [ERR]: 400 bad syntax, 401 invalid key, 403 permission, 404, 422 semantic errors, 498 flex capacity, 5xx.
- "You will not be charged for requests that return server error codes" [ERR].

## Telling speech models from chat LLMs in `GET /openai/v1/models`

- The `Model` schema in [API] defines only `id`, `object` ("model"), `created` and `owned_by`.
- The example response adds `active`, `context_window` and `public_apps`.
- **No documented field gives the model type or capability.** Speech models can only be told apart by:
  - **id**: the `whisper-` prefix, or a match against the known list above.
  - heuristically, `context_window: 448` for whisper vs 8192+ for chat models. This is undocumented as a signal.
- `owned_by` doesn't help: whisper shows "OpenAI", but so do `openai/gpt-oss-*` models.

Sample entry from the [API] example response:

```json
{
  "id": "whisper-large-v3-turbo",
  "object": "model",
  "created": 1728413088,
  "owned_by": "OpenAI",
  "active": true,
  "context_window": 448,
  "public_apps": null
}
```

The live list will also contain TTS models (`canopylabs/orpheus-*`) and guard models (`meta-llama/llama-prompt-guard-*`) [RL]. A filter that keeps everything except whisper would therefore show non-chat models too.

## Billing quirks that affect short dictations

- **Minimum billed length is 10 seconds.** "If you submit a request less than this, you will still be billed for 10 seconds" [S2T].
- The model pages also say "a minimum of 10 seconds per segment" [M-V3], [M-TURBO].
- On the free tier, rate limits matter more than money. Assuming the 10 s minimum counts against ASH, the 1,800 s/hour ASH allows about 180 short dictations per hour, but RPD = 100/day binds first. That works out to **at most 100 dictations per day per org on the free plan, for each model**.
- Whether limits are per model or shared across both whisper models is **unconfirmed**. The table lists them per model.
- Prices are per audio hour: $0.04 for turbo and $0.111 for v3 [S2T]. The free tier has no charge, only limits [RL].

## Open questions (not answerable from docs)

1. The exact 429 body `type`/`code`, and whether any ASH/ASD header exists.
2. Whether a >25 MB upload returns 413 or 400.
3. What turbo does on `/translations`: an error, or an English transcript?
4. Whether the ASH/ASD limits count billed seconds (with the 10 s minimum) or real duration.
5. Whether `language` is accepted on `/translations`. The [S2T] guide says only `en`; the schema doesn't list the field.
