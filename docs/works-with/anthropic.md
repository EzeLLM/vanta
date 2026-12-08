# Anthropic API key on iPhone: use Claude models with your own key in Vanta

**Vanta** ("Vanta: Local AI & Self-Hosted" on the App Store) is an iPhone and iPad app where you can use **your own Anthropic API key** to chat with Claude models. Anthropic bills your account directly; Vanta is a one-time purchase with no subscription and no Vanta account. In the same app Claude can use tools from your MCP servers and read your PDFs and photos, next to keys for OpenRouter, Gemini or DeepSeek, the model on your Mac or PC through Ollama or LM Studio, and GGUF and MLX models on the phone.

## Settings at a glance

| Setting | Value |
| --- | --- |
| Where | **Settings → Providers → Add provider → A cloud provider → Anthropic** |
| API base URL | `https://api.anthropic.com/v1` (Vanta fills it in) |
| API key | Create one at console.anthropic.com |
| Models | Vanta lists the Claude models your key can use, with their names and context sizes |
| Billing | Anthropic bills your account directly; Vanta takes nothing |

## Add your Anthropic key to Vanta

1. Open **Settings → Providers → Add provider** and choose **A cloud provider**.
2. Choose **Anthropic**. Vanta fills in the address, `https://api.anthropic.com/v1`.
3. Paste your Anthropic API key.
4. Check the connection and save. Vanta sends one short test message and waits for the reply.
5. Create a model preset and choose a Claude model from the list. Its context size comes from Anthropic's model list.
6. Start a chat.

## How Vanta talks to Anthropic

Vanta talks to Claude through Anthropic's compatibility endpoint at `https://api.anthropic.com/v1`, which takes the same compatible chat API as Vanta's other providers, rather than Anthropic's own Messages API. Your key is stored in the Keychain on your device, and Vanta sends it to Anthropic and nowhere else. Requests go from your phone straight to Anthropic: Vanta has no servers and no account.

## What works

- **Streaming replies** from Claude models.
- **Tools:** remote MCP servers, and web search and Deep Research with your own Tavily key.
- **Photos** you attach are sent with your message.
- **PDFs, memory and [group chats](https://vantaclient.app/features/group-chat/),** and switching the same chat to another provider, your own server or a model on the phone.

## Limits

- **No Reasoning setting.** This endpoint ignores a reasoning level, so an Anthropic preset doesn't offer one, and no thinking text appears in the chat.
- **No temperature.** Vanta doesn't send the preset's temperature to Anthropic, because current Claude models refuse low values; Claude uses its own default.
- **No prompt caching.** Earlier messages in a long chat are billed as ordinary input on every turn.

## Claude through OpenRouter

OpenRouter is built in to Vanta. With an OpenRouter key you can choose Claude models (their IDs start with `anthropic/`) next to models from other labs, billed through one OpenRouter account. There, a Claude preset offers the Reasoning setting. [OpenRouter in Vanta](https://vantaclient.app/works-with/openrouter/).

Stuck? Write to the developer at [ezel964@icloud.com](mailto:ezel964@icloud.com) or use **Settings → About → Contact developer**.

Also works with: [OpenRouter](https://vantaclient.app/works-with/openrouter/) · [DeepSeek](https://vantaclient.app/works-with/deepseek/) · [Groq](https://vantaclient.app/works-with/groq/) · [Gemini](https://vantaclient.app/works-with/gemini/) · [Mistral](https://vantaclient.app/works-with/mistral/) · [your own API key](https://vantaclient.app/bring-your-own-api-key/) · [all setups](https://vantaclient.app/works-with/)

---
This page mirrors [https://vantaclient.app/works-with/anthropic/](https://vantaclient.app/works-with/anthropic/).
