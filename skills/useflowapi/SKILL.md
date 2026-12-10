---
name: useflowapi
description: Generate or edit AI images and videos through FlowAPI (useflowapi.com) using MCP tools or the /v1 REST API. Use when the user asks to create product images, video clips, image-to-video animations, reference-guided edits, or to compare model prices across Nano Banana Pro, GPT Image 2.6, FLUX.2 Pro, Seedream 5.0 Pro, Seedance 2.0/2.5, Veo 3.1 Fast, Kling 3.0, Wan 3.0, MiniMax H3, Grok Imagine Video 1.5, or MAGI-2.
---

# FlowAPI (`useflowapi.com`)

FlowAPI routes 13 image and video generation models behind one API key and one flat USD price per image or per second. Failed, timed-out, and cancelled jobs refund 100% back to the prepaid balance.

Get an API key (`flow_sk_test_…` for $0 sample responses, `flow_sk_live_…` for real runs):
https://useflowapi.com/mcp?utm_source=github&utm_medium=skill&utm_campaign=b2d-mcp

## Transport choice

1. **Use MCP tools first** when the FlowAPI MCP server is connected — prefer the zero-install remote Streamable HTTP server at `https://useflowapi.com/mcp` (recommended), or the self-built local stdio server from `https://github.com/useflowapi/flowapi-mcp-server` if you need all 10 tools or stdio-only transport.
2. **Fall back to `/v1` REST** with `curl` or `fetch` when no MCP server is configured. Read the key from `$FLOWAPI_API_KEY` (or `$FLOWAPI_KEY` if set). Never print, echo, or commit the key.

## Standard workflow

Always follow this order so the user sees the exact USD price before spending balance:

1. **Check available models (public, no key needed):**
   - MCP: `list_models` (optional `type: "image"` or `"video"`) or `get_model`.
   - REST: `GET https://useflowapi.com/v1/models` or `GET https://useflowapi.com/v1/models/{vendor}/{model}`.
2. **Quote first (free, never charges):**
   - MCP: `quote` with `{ model, input, parameters }`.
   - REST: `POST https://useflowapi.com/v1/quotes`.
   - Tell the user the returned `price.amount` USD before running a paid live job when spending real balance.
3. **Upload local reference files if needed (optional):**
   - MCP: `upload_file` (`filename`, `media_type`, `data_base64`; up to 20 MB; PNG, JPEG, WEBP, MP4, MP3, WAV; stored 24 hours).
   - REST: `POST https://useflowapi.com/v1/files` (`multipart/form-data`, field `file`).
   - `POST /v1/files` returns `id` (for example `"file_…"`). Pass that returned `id` as `input.references[].file_id`: `[{ "role": "reference_image", "file_id": "file_…" }]` (or use a public HTTPS `url`).
4. **Submit the generation:**
   - MCP: `generate` (automatically attaches an `Idempotency-Key` and waits up to 40s for completion).
   - REST: `POST https://useflowapi.com/v1/generations` with required `Idempotency-Key` header (up to 255 printable ASCII chars). Reuse the same `Idempotency-Key` when retrying a timeout or `429`/`503` so the job is never charged twice.
5. **Poll until terminal state (`succeeded`, `failed`, or `cancelled`):**
   - MCP: `get_job` with `{ job_id }` (pass `wait_seconds: 30` on the stdio server for server-side long-polling).
   - REST: `GET https://useflowapi.com/v1/jobs/{id}/status?wait=30` (long-poll up to 30s) or `GET https://useflowapi.com/v1/jobs/{id}`.
   - Download outputs from `result.files[].url` (files stay live for 30 days).

## Live catalog reference

Always confirm live prices with `list_models` or `quote`. Reference specs from the current catalog:

### Image models (`parameters.n`: 1–4, default 1)

| Model ID                       | Vendor            | Spec(s)       | Flat Price                                    |
| ------------------------------ | ----------------- | ------------- | --------------------------------------------- |
| `openai/gpt-image-2.6-flare`   | OpenAI            | `1K`          | $0.017 / image                                |
| `google/nano-banana-2.1`       | Google            | `1K`          | $0.024 / image                                |
| `google/nano-banana-pro`       | Google            | `1K/2K`, `4K` | $0.04 / image (`1K/2K`), $0.06 / image (`4K`) |
| `black-forest-labs/flux-2-pro` | Black Forest Labs | `1MP`         | $0.048 / image                                |
| `bytedance/seedream-5.0-pro`   | ByteDance         | `1K`          | $0.07 / image                                 |

