# API Endpoints

Most clients need an API address (base URL) during setup. SusuToken exposes four entry points, one per protocol format.

## Protocol Entry Points

| Protocol format        | Base URL                   | Typical request path                             |
| ---------------------- | -------------------------- | ------------------------------------------------ |
| OpenAI format          | `https://susutoken.com/v1` | `POST /chat/completions` or `POST /responses`    |
| Anthropic format       | `https://susutoken.com`    | `POST /v1/messages`                              |
| Gemini format          | `https://susutoken.com`    | `POST /v1beta/models/<model-id>:generateContent` |
| Jev / SystemOne format | `https://susutoken.com`    | `POST /v1/systemone`                             |

The OpenAI and Anthropic endpoints can be copied from the top of the [API keys page](https://susutoken.com/keys):

<div style="text-align: center;">
  <img src="/images/quickstart/api-endpoints.png" alt="Endpoint section at the top of the API keys page with one-click copy for the OpenAI and Anthropic format endpoints" />
</div>

## Which Format to Use

The client dictates the format, and the group must support that same format.

| Format                          | Clients                                                                                        |
| ------------------------------- | ---------------------------------------------------------------------------------------------- |
| OpenAI format (ends with `/v1`) | OpenCode, DeepSeek Harness with an OpenAI protocol, and anything labelled "OpenAI compatible"  |
| Anthropic format (no `/v1`)     | `Claude Code` and other clients speaking the Anthropic protocol natively                       |
| Gemini format                   | Clients and SDKs on Google's native protocol, where the model ID goes in the request path      |
| Jev / SystemOne format          | The TypeSafe official SDK used by the `Jev` group; set the Base URL to `https://susutoken.com` |

If the client's setting is named `ANTHROPIC_BASE_URL`, use the Anthropic format. If it is `OPENAI_BASE_URL`, use the OpenAI format. `Base URL` is a generic field name and does not identify a protocol; check the selected provider type first. Each integration guide states the exact value.

The OpenAI format includes distinct APIs such as Chat Completions and Responses; Codex uses Responses, for example. Sharing a base URL does not mean a model supports every API. Check that the group and model support the requests your client sends. Complete test requests are in [Troubleshooting](/en/docs/troubleshooting#send-a-minimal-inference-request).

For image request timeouts, try [Streaming Images](/en/docs/susutoken/image-streaming).

## Authentication

The API key is sent in a request header, which most clients handle automatically.

| Entry point                        | Accepted credentials                                                       |
| ---------------------------------- | -------------------------------------------------------------------------- |
| OpenAI format, Anthropic format... | `Authorization: Bearer <key>`, `x-api-key: <key>`, `x-goog-api-key: <key>` |
| Gemini format                      | The three methods above, plus the query parameter `?key=<key>`             |

The OpenAI format, Anthropic format, and similar formats do not accept a key in the query string and return 400. On the Gemini format, `?api_key=` is deprecated; use `?key=` or a header.

With a [composite key](/en/docs/susutoken/composite-key), the model ID needs a prefix; on the Gemini format the prefix goes in the path.

## DeepSeek Standalone Tools

Besides chat models, the `DeepSeek` group provides five standalone tool endpoints. These endpoints accept no `model` parameter, so **you must use a regular API key bound to the `DeepSeek` group** ([composite keys](/en/docs/susutoken/composite-key) are not supported). Authentication uses the same headers as the OpenAI and Anthropic formats above.

Send requests to `/v1/tools/...` with `https://susutoken.com`, or `/tools/...` if your base URL already ends with `/v1` (`https://susutoken.com/v1`).

| Tool              | Request path            | Content type          | Required fields and output                                                              |
| ----------------- | ----------------------- | --------------------- | --------------------------------------------------------------------------------------- |
| `deepseek-search` | `POST /v1/tools/search` | `application/json`    | `query` (search query); returns JSON search results                                     |
| `deepseek-fetch`  | `POST /v1/tools/fetch`  | `application/json`    | `url` (target URL); returns fetched JSON / Markdown content                             |
| `deepseek-ocr`    | `POST /v1/tools/ocr`    | `multipart/form-data` | `file` (document or image, optional `purpose`); returns JSON (includes `page_count`)    |
| `deepseek-tts`    | `POST /v1/tools/tts`    | `application/json`    | `text` (text to synthesize, e.g. with `voice_id`); returns raw audio (e.g. `audio/wav`) |
| `deepseek-asr`    | `POST /v1/tools/asr`    | `multipart/form-data` | `file` (audio file); returns JSON (includes `duration_ms`)                              |

The total multipart request body limit for `OCR` and `ASR` is 104 MiB. Tool names such as `deepseek-search` are used for pricing in the [model marketplace](https://susutoken.com/models) and entries in [usage logs](https://susutoken.com/usage); do not pass a `model` field in the request body.

```bash
# JSON request example (Search)
curl -X POST 'https://susutoken.com/v1/tools/search' \
  -H 'Authorization: Bearer <Key>' \
  -H 'Content-Type: application/json' \
  -d '{"query": "SusuToken"}'

# Multipart upload example (OCR)
curl -X POST 'https://susutoken.com/v1/tools/ocr' \
  -H 'Authorization: Bearer <Key>' \
  -F 'file=@document.pdf'
```

**Difference from chat built-in search**: `POST /v1/tools/search` (along with `POST /v1/tools/fetch` for webpage fetching) is a standalone tool API that returns search or fetch results directly without running a chat model. By contrast, web search triggered inside chat endpoints (`/v1/responses`, `/v1/chat/completions`, `/v1/messages`) or `/v1/alpha/search` paired with a chat model (such as `deepseek-flash` or `deepseek-v4-pro`) runs as part of model inference, requires a chat `model` ID, and is billed under that workflow.

## Jev / SystemOne Format

The `Jev` group uses TypeSafe's SystemOne protocol: you send a `state` and a set of `questions`, and the response returns a structured judgment for each question instead of a chat completion.

- Endpoint: `POST https://susutoken.com/v1/systemone`
- Pass the model ID in the request body `model` field, such as `jev-latest` or `jev-preview`; you can also use the query parameter `?model=<model-id>`, and if both are supplied they must match. Composite keys still need a model prefix.
- Supported question types are `noul`, `choice`, `score`, and `box`; answers are returned by question name under `answers`.
- Requests with images or a `box` question need the header `TypeSafe-Danger-Zone-Images: true`; images can be inlined in `assets` as `data_base64`, or uploaded with `multipart/form-data` (the first part is the JSON envelope named `request`, and each image has its own part referenced by the asset's `part`).
- Long-context requests need `TypeSafe-Danger-Zone-Long-Context: true`.
- Streaming is not supported: `stream: true` returns 400. The request body limit is 32 MiB.

```bash
curl -X POST 'https://susutoken.com/v1/systemone' \
  -H 'Authorization: Bearer <Key>' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "jev-latest",
    "state": "I was charged twice for my subscription this month.",
    "questions": {
      "billing": {
        "type": "noul",
        "instructions": "Is this message about billing?"
      }
    }
  }'
```

Example response:

```json
{
  "model": "jev-1.14.0",
  "answers": { "billing": { "type": "noul", "noul": 0.99 } },
  "usage": { "input_tokens": 282, "output_tokens": 20 }
}
```

## Related Pages

- [Usage API](/en/docs/api/usage)
- [Create API Key](/en/docs/susutoken/create-apikey) - get a key first
- [Quickstart](/en/docs/quickstart) - pick an integration path by client
- [Troubleshooting](/en/docs/troubleshooting) - what to check when a client cannot connect
- [Error Codes](/en/docs/errors) - the full list of authentication and request errors
