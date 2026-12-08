# Manage Ollama models from iPhone: load, unload and pull without SSH

**Vanta** is an iPhone and iPad app that reads your Ollama server through Ollama's own API, so you can see which model is loaded, switch models, unload one and pull new ones from your phone, with no SSH session. It shows what the server holds: the models in memory now, and the others it has downloaded. Vanta only reads until you tap. Nothing is loaded, unloaded or downloaded on your server without a tap. The same app gives your Ollama models tools from your MCP servers and your PDFs and photos, takes your own API keys for OpenRouter, Anthropic or Gemini, and runs GGUF and MLX models on the phone when the server is off.

Not connected yet? Start with [Connect Ollama to your iPhone](https://vantaclient.app/docs/ollama/). Choosing an app? See [Vanta for Ollama](https://vantaclient.app/works-with/ollama/).

## What you can do

| On your phone | What happens on Ollama |
| --- | --- |
| See **Loaded** and **Not loaded** | Lists the models in memory, with their context size and when Ollama will unload them, and the other models Ollama has. The model your chats use is marked. |
| **Load** | Reads a model into memory, so the next chat starts at once. |
| **Unload** or **Unload all** | Frees the memory. The model stays on the server; nothing is deleted. |
| **Keep loaded** | Ollama keeps the model in memory until you unload it or Ollama restarts. Off, Ollama unloads it when no chat has used it for a while. |
| **Get a model** | Pulls a new model onto Ollama from the Ollama library or Hugging Face. |

## Open your server's models

1. Add your Ollama server in Vanta, if you haven't ([how](https://vantaclient.app/docs/ollama/)).
2. Open **Settings → Providers** and tap your Ollama server.
3. Under **Server**, tap **Models on this server**.
4. Tap a model for its own page: whether it's loaded and at what context size, **Unload** or **Load**, and **Keep loaded**.

From a chat, the model switcher also has **Models on** followed by your server's name, and Edit preset has **This model on** your server.

## Pull a new model onto Ollama

1. On the server page, tap **Get a model**.
2. Under **Which model?**, type a name from the Ollama library, such as `gemma3:1b`, or a Hugging Face GGUF as `hf.co/owner/repo:quant`. Or pick Gemma 3 1B, Llama 3.2 3B or Gemma 3 4B from the list.
3. Tap **Download** and keep Vanta open while Ollama downloads it. The progress shows on your phone.
4. When it's done, tap **Create a preset** to chat with it.

When you create a preset for this server, its model step offers **Get a model** too.

## Requirements

- Vanta 3.1.3 or later, and Ollama saved as a provider that your phone can reach: the same Wi-Fi, or a private VPN such as Tailscale.
- Vanta has to recognise the server as Ollama. It asks an address on your own network when you open the provider. For a public address, such as an HTTPS proxy, tap **Check saved connection** on the provider first.
- If you saved a key with the provider, Vanta sends it with these requests too.

## Limits

- **Keep Vanta open during a pull.** Ollama's download stops if Vanta closes.
- **Two sources.** Vanta pulls from the Ollama library and Hugging Face only, and refuses a name that points at another registry.
- **Cloud models aren't managed.** A model your Ollama forwards to ollama.com is marked **Runs on ollama.com**; Vanta doesn't load or unload it.
- **Ollama sets the context size.** Vanta shows it. To raise it, change **Context length** in the Ollama app's settings, or set `OLLAMA_CONTEXT_LENGTH` where Ollama runs. A loaded model keeps its size until it loads again.
- **No delete.** Vanta takes models out of memory; it never deletes one from your server.
- **A proxy may hide Ollama.** If a proxy in front of Ollama passes on chats only, Vanta can't read the server and says so.

## Questions

### How do I switch the model Ollama has loaded?

Open **Models on this server**, tap the loaded model and tap **Unload**, then tap the model you want and tap **Load**. To chat with it, pick a preset that uses it in the model switcher, or create one. You can also skip the Load step: Ollama loads a model when a chat asks for it.

### Does unloading delete the model?

No. Unload frees the server's memory. The model stays on the server and loads again when a chat asks for it.

### Do my chats know Ollama's context size?

Yes. After a chat, Vanta reads the size Ollama runs the model at and counts the conversation against the smaller of that and your preset's size. It warns you before the conversation outgrows it, instead of letting Ollama cut it silently. [More on context size](https://vantaclient.app/docs/ollama/#chats-fit-the-size-ollama-runs).

### Can I do the same with LM Studio, llama.cpp or vLLM?

LM Studio 0.4 or later can load, unload and download models from your phone too: [LM Studio models](https://vantaclient.app/docs/lm-studio-models/). For llama.cpp and vLLM, Vanta shows the model the server runs ([llama.cpp](https://vantaclient.app/works-with/llama-cpp/#see-which-model-llama-server-runs), [vLLM](https://vantaclient.app/docs/vllm/#see-which-model-vllm-serves)).

---
This page mirrors [https://vantaclient.app/docs/ollama-models/](https://vantaclient.app/docs/ollama-models/).