### Video models (`parameters.duration` is required)

| Model ID                     | Vendor    | Spec          | Flat Price    | Notes                                       |
| ---------------------------- | --------- | ------------- | ------------- | ------------------------------------------- |
| `xai/grok-imagine-video-1.5` | xAI       | `480p`        | $0.024 / s    | Lowest-cost drafts                          |
| `minimax/minimax-h3`         | MiniMax   | `768p`        | $0.031032 / s | Budget 768p clips                           |
| `alibaba/wan-3.0`            | Alibaba   | `720p`        | $0.131504 / s | 720p video                                  |
| `bytedance/seedance-2.0`     | ByteDance | `480p`        | $0.132 / s    | Lower-cost Seedance                         |
| `kling/kling-3.0`            | Kling     | `720p·silent` | $0.1344 / s   | `generate_audio: false`                     |
| `bytedance/seedance-2.5`     | ByteDance | `480p`        | $0.156 / s    | Latest Seedance                             |
| `sand-ai/magi-2`             | Sand AI   | `standard`    | $0.16 / s     | Standard spec                               |
| `google/veo-3.1-fast`        | Google    | `1080p·audio` | $0.1875 / s   | Fixed `duration: 8`, `generate_audio: true` |

## Minimal REST examples

### Quote an image (free)

```bash
curl -sS https://useflowapi.com/v1/quotes \
  -H "Authorization: Bearer $FLOWAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"google/nano-banana-pro","input":{"type":"text","prompt":"Ceramic mug on concrete, studio light"},"parameters":{"resolution":"1K","n":1}}'
```

### Generate and long-poll

```bash
JOB_ID=$(curl -sS https://useflowapi.com/v1/generations \
  -H "Authorization: Bearer $FLOWAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: mug-shot-001" \
  -d '{"model":"google/nano-banana-pro","input":{"type":"text","prompt":"Ceramic mug on concrete, studio light"},"parameters":{"resolution":"1K","n":1}}' \
  | node -e "const d = JSON.parse(require('fs').readFileSync(0,'utf8')); console.log(d.id ?? '');")

curl -sS "https://useflowapi.com/v1/jobs/${JOB_ID}/status?wait=30" \
  -H "Authorization: Bearer $FLOWAPI_API_KEY"
```

## Account, balance, and error handling

- Check balance anytime with `get_balance` or `GET /v1/balance`.
- Check recent jobs with `list_jobs` / `GET /v1/jobs`, or cancel an open job with `cancel_job` / `POST /v1/jobs/{id}/cancel` (full refund).
- **`401 FLOW_UNAUTHORIZED`**: Key missing, invalid, or revoked. Direct the user to https://useflowapi.com/mcp?utm_source=github&utm_medium=skill&utm_campaign=b2d-mcp to create a key and export `FLOWAPI_API_KEY`.
- **`402 FLOW_INSUFFICIENT_BALANCE`**: Balance is below the quoted price. Ask the user to top up in the console or test with a `$0` `flow_sk_test_` key.
- **`409 FLOW_IDEMPOTENCY_CONFLICT`**: The `Idempotency-Key` was already used with a different request body. Use a new key for a modified request.
- **`422 FLOW_UNSUPPORTED_PARAMETER`**: Parameter value does not match a price rule (for example, `google/veo-3.1-fast` only accepts `duration: 8`). Call `get_model` to check allowed values.
- **`429 FLOW_RATE_LIMITED` / `FLOW_TOO_MANY_RUNNING_JOBS`**: Wait for `Retry-After` seconds and retry with the same `Idempotency-Key`.

## Boundaries

- FlowAPI is an independent API service, not affiliated with Google, OpenAI, ByteDance, Black Forest Labs, Kling, Alibaba, MiniMax, xAI, or Sand AI.
- Confirm the user holds rights to any reference image, video, or audio file before uploading.
