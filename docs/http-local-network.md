# iPhone app for plain http:// on your home network: LM Studio, Ollama, llama.cpp

**Vanta** is an iPhone and iPad app that connects to a model server on your home network over plain `http://`, such as `http://192.168.1.20:1234` for LM Studio or `http://192.168.1.20:11434` for Ollama. It does not turn a local address into `https`: an address you type with `http://` stays `http://`, and a private address typed without a scheme gets `http://` by itself. The same app also takes your own API keys, runs models offline on the phone and uses tools from your MCP servers.

## What Vanta does with the address

| You type | Vanta uses |
| --- | --- |
| `192.168.1.20:1234` | `http://192.168.1.20:1234/v1` |
| `http://192.168.1.20:1234` | `http://192.168.1.20:1234/v1` |
| `gaming-pc.local:11434` | `http://gaming-pc.local:11434/v1` |
| `100.101.102.103:11434` (Tailscale) | `http://100.101.102.103:11434/v1` |
| `llm.example.com` | `https://llm.example.com/v1` |

Private ranges, link-local addresses, Tailscale addresses and home-network names (`.local`, `.lan`, `.home.arpa`, `.internal`, `.ts.net`) count as your own network. Add provider says it in one line: "LAN addresses use http, hosted ones https." An address with no path gets `/v1`.

## Make the server listen on the network

A server that listens only on `localhost` can't be reached from the phone, whatever the app.

- **LM Studio:** turn on **Serve on Local Network** in its server settings. Default port 1234. [LM Studio guide](https://vantaclient.app/docs/lm-studio/).
- **Ollama:** turn on **Expose Ollama to the network** in the Ollama app, or set `OLLAMA_HOST=0.0.0.0`. Port 11434. [Ollama guide](https://vantaclient.app/docs/ollama/).
- **llama.cpp:** start `llama-server` with `--host 0.0.0.0`. Port 8080. [llama.cpp](https://vantaclient.app/works-with/llama-cpp/).

On a real iPhone, `localhost` and `127.0.0.1` are the phone itself; Vanta refuses them and asks for your computer's LAN or Tailscale address.

## Allow Local Network access

The first time Vanta reaches a device on your Wi-Fi, iOS asks whether it may find and connect to devices on your local network. Allow it. If you declined, turn it on in the iPhone's **Settings → Privacy & Security → Local Network → Vanta**. Without it, a LAN address times out even though the server is running.

You can also skip the typing: for Ollama, LM Studio and four other servers, Vanta looks for the server on your Wi-Fi and fills in the address ([guided setup](https://vantaclient.app/features/guided-setup/)).

## Is http safe here?

Plain http is not encrypted. On your own Wi-Fi, or inside a VPN such as Tailscale, which encrypts the traffic itself, that is the usual setup. Don't open an unauthenticated http server to the internet: for access from outside, use [Tailscale](https://vantaclient.app/docs/tailscale/) or an HTTPS reverse proxy. A guest Wi-Fi network often keeps devices apart, so use the same network as the computer.

Choosing an app for your server? [Ollama and LM Studio apps for iPhone compared](https://vantaclient.app/compare/ollama-apps/).

---
This page mirrors [https://vantaclient.app/docs/http-local-network/](https://vantaclient.app/docs/http-local-network/).
