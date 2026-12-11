# Bring your own API key (BYOK) app for iPhone and iPad: OpenRouter, Anthropic, DeepSeek and more, a paid app you buy once

**Vanta** ("Vanta: Local AI & Self-Hosted" on the App Store) is an iPhone and iPad app where you **bring your own API key (BYOK)**: OpenRouter, Anthropic, Groq, Mistral, DeepSeek, Together AI, Gemini API, xAI, Fireworks and Cerebras are ready to pick, and any other provider with a compatible chat API connects with its address and key. It is **a paid app you buy once**, with no subscription and no Vanta account: your provider bills you for what you use, and Vanta takes no cut. The same app gives those models tools from your MCP servers, reads your PDFs and photos, and also chats with the model on your Mac or PC through Ollama or LM Studio, or with GGUF and MLX models offline on the phone.

## Which providers are ready

| Provider | How you add it |
| --- | --- |
| [OpenRouter](https://vantaclient.app/works-with/openrouter/) | Built in. Paste your key in **Settings → Providers → OpenRouter** and choose from its models. |
| [Anthropic](https://vantaclient.app/works-with/anthropic/) (Claude models), [Groq](https://vantaclient.app/works-with/groq/), [Mistral](https://vantaclient.app/works-with/mistral/), [DeepSeek](https://vantaclient.app/works-with/deepseek/), [Together AI](https://vantaclient.app/works-with/together-ai/), [Gemini API](https://vantaclient.app/works-with/gemini/), [xAI](https://vantaclient.app/works-with/xai/), [Fireworks](https://vantaclient.app/works-with/fireworks/), [Cerebras](https://vantaclient.app/works-with/cerebras/) | **Settings → Providers → Add provider → A cloud provider**. Vanta fills in the address and says where to create the key. |
| Any other provider | **A cloud provider → Another provider**. Type its API base URL and key. |

For a cloud provider, Vanta checks the connection with one short test reply before you save and lists the provider's models. Pick one, or type a model ID, and save it as a preset.

## Where your key goes

- **Stored in the Keychain on your iPhone or iPad.** It stays on that device and is not synced to your other devices.
- **Sent to the provider you saved it for, and nowhere else.** Requests go from your phone straight to the provider's address. Vanta has no servers and no account, so nothing passes through a Vanta service.
- **Your conversations stay on your device,** whichever model answers.

## What you can do with your key

- **Switch models mid-conversation,** between providers or to a model on the phone.
- **Keep a preset per model** with its own system prompt, temperature, context size and response length, plus a reasoning level where the provider takes one.
- **Send photos** to models that accept images, and **ask about PDFs** with any model.
- **Use tools** with models that call them: remote MCP servers, and web search and Deep Research with your own Tavily key.
- **Put several models in one [group chat](https://vantaclient.app/features/group-chat/)** and let them review each other.

## The same app without a key

- **Your own server:** Ollama, LM Studio, llama.cpp, vLLM and other servers on your network. Vanta can load, unload and download Ollama's and LM Studio's models from your phone. [Everything Vanta works with](https://vantaclient.app/works-with/).
- **On the phone:** GGUF and MLX models downloaded from Hugging Face or ModelScope, offline. [On-device models](https://vantaclient.app/docs/on-device/).
- **Apple Intelligence** on supported devices. [Apple Intelligence in Vanta](https://vantaclient.app/apple-intelligence/).

## Buying Vanta

Vanta is a paid app you buy once; the App Store shows the price for your region. There is no subscription, no in-app purchase and no Vanta account. Each provider bills its own usage directly. It needs iOS 18 or iPadOS 18 or later.

Questions before you buy? Write to the developer at [ezel964@icloud.com](mailto:ezel964@icloud.com). [Set up a cloud provider step by step](https://vantaclient.app/docs/cloud-providers/).

---
This page mirrors [https://vantaclient.app/bring-your-own-api-key/](https://vantaclient.app/bring-your-own-api-key/).
