# MCP clients for iPhone and iPad: apps that use remote MCP servers (2026)

**Vanta** is an iPhone and iPad MCP client: it connects to remote MCP servers over HTTPS and gives their tools to the model you choose, whether that is a cloud model through your own API key (OpenRouter, Anthropic, Gemini and others), a model on your Ollama, LM Studio or LiteLLM server that supports tool calls, a tool-capable MLX model on the phone or Apple Intelligence. It is one purchase with no subscription, and the same app reads PDFs, and photos with a vision model.

LM Mini also lists MCP, with a free tier and paid plans, and Chatbox lists MCP on its site. Conduit and Open WebUI in Safari reach MCP through an Open WebUI server.

Facts about the other apps come from their own App Store listings and websites, checked on 24 October 2026, as on each [comparison page](https://vantaclient.app/compare/). “–” means the app's own description doesn't mention it. Nothing here was benchmarked.

## At a glance

| App | Price | How it reaches MCP | Cloud API keys | Your own server | Models on the phone |
| --- | --- | --- | --- | --- | --- |
| **Vanta** | One purchase, no subscription | Remote MCP servers added in the app: Streamable HTTP or SSE over HTTPS, with no authentication, a bearer token or a custom header | Yes | Ollama, LM Studio, llama.cpp, vLLM, LiteLLM and other compatible servers | GGUF and MLX |
| [LM Mini](https://vantaclient.app/compare/lm-mini/) | Free, with $4.99/month, $29.99/year or $119.99 lifetime | Yes, in its listing | Yes | LM Studio, Ollama, Jan, oMLX | Yes (format not stated) |
| [Chatbox](https://vantaclient.app/compare/chatbox/) | Free on the App Store; its site sells plans “from $3.99/month” | Yes, per its site | Yes | “Configure your own model services” | – |
| [Conduit](https://vantaclient.app/compare/conduit/) | $3.99 once | Through Open WebUI or its Hermes agent | OpenRouter and compatible endpoints | Open WebUI, Ollama, LM Studio | No downloaded models |
| [Open WebUI in Safari](https://vantaclient.app/compare/open-webui/) | Free; you host it | Yes, on your Open WebUI server | Through compatible APIs | Ollama and compatible APIs | No, it runs on your server |

## What to know about MCP in Vanta

- **Remote servers only.** Vanta needs an HTTPS MCP endpoint. It does not run desktop `stdio` commands such as `npx`; a tool on your own computer needs an HTTPS endpoint or a secure tunnel.
- **The model has to support tools.** GGUF models on the phone call no tools, and group chats use none.
- **Tools run by themselves.** Enabled tool calls run during a turn without asking each time, so connect servers you trust.

[Connect an MCP server to Vanta](https://vantaclient.app/docs/mcp/) · [Web search and Deep Research](https://vantaclient.app/features/web-search/).

## Choose by what you need

- **Choose LM Mini if** you want MCP next to its Apple Watch app, image generation through ComfyUI and a free tier to start.
- **Choose Chatbox if** you want the same client on Windows, Mac, Linux and the web.
- **Choose Conduit or Open WebUI if** your tools already live on an Open WebUI server.
- **Choose Vanta if** you want to add MCP servers on the phone itself and use them with a cloud key, your own server or a model on the phone, with PDFs and offline models in the same app, for one purchase.

Setting up servers you run yourself: [your own MCP servers from the iPhone](https://vantaclient.app/docs/mcp-home-server/).

Spotted something out of date about another app? [Tell the developer](https://vantaclient.app/support/) and this page will be corrected. More comparisons: [all apps side by side](https://vantaclient.app/compare/).

---
This page mirrors [https://vantaclient.app/compare/mcp-clients/](https://vantaclient.app/compare/mcp-clients/).
