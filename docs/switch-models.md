# Switch models mid-conversation on iPhone: your server, API keys and on-device in one chat

**Vanta** is an iPhone and iPad app where you change the model in the middle of a conversation: tap the model name in the chat bar, pick another preset, and the next reply comes from that model with the whole conversation so far. The presets can be anything Vanta connects to: a model on your Ollama or LM Studio server, a key for OpenRouter, Anthropic, Groq or DeepSeek, a GGUF or MLX model on the phone, or Apple Intelligence. The same app uses tools from your MCP servers, reads PDFs and photos, and is bought once with no subscription.

## How to switch

1. In a chat, tap the model name in the chat bar.
2. The **Switch model** sheet lists your presets, with a search field when you have many.
3. Tap one. Your next message goes to that model.

Earlier replies keep a small label with the name of the model that wrote them, whenever it differs from the conversation's current model, so you can see who said what. If you need a model you haven't set up, **Create preset** is at the bottom of the same sheet.

When the current model runs on Ollama, LM Studio, llama.cpp or vLLM, the sheet also has **Models on** followed by your server's name, where you see what the server has loaded, and on Ollama and LM Studio 0.4 or later load another model ([Ollama](https://vantaclient.app/docs/ollama-models/), [LM Studio](https://vantaclient.app/docs/lm-studio-models/)).

## Typical switches

- **Local first, cloud when it's hard:** ask the model on your Mac or PC, then switch to a larger cloud model through your OpenRouter or Anthropic key for one difficult answer, and back.
- **Phone when the server is out of reach:** on a plane, switch the same chat to a GGUF or MLX model on the phone ([offline models](https://vantaclient.app/docs/on-device/)).
- **Different keys side by side:** OpenRouter, Anthropic and Groq presets sit in the same list; each provider bills its own key.

## What carries over, and what doesn't

- **The history** goes to the new model with your next message. When a conversation nears the model's context window, Vanta summarizes older turns so it keeps fitting.
- **Photos** reach only models that can see images. A text-only model, such as a GGUF model, gets the conversation without them.
- **Tools** depend on the new model: a model that calls tools gets your MCP tools and web search; GGUF models call none.
- **Settings** such as system prompt, temperature and response length belong to each preset, so they change with the model.

Want two models to answer each other in one conversation instead? That is a [group chat](https://vantaclient.app/features/group-chat/).

Related: [bring your own API key](https://vantaclient.app/bring-your-own-api-key/) · [Ollama and LM Studio apps compared](https://vantaclient.app/compare/ollama-apps/) · [BYOK apps compared](https://vantaclient.app/compare/api-key-apps/).

---
This page mirrors [https://vantaclient.app/docs/switch-models/](https://vantaclient.app/docs/switch-models/).
