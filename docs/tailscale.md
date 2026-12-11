# Ollama on your iPhone away from home: do you need Tailscale?

Yes, your iPhone needs a private way back to the Mac; **Vanta** works with the Mac's Tailscale address exactly like its home address, with no port opened on your router. Vanta has no relay of its own: Tailscale, installed on the computer and on the iPhone, makes the connection. Give Vanta the computer's Tailscale address, and the same provider for Ollama, LM Studio, llama.cpp or Open WebUI works on your Wi-Fi, on mobile data and abroad, with no port opened on your router. The same app also takes your own API keys for when the computer is off, and runs GGUF and MLX models offline on the phone.

## Set it up once

1. Install [Tailscale](https://tailscale.com/) on the computer that runs the model and on your iPhone, and sign in to the same tailnet on both.
2. Make the server listen on the network, not only on `localhost`: **Expose Ollama to the network** or `OLLAMA_HOST=0.0.0.0` for [Ollama](https://vantaclient.app/docs/ollama/), **Serve on Local Network** for [LM Studio](https://vantaclient.app/docs/lm-studio/), `--host 0.0.0.0` for llama.cpp.
3. Find the computer's Tailscale address in the Tailscale app: an IP such as `100.101.102.103`, or a MagicDNS name such as `mac-mini.your-tailnet.ts.net`.
4. In Vanta, open **Settings → Providers → Add provider → On my computer or server**, choose your server, tap **Type the address instead**, and enter `100.101.102.103:11434` (Ollama) or `100.101.102.103:1234` (LM Studio).
5. Check the connection and save.

Vanta treats Tailscale addresses (`100.64.0.0/10`) and `.ts.net` names as your own network, so it uses `http://` for them without you typing it. Tailscale encrypts the traffic between the two devices, so plain http inside the tailnet does not cross the internet unencrypted.

## Already set up on home Wi-Fi?

You can keep the LAN provider and add a second one with the Tailscale address, or replace the address under **Settings → Providers** with the Tailscale one, which works at home too. One provider with the Tailscale address is the simplest: nothing to switch when you leave the house.

## Open WebUI or an HTTPS name

For [Open WebUI](https://vantaclient.app/works-with/open-webui/) in Docker on a NAS, use the NAS's Tailscale address and the port Open WebUI publishes. If you want an `https://` name with a valid certificate, Tailscale Serve can publish a local port inside your tailnet at `https://<machine>.<tailnet>.ts.net`; it requires HTTPS certificates to be turned on for your tailnet ([Tailscale Serve](https://tailscale.com/kb/1312/serve)). Serve stays inside your tailnet; Funnel, which publishes to the internet, is a different feature and not needed here.

## If it doesn't connect

| Symptom | Check |
| --- | --- |
| Times out away from home | The Tailscale VPN is switched on in the iPhone's Tailscale app, and the computer is awake. |
| Works by IP, not by name | MagicDNS is on for the tailnet, or use the `100.x` IP. |
| Works on Wi-Fi only | The saved address is the LAN one (`192.168…`); use the Tailscale address instead. |
| Jan answers `403 Invalid host header` | Add the Tailscale IP or name to Jan's Trusted Hosts ([Jan](https://vantaclient.app/works-with/jan/)). |

A slow answer over mobile data is usually the model, not the tunnel: see [slow models and the request timeout](https://vantaclient.app/docs/slow-server-timeout/).

Related: [plain http:// on your home network](https://vantaclient.app/docs/http-local-network/) · [one Mac mini for the whole family](https://vantaclient.app/docs/family-server/) · [Ollama and LM Studio apps compared](https://vantaclient.app/compare/ollama-apps/).

---
This page mirrors [https://vantaclient.app/docs/tailscale/](https://vantaclient.app/docs/tailscale/).
