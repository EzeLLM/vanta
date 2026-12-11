# Vanta: AI chat client for iPhone and iPad

Vanta is an iOS app for chatting with the AI models you choose: your own **Ollama, LM Studio, llama.cpp or vLLM** server, your own API keys (**OpenRouter**, Anthropic, Groq, DeepSeek, Gemini and more), **offline GGUF and MLX models** on the iPhone itself, and **Apple Intelligence**. One-time purchase, no subscription, no account.

**[Download on the App Store](https://apps.apple.com/app/id6758898098?pt=128128593&ct=github&mt=8)** · [vantaclient.app](https://vantaclient.app) · [Report a bug](https://github.com/EzeLLM/vanta/issues/new/choose)

This repository holds Vanta's public documentation and its issue tracker. The app's source code is not published.

## What it does

- **Your own server:** Ollama, LM Studio, llama.cpp (llama-server), vLLM, Jan and Docker Model Runner with step-by-step setup; SGLang, LiteLLM, LocalAI, KoboldCpp, Open WebUI, Hugging Face TGI or any server with an OpenAI-compatible API (a custom base URL and an optional key). At home, or away over a VPN such as Tailscale or an HTTPS address.
- **Your own API keys (BYOK):** OpenRouter is built in; add Anthropic, Groq, DeepSeek, Mistral, the Gemini API, Together AI, Fireworks, xAI, Cerebras or another OpenAI-compatible provider. Your provider bills you directly.
- **Offline on the device:** browse Hugging Face inside Vanta and download GGUF or MLX models, or import a GGUF file. Selected MLX models can see images.
- **Apple Intelligence:** the on-device model on supported devices with iOS 26 or later.
- **More than chat:** PDFs and photos, web search with your own Tavily key, Deep Research, MCP tools (remote MCP servers over HTTPS), group chats that mix several models, memory, on-device voice input, and every prompt Vanta sends is yours to edit.
- **Private:** conversations stay on your iPhone or iPad. There is no Vanta server and no Vanta account.

Requires iOS 18 or later on iPhone or iPad.

## Docs

[All docs](docs/README.md). Every page here mirrors a page on [vantaclient.app](https://vantaclient.app). Other languages: [Deutsch](https://vantaclient.app/de/) · [Español](https://vantaclient.app/es/) · [Français](https://vantaclient.app/fr/) · [日本語](https://vantaclient.app/ja/) · [Português (Brasil)](https://vantaclient.app/pt-br/) · [Русский](https://vantaclient.app/ru/) · [简体中文](https://vantaclient.app/zh-hans/).

### Start here

- [Get started with Vanta](docs/getting-started.md)
- [Local AI on iPhone and iPad: run LLMs offline on the phone or on your own computer](docs/local-ai.md)
- [Which models work with Vanta?](docs/compatibility.md)
- [Vanta FAQ, setup, supported servers and privacy](docs/faq.md)
- [Fix a Vanta connection or model problem](docs/troubleshooting.md)

### The model on your Mac, PC or server

- [Use Ollama from your iPhone: Mac or Windows PC, OLLAMA_HOST, port 11434](docs/ollama.md)
- [Manage Ollama models from iPhone: load, unload and pull without SSH](docs/ollama-models.md)
- [Use LM Studio on your Windows PC or Mac from your iPhone: Serve on Local Network, port 1234 and the firewall](docs/lm-studio.md)
- [LM Studio from iPhone: see the loaded model, switch, unload and chat](docs/lm-studio-models.md)
- [vLLM iPhone app: an iOS client for your vLLM server](docs/vllm.md)
- [OpenAI-compatible endpoint on iPhone: LocalAI, LiteLLM, vLLM or any server, with a custom base URL and API key](docs/openai-compatible-endpoint.md)
- [iPhone app for a server behind an API key: llama.cpp --api-key, vLLM, LiteLLM bearer token](docs/server-api-key.md)
- [iPhone app for plain http:// on your home network: LM Studio, Ollama, llama.cpp](docs/http-local-network.md)
- [Self-signed certificate on your vLLM or llama.cpp server: connect from iPhone and iPad](docs/self-signed-certificate.md)
- [Ollama on your iPhone away from home: do you need Tailscale?](docs/tailscale.md)
- [iPhone app that waits for a slow model: request timeout up to 15 minutes for your server](docs/slow-server-timeout.md)
- [One Mac mini as the AI for the whole family: Ollama at home, an app on every iPhone](docs/family-server.md)

Per server: [docker-model-runner](docs/works-with/docker-model-runner.md) · [jan](docs/works-with/jan.md) · [koboldcpp](docs/works-with/koboldcpp.md) · [litellm](docs/works-with/litellm.md) · [llama-cpp](docs/works-with/llama-cpp.md) · [lm-studio](docs/works-with/lm-studio.md) · [localai](docs/works-with/localai.md) · [ollama](docs/works-with/ollama.md) · [open-webui](docs/works-with/open-webui.md) · [sglang](docs/works-with/sglang.md) · [tgi](docs/works-with/tgi.md) · [all setups](docs/works-with/README.md)

### Your own API key

- [Bring your own API key (BYOK) app for iPhone and iPad: OpenRouter, Anthropic, DeepSeek and more, a paid app you buy once](docs/bring-your-own-api-key.md)
- [Use your own API key on iPhone: OpenRouter and compatible cloud APIs](docs/cloud-providers.md)
- [OpenRouter on iPhone with a pasted key and a credit limit, no account sign-in](docs/openrouter-credit-limit.md)
- [Pay per use instead of ChatGPT Plus or Claude Pro: an iPhone app for your own API key](docs/pay-per-use-instead-of-a-subscription.md)
- [Switch models mid-conversation on iPhone: your server, API keys and on-device in one chat](docs/switch-models.md)

Per provider: [anthropic](docs/works-with/anthropic.md) · [azure-openai](docs/works-with/azure-openai.md) · [cerebras](docs/works-with/cerebras.md) · [deepseek](docs/works-with/deepseek.md) · [fireworks](docs/works-with/fireworks.md) · [gemini](docs/works-with/gemini.md) · [groq](docs/works-with/groq.md) · [mistral](docs/works-with/mistral.md) · [openrouter](docs/works-with/openrouter.md) · [together-ai](docs/works-with/together-ai.md) · [xai](docs/works-with/xai.md)

### Offline on the iPhone or iPad

- [Run LLMs offline on iPhone and iPad: an app for GGUF and MLX models on your device](docs/on-device.md)
- [Which local AI model can my iPhone run, and what app to use: models by iPhone and memory](docs/which-model-fits.md)
- [No Apple Intelligence on your iPhone 14, 13 or 12? An assistant that runs on the phone, offline](docs/older-iphone.md)
- [Run Qwen VL on iPhone locally: ask about photos and documents offline with a vision model](docs/vision-on-device.md)
- [ModelScope on iPhone: download Qwen, GGUF and MLX models when Hugging Face won't load](docs/modelscope.md)
- [Chat with Apple Intelligence on iPhone, the Foundation Models chat app](docs/apple-intelligence.md)
- [Apple Intelligence gets facts wrong in chat apps: is the model too small?](docs/apple-model-facts.md)

### Tools, files and privacy

- [MCP client for iPhone and iPad: use remote MCP servers with your own API key or your own server](docs/mcp-client.md)
- [MCP client app for iPhone with a bearer token or custom header: connect a remote MCP server](docs/mcp.md)
- [Use your Cline or Claude Desktop MCP servers from iPhone: they need HTTPS](docs/mcp-home-server.md)
- [Chat with PDFs privately on iPhone with your own model: nothing uploaded](docs/files-and-pdfs.md)
- [Ask questions about a PDF offline on iPhone, without uploading it anywhere](docs/pdf-offline.md)
- [Confidential notes on iPhone: an AI app where nothing leaves the phone, and how to check it](docs/check-app-privacy.md)

### Apps compared

- [Vanta and 11 other iPhone AI apps compared: Ollama, API keys, offline models, MCP (2026)](docs/compare/README.md)
- [Ollama and LM Studio apps for iPhone: which client to use (2026)](docs/compare/ollama-apps.md)
- [Native iPhone apps for Open WebUI, instead of the Safari web app (2026)](docs/compare/open-webui-apps.md)
- [BYOK apps for iPhone: use your own Gemini, OpenRouter, Groq or DeepSeek key, no subscription (2026)](docs/compare/api-key-apps.md)
- [MCP clients for iPhone and iPad: apps that use remote MCP servers (2026)](docs/compare/mcp-clients.md)
- [Apps to run LLMs offline on iPhone and iPad: Vanta, PocketPal AI, Locally AI and Private LLM (2026)](docs/compare/offline-apps.md)
- [Chat with PDFs offline on iPhone: Vanta, Noema, PocketPal AI and Private LLM compared (2026)](docs/compare/offline-document-apps.md)
- [Private AI chat apps for iPhone with no account and no analytics (2026)](docs/compare/private-apps.md)

## Bugs and feature requests

[Open an issue](https://github.com/EzeLLM/vanta/issues/new/choose) and pick a template. Include your device, iOS version and Vanta version (Settings → About). **Never paste an API key.** You can also write from the app (Settings → About → Contact developer) or to ezel964@icloud.com.

## Quick answers

**Is there an iPhone app for Ollama?** Yes, Vanta connects to Ollama on your Mac, PC, NAS or server, finds it on your Wi-Fi and tests a real reply before you chat. [Ollama guide](docs/ollama.md).

**Can I use my OpenRouter or Anthropic key instead of a subscription?** Yes. You pay your provider for usage; Vanta itself is a one-time purchase.

**Does it work offline?** Yes, with GGUF and MLX models downloaded to the device.

**Is Vanta open source?** No. This repository holds the docs and the issue tracker; the app is closed source.
