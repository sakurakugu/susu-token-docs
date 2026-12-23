---
verifiedAt: '2026-12-24'
verifiedWith: 'Windows 11 (10.0.26300, x64); Magpie 0.1.7041; custom provider (Responses URL https://susutoken.com/v1), model list fetch, balance query, deepseek-v4.1-flash-1214 chat.'
---

# Magpie Guide

`Magpie` is a local AI gateway and model manager: it keeps API keys for several providers in one place and assigns models to clients such as Claude Code, Codex, OpenCode, and Pi. It also ships its own desktop app, terminal UI (TUI), and CLI.

Once SusuToken is added as a custom provider, these clients can use SusuToken models through the local Magpie gateway (default `http://127.0.0.1:3425`).

This run covered custom provider configuration, model list fetching, balance queries, and one Responses request on Windows 11. Installation on other systems and the graphical interface steps were not tested in this run.

## Installation

Download the installer for Windows, macOS, or Linux from [usemagpie.ai](https://usemagpie.ai), or run in a terminal:

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh
```

After installation, verify it in a terminal:

```bash
magpie --version
```

A version number means the installation succeeded.

## Add a SusuToken Provider

### 1. Create an API Key

Follow [Create API Key](/en/docs/susutoken/create-apikey) and choose a group that contains your target model.

::: tip Model availability
This guide uses `deepseek-v4.1-flash-1214` in the Deepseek group as an example. Check the [model marketplace](https://susutoken.com/models) and your key's group for the full list of available models.
:::

### 2. Configure the provider

<DocsTabs default-tab="cli">
  <DocsTab title="CLI" name="cli">

Run the following command in a terminal, replacing `sk-…` with your API key:

```bash
magpie provider add "苏苏的词元" id=susutoken \
  responses=https://susutoken.com/v1 \
  anthropic=https://susutoken.com \
  key=sk-… \
  models=deepseek-v4.1-flash-1214
```

What each option does:

| Option | Value | Notes |
| --- | --- | --- |
| `id` | `susutoken` | Provider ID; models are referenced as `susutoken/model-id` |
| `responses` | `https://susutoken.com/v1` | OpenAI Responses compatible URL, used by Codex and other Responses clients |
| `anthropic` | `https://susutoken.com` | Anthropic Messages compatible URL, used by Claude Code and other Anthropic clients; omit it if not needed |
| `url` | `https://susutoken.com/v1` | Add this option when using OpenAI Chat Completions |
| `key` | Your SusuToken API key |  |
| `models` | Full model IDs supported by the group | Separate several IDs with commas; you can also omit it and fetch the model list after saving |

  </DocsTab>
  <DocsTab title="GUI" name="gui">

1. Open Magpie, go to **Providers**, click **Add a provider**, and choose **Custom provider**.
2. Fill in the form:

   | Field | Value |
   | --- | --- |
   | Name | `苏苏的词元` |
   | API key | Your SusuToken API key |
   | Base URL | `https://susutoken.com/v1`, with the API set to `OpenAI Responses` |
   | More endpoints | Set Anthropic URL to `https://susutoken.com`; for OpenAI Chat Completions, set OpenAI URL to `https://susutoken.com/v1` |
   | Models | Click **Fetch models** and pick models, or type a model ID such as `deepseek-v4.1-flash-1214` |

3. Click **Save**.

  </DocsTab>
</DocsTabs>

When several endpoints are configured, Magpie picks the URL matching the protocol the client uses; if you only need one protocol, fill in just that URL.

### 3. Test the provider

Run the following command:

```bash
magpie provider test susutoken
```

Magpie sends a minimal request to each configured endpoint. Output like this means the endpoint and model work:

```text
✓ responses  2593 ms · deepseek-v4.1-flash-1214
```

`magpie provider susutoken` shows the provider configuration, exposed models, and current balance. Magpie reads SusuToken's balance from its usage endpoint automatically.

::: warning Real requests and charges
`magpie provider test` sends a real model request to SusuToken and incurs charges.
:::

## Use It in Your Clients

1. On Magpie's **Agents** page, pick a model for the target client as `provider-id/model-id`, for example `susutoken/deepseek-v4.1-flash-1214`; or specify it in a terminal:

   ```bash
   magpie codex susutoken/deepseek-v4.1-flash-1214
   magpie claude susutoken/claude-sonnet-5-6
   ```

   The key must support the corresponding group and model: `deepseek-v4.1-flash-1214` belongs to the Deepseek group, and `claude-sonnet-5-6` belongs to the Claude group.

2. Magpie points that client's model configuration at the local gateway. Reopen the client or start a new session for it to take effect.
3. Send "Reply with OK only" and check the request's key, model, and charge in the [usage logs](https://susutoken.com/usage).

When using a [composite key](/en/docs/susutoken/composite-key), include the corresponding prefix in the model ID.

## Troubleshooting

- **`magpie provider test` reports an authentication failure**: check that the API key is correct and enabled, and that its group includes the model under test.
- **The target model is missing from the model list**: check the [model marketplace](https://susutoken.com/models) for the model's group and supported protocols, and verify the API key's group.
- **The client still uses the old model**: reopen the client or start a new session, or pick the model again on Magpie's Agents page.

For other issues, see [Troubleshooting](/en/docs/troubleshooting). For Magpie's own settings, see the [Magpie documentation](https://usemagpie.ai/docs/start).
