# Quickstart

SusuToken is a unified interface for large language models: call mainstream models across various clients through a unified API key.

::: details For AGENTS
For bulk Markdown reads, use [markdown-sitemap.xml](/markdown-sitemap.xml). For a single page, append `.md` to any documentation URL that does not end with `/`, for example `/en/docs/quickstart.md`.
:::

## Getting Started

1. Choose a client below. In the [model marketplace](https://susutoken.com/models), confirm that the target model's group supports the required protocol and client.
2. Read [Billing](/en/docs/susutoken/billing), check prices, then [top up or subscribe](https://susutoken.com/purchase) for inference credits.
3. [Create an API key](/en/docs/susutoken/create-apikey) on the group you selected.
4. Follow the client guide below to enter the key, endpoint, and model ID.
5. Send a message and check the reply and usage log to [confirm the integration](#confirm-the-integration).

For groups, account pools, inference credits, and other terms, see [Core Concepts](/en/docs/concepts).

## Client Options

Best for terminal workflows, programming tasks, or users who want AI Agent assistance while developing.

Follow the guide for your client. To manage keys and models together, use [Magpie](/en/docs/agents/magpie) to assign SusuToken models to multiple clients such as Claude Code and Codex. For graphical provider configuration, use [CC-Switch](/en/docs/agents/cc-switch). Neither tool is a prerequisite.

| Client guide                                         | Best for                                        |
| ---------------------------------------------------- | ----------------------------------------------- |
| [Claude Code](/en/docs/agents/claude-code)           | Anthropic's official CLI, terminal coding       |
| [Codex](/en/docs/agents/codex)                       | OpenAI's official CLI and desktop app           |
| [OpenCode](/en/docs/agents/opencode)                 | Open-source terminal agent with model switching |
| [Pi](/en/docs/agents/pi)                             | Extensible terminal coding agent                |
| [DeepSeek Harness](/en/docs/agents/deepseek-harness) | Desktop and Web UI with custom model APIs       |
| [Hermes](/en/docs/agents/hermes)                     | Lightweight terminal agent                      |
| [Magpie](/en/docs/agents/magpie)                     | Local gateway for managing models across clients |

## Confirm the Integration

1. Select the target model in your client, start a new conversation, and send "Reply with OK only". This incurs inference charges.
2. Confirm that you receive model-generated text, not just a model list or a "configuration saved" message.
3. Find the request in the [usage logs](https://susutoken.com/usage), check the key, model, and charge, and confirm the group matches your key configuration.

This only confirms that this text conversation worked. Test tool calls, images, or other capabilities separately if needed. If there is no reply or the usage record differs from your expectations, see [Troubleshooting](/en/docs/troubleshooting).

## Going Further

After integration, the following may be useful:

- [Creative Studio](https://susutoken.com/creative) - generate images directly on the web without client or API configuration
- [Composite Key](/en/docs/susutoken/composite-key) - bind one key to several groups and switch with prefixes
- [Fast Mode](/en/docs/susutoken/fast-mode) - force the high-priority tier at the key level
- [Team](/en/docs/susutoken/team) - share the owner's balance while everyone keeps their own keys
- [Referral Rewards](/en/docs/susutoken/referral) - earn inference credits by inviting friends

## Troubleshooting

- [Troubleshooting](/en/docs/troubleshooting) - find the problem by symptom, with a report template
- [Error Codes](/en/docs/errors) - the full error reference
- [FAQ](/en/docs/faq) - enterprise integration, model detection, and other common questions
- [API Endpoints](/en/docs/susutoken/endpoints) - choosing an endpoint and migrating from deprecated routes
- [Usage Policy](/en/docs/tos/usage-policy) - what gets accounts banned
