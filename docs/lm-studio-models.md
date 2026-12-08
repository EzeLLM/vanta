# LM Studio from iPhone: see the loaded model, switch, unload and chat

**Vanta** is an iPhone and iPad app that reads LM Studio 0.4 or later through its own API, so you can see which model is loaded, switch models, unload one and pull (download) a new one from your phone, and chat with it in the same app. It shows what LM Studio holds: the models in memory now, and the others you've downloaded. Vanta only reads until you tap. Nothing is loaded, unloaded or downloaded on your computer without a tap. The same app gives LM Studio's models tools from your MCP servers and your PDFs and photos, takes your own API keys for OpenRouter, Anthropic or Gemini, and runs GGUF and MLX models on the phone when the computer is asleep.

Not connected yet? Start with [Connect LM Studio to your iPad or iPhone](https://vantaclient.app/docs/lm-studio/). Choosing an app? See [Vanta for LM Studio](https://vantaclient.app/works-with/lm-studio/).

## What you can do

| On your phone | What happens in LM Studio |
| --- | --- |
| See **Loaded** and **Not loaded** | Lists the models in memory, with their context size, and the other models LM Studio has. The copy your chats use is marked. |
| **Load at** a size | Loads a model at the context size you pick, from 4K up to the model's own maximum. Loaded from Vanta, it stays loaded until you unload it. |
| **Reload at** a size | Unloads the copy in memory and loads it again at the new size. |
| **Unload** or **Unload all** | Frees the memory. The model stays on your computer; nothing is deleted. |
| **Get a model** | Downloads a new model into LM Studio from its catalog or Hugging Face. |

## Open your server's models

1. Add LM Studio in Vanta, if you haven't ([how](https://vantaclient.app/docs/lm-studio/)).
2. Open **Settings → Providers** and tap your LM Studio server.
3. Under **Server**, tap **Models on this server**.
4. Tap a model for its own page. Choose a **Context size** and tap **Load at** that size, or **Unload** a loaded model.

From a chat, the model switcher also has **Models on** followed by your server's name, and Edit preset has **This model on** your server.

## Download a new model to LM Studio

1. On the server page, tap **Get a model**.
2. Under **Which model?**, type `owner/name` from LM Studio's catalog, or paste a Hugging Face link such as `https://huggingface.co/owner/repo`. Or pick Gemma 3 1B, Llama 3.2 3B or Gemma 3 4B from the list.
3. Tap **Download**. LM Studio keeps downloading if you leave the screen.
4. When it's done, tap **Create a preset** to chat with it.

When you create a preset for this server, its model step offers **Get a model** too.

## Requirements

- Vanta 3.1.3 or later, and LM Studio **0.4 or later** with its server on and **Serve on Local Network** enabled.
- LM Studio saved as a provider that your phone can reach: the same Wi-Fi, or a private VPN.
- Vanta has to recognise the server as LM Studio. It asks an address on your own network when you open the provider. For a public address, tap **Check saved connection** on the provider first.

## Limits

- **Older LM Studio.** Before 0.4, Vanta still chats with LM Studio but can't show its models; the provider says **Update LM Studio to 0.4 or later to see its models here.**
- **Two sources.** Vanta asks LM Studio to download from its catalog or Hugging Face only.
- **Memory is your computer's.** If a size doesn't fit, LM Studio refuses it; Vanta asks you to pick a smaller size or unload another model first.
- **No delete and no keep-loaded switch.** Vanta takes models out of memory but never deletes one. Keeping a model loaded is an Ollama setting; in LM Studio, a model loaded from Vanta stays loaded until you unload it.

## Questions

### Why does my model answer with less context than it supports?

LM Studio picks a context size when it loads a model for a chat, and silently drops what doesn't fit. Vanta reads the size LM Studio really runs and counts your chat against it. To give the model more room, open its page in Vanta and tap **Load at** or **Reload at** a larger size. [More on context size](https://vantaclient.app/docs/lm-studio/#chats-fit-the-size-lm-studio-runs).

### How do I switch the model LM Studio has loaded?

Open **Models on this server**, tap the loaded model and tap **Unload**, then tap the model you want and tap **Load at** a size. To chat with it, pick a preset that uses it in the model switcher, or create one.

### Does unloading delete the model?

No. Unload frees memory on your computer. The model stays in LM Studio and loads again when you or a chat needs it.

### Can I do the same with Ollama?

Yes, and Ollama can also keep a model loaded: [Ollama models](https://vantaclient.app/docs/ollama-models/). For llama.cpp and vLLM, Vanta shows the model the server runs ([llama.cpp](https://vantaclient.app/works-with/llama-cpp/#see-which-model-llama-server-runs), [vLLM](https://vantaclient.app/docs/vllm/#see-which-model-vllm-serves)).

---
This page mirrors [https://vantaclient.app/docs/lm-studio-models/](https://vantaclient.app/docs/lm-studio-models/).
