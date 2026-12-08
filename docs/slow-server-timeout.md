# iPhone app that waits for a slow model: request timeout up to 15 minutes for your server

**Vanta** is an iPhone and iPad app that lets you set how long it waits for each of your servers: the **Request timeout** runs from 10 seconds to 900 seconds (15 minutes), 120 seconds by default, so a model on a NAS or an old PC that needs two minutes to load and start answering doesn't time out. The same app also takes your own API keys, runs GGUF and MLX models offline on the phone and uses tools from your MCP servers.

## Set the timeout

- **When you add the server:** in **Settings → Providers → Add provider**, on the address step tap **How long to wait** and raise **Request timeout**.
- **For a server you already added:** open it under **Settings → Providers** and change **Request timeout**, then save. The next message uses it.

Each provider keeps its own value, so a slow NAS can wait five minutes while a fast cloud key stays at the default.

## What the timeout measures

The timeout is how long Vanta waits without hearing anything from the server. Once the reply streams, each new piece of text resets the wait, so a long answer that keeps arriving is never cut off. What needs a long timeout is the silence before the first word: loading the model into memory, or reading a long prompt or PDF on a slow machine. If your server's log shows the model loading for three minutes, set at least four. A reasoning model that thinks silently before its first word needs the same headroom.

## Make the server faster to answer

- **Keep the model loaded.** On Ollama, Vanta's server page has **Keep loaded**, so the model isn't unloaded between chats ([Ollama models](https://vantaclient.app/docs/ollama-models/)). On LM Studio 0.4 or later you can load the model before you start ([LM Studio models](https://vantaclient.app/docs/lm-studio-models/)).
- **Use a smaller context.** A long conversation or a large PDF makes the first token slower on modest hardware.
- **Pick a smaller model** for quick questions, and switch to the big one in the same chat when it matters ([switch models mid-chat](https://vantaclient.app/docs/switch-models/)).

## If you leave the app while it answers

iOS gives an app only a short time to keep working after you switch away or lock the phone. Vanta asks iOS for that time and keeps the reply coming; if iOS ends it, Vanta stops the request and keeps the text that had arrived. For a reply that takes many minutes, keep Vanta open, or plug in and turn off auto-lock for the session. Your server keeps running either way.

Related: [reach your server away from home with Tailscale](https://vantaclient.app/docs/tailscale/) · [troubleshooting](https://vantaclient.app/docs/troubleshooting/) · [Ollama and LM Studio apps compared](https://vantaclient.app/compare/ollama-apps/).

---
This page mirrors [https://vantaclient.app/docs/slow-server-timeout/](https://vantaclient.app/docs/slow-server-timeout/).
