# MCP client for iPhone and iPad: use remote MCP servers with your own API key or your own server

**Vanta** ("Vanta: Local AI & Self-Hosted" on the App Store) is an iPhone and iPad app that works as an **MCP client**. You add remote Model Context Protocol servers over HTTPS, and the model you chat with calls their tools during the conversation. That model can be a cloud model through your own API key (Anthropic, OpenRouter, Gemini, DeepSeek and more), the model on your Mac or PC through Ollama, LM Studio, llama.cpp, vLLM or a LiteLLM proxy, or a tool-capable MLX model on the phone. The same app reads your PDFs and photos and keeps your conversations on your iPhone. You buy it once, with no subscription and no Vanta account.

## What Vanta does as an MCP client

| | In Vanta |
| --- | --- |
| Servers | Remote MCP servers at an HTTPS address |
| Transports | Streamable HTTP, and the older HTTP with SSE; Vanta tries the other one if a server asks for it |
| Sign-in | No authentication, a bearer token, or a custom header; secrets are kept in the iOS Keychain |
| Models that call the tools | Cloud models through your own key and models on your own server, when the model supports tool calls; selected MLX models on the phone; Apple Intelligence within its limits |
| Models that don't | GGUF models on the phone, and group chats |
| Built-in tools beside MCP | Web search and Deep Research with your own Tavily key, memory, and search inside your PDFs |
| Cost | One purchase; your provider and any paid MCP service bill you directly |

## Your own key, your own server, or the phone

- **With your own API key.** Add Anthropic, OpenRouter, Gemini, DeepSeek, Groq, Mistral or another compatible chat API, then let that model use your MCP tools. [Bring your own API key](https://vantaclient.app/bring-your-own-api-key/).
- **With your own server.** A model on Ollama, LM Studio, llama.cpp or vLLM can call MCP tools when the model itself supports tool calls. A [LiteLLM proxy](https://vantaclient.app/works-with/litellm/) works the same way.
- **On the phone.** Selected MLX models call tools; GGUF models don't. Apple Intelligence can use supported tools on devices that have it.

The tool always runs at the MCP server, even when the chat model runs on your phone.

## Tools on your own network

Vanta connects to MCP servers over HTTPS and does not start `stdio` commands such as `npx` on the phone. A server you run at home works when it is reachable at an HTTPS address, for example behind a secure tunnel. A plain `http://` MCP address is refused.

## Before you connect a server

Enabled tool calls run during a turn without asking before each action. Connect servers you trust, give their credentials only the access you mean to grant, and turn off tools you don't need. Tool arguments go to the MCP server, which may call other services. [Privacy and data flow](https://vantaclient.app/privacy/) covers what goes where.

## Add your first MCP server

The step-by-step guide covers the address, transport, sign-in and the connection check: [connect an MCP server to Vanta](https://vantaclient.app/docs/mcp/). If you are choosing between apps, see [MCP clients for iPhone and iPad compared](https://vantaclient.app/compare/mcp-clients/). For servers you run at home: [your own MCP servers from the iPhone](https://vantaclient.app/docs/mcp-home-server/).

---
This page mirrors [https://vantaclient.app/mcp-client/](https://vantaclient.app/mcp-client/).
