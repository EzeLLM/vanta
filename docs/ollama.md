# Use Ollama from your iPhone: Mac or Windows PC, OLLAMA_HOST, port 11434

**Vanta** is an iPhone and iPad app for the Ollama on your Mac or Windows PC: turn on **Expose Ollama to the network** (or set `OLLAMA_HOST=0.0.0.0`), and Vanta finds it on your Wi-Fi and tests a reply. The same app loads, unloads and pulls Ollama models from your phone, and also takes your API keys, MCP tools and PDFs, and runs models offline on the phone.

Vanta connects to Ollama through its OpenAI-compatible API on port `11434`. Ollama runs the model on your computer or server; Vanta sends messages from your iPhone or iPad to that server. Use a locally hosted model if you want processing to stay on that machine. Choosing an app? See [Vanta for Ollama](https://vantaclient.app/works-with/ollama/).

## Let Vanta set it up

You can skip the manual steps below. In Add provider, choose **On my computer or server**, then **Ollama**, and Vanta finds Ollama on your Wi-Fi and fills in the address. If your iPhone can't reach it yet, Vanta shows you the switch to turn on: **Expose Ollama to the network** in Ollama's settings on a Mac or Windows PC, or one command on Linux. If Ollama has no models yet, Vanta downloads a first one onto your computer, then tests a reply. [How the guided setup works](https://vantaclient.app/features/guided-setup/).

<img src="https://vantaclient.app/media/setup-ollama-network.webp" width="720" height="1564" loading="lazy" alt="Vanta showing a drawing of Ollama's settings with Expose Ollama to the network switched on." />

Prefer to set it up yourself? The manual steps below work too.

## Prepare Ollama

Install Ollama and download a model that runs on your host. The [Ollama OpenAI compatibility guide](https://docs.ollama.com/api/openai-compatibility) documents the `/v1` API. It implements a subset of that API, so support for optional features varies.

Ollama normally binds to loopback, which another device cannot reach. For LAN access, configure `OLLAMA_HOST` and restart Ollama. On macOS, when using the Ollama application:

```sh
launchctl setenv OLLAMA_HOST "0.0.0.0:11434"
```

Quit and reopen Ollama after setting it. Recent versions of the Ollama app for Mac and Windows also have an **Expose Ollama to the network** switch in their settings, which does the same without Terminal. On Linux, follow the steps in the [Ollama FAQ](https://docs.ollama.com/faq).

On a Windows PC without that switch, the [Ollama FAQ](https://docs.ollama.com/faq) gives these steps: quit Ollama from the taskbar; open Settings (Windows 11) or Control Panel (Windows 10) and search for environment variables; choose **Edit environment variables for your account**; create `OLLAMA_HOST` (the FAQ's other examples use `0.0.0.0:11434`); save, and start Ollama again from the Start menu. If Windows Firewall then blocks the phone, see the firewall step in the [LM Studio guide](https://vantaclient.app/docs/lm-studio/#windows-firewall), with Ollama in place of LM Studio. These Windows steps come from Ollama's and Microsoft's documentation and were not tested on Windows for this guide. Binding to `0.0.0.0` listens on all IPv4 interfaces; restrict access with your network and firewall.

Keep the phone and host on a trusted reachable network. Check the model installed on your host with `ollama list`.

## Add Ollama in Vanta

1. Open **Settings → Providers → Add provider**, choose **On my computer or server**, then **Ollama**, and answer **Yes, it's on my computer**.
2. Tap **Type the address instead**.
3. Enter `http://192.168.1.10:11434`, using your host's real address, and tap **Check this address**.
4. Leave the API key empty for an ordinary local Ollama server. If you use an authenticated proxy, enter its key.
5. Check and save the provider, then create a model preset using the exact installed model identifier, including its tag.
6. Select the preset in **Settings → Models** and send a short test message.

Do not enter `/api/chat` as the base URL. Vanta uses the OpenAI-compatible chat endpoint under `/v1`. The normalizer adds `/v1` to an address with no path, but preserves a path you explicitly enter.

<img src="https://vantaclient.app/media/providers.webp" width="720" height="1564" loading="lazy" alt="Vanta's provider settings showing an Ollama base URL ending in port 11434 and /v1." />

The address in this example belongs to the example server. Enter the address of your own host.

## Verify from the network

```sh
curl http://192.168.1.10:11434/v1/models
```

A JSON model list confirms the API is reachable from the device running the check. It does not prove your phone can reach it; check the saved provider from Vanta too.

## Chats fit the size Ollama runs

Ollama runs a model at its own context size and silently cuts a prompt that is longer; in a test of Ollama 0.40.19 on 3 December 2026, that size was 4,096 tokens for every model. Since version 3.1.3, Vanta reads the size Ollama really runs the model at after a chat, and counts your conversation against the smaller of that and your preset's size. So Vanta warns you, and with automatic summaries on summarizes older messages, before Ollama would cut them. To give a model more room, raise **Context length** in the Ollama app's settings or set `OLLAMA_CONTEXT_LENGTH` where Ollama runs. To see which models are loaded, load, unload or pull one from your phone: [Manage Ollama models from iPhone](https://vantaclient.app/docs/ollama-models/).

## Common problems

| Symptom | Check |
| --- | --- |
| Connection refused | Ollama is running, the LAN binding took effect, and the firewall permits port `11434`. |
| “Model not found” | The preset identifier matches an installed model and tag. |
| A 404 response | The saved base path is `/v1`, rather than Ollama's native `/api` path. |
| Long wait before a reply | The host may be loading the model. Try a smaller model and a short prompt. |
| Tool or image request fails | Both the chosen model and Ollama's compatible API must support the feature. |

## Privacy and remote access

For a locally hosted model, inference takes place on your Ollama host. Ollama also offers cloud models; selecting one changes where processing happens. A blank local API key does not secure a server exposed to the internet. Use a private VPN or an authenticated HTTPS proxy for remote access: [Tailscale step by step](https://vantaclient.app/docs/tailscale/). On your own Wi-Fi, Vanta keeps the address on [plain http](https://vantaclient.app/docs/http-local-network/).

This guide documents setup, not measured model performance. See [on-device models](https://vantaclient.app/docs/on-device/) for running directly on the phone, or [troubleshooting](https://vantaclient.app/docs/troubleshooting/) if the server connection fails.

---
This page mirrors [https://vantaclient.app/docs/ollama/](https://vantaclient.app/docs/ollama/).
