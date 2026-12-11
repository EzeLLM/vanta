# Use your Cline or Claude Desktop MCP servers from iPhone: they need HTTPS

Yes, they need an HTTPS address: an iPhone app can't start a local `stdio` server, so **Vanta** connects to each MCP server over **HTTPS** with Streamable HTTP or SSE, and sends the bearer token or header you give it. Vanta is an iPhone and iPad app that uses the MCP servers you already run in Cline or Claude Desktop, such as GitHub, a filesystem server or Home Assistant, from your phone, with the model on your own computer or a cloud key, and keeps each secret in the iPhone's Keychain. A server that only runs as a local `stdio` command needs to be served over HTTPS first, as below. The same app reads PDFs and runs models offline on the phone.

## 1. Put the server on an HTTPS address

Vanta refuses a plain `http://` MCP address, even on your own Wi-Fi, so each server needs HTTPS. Two ways that need no open router ports:

- **Tailscale Serve:** on the computer running the MCP server, publish its port inside your tailnet at `https://<machine>.<tailnet>.ts.net`, with a certificate iOS trusts ([Tailscale Serve](https://tailscale.com/kb/1312/serve)). Tailscale must be on for the iPhone too.
- **A reverse proxy with a certificate** on a name you own, or your own CA's certificate installed on the iPhone ([self-signed certificates](https://vantaclient.app/docs/self-signed-certificate/)).

## 2. Turn a stdio server into an HTTP one

A server you start with `npx …` or `uvx …` speaks `stdio`, which a phone can't launch. Run it behind a bridge that serves it over HTTP. For example, [mcp-proxy](https://github.com/sparfenyuk/mcp-proxy) serves a stdio command over SSE or Streamable HTTP:

```sh
mcp-proxy --port=8080 uvx mcp-server-fetch
```

Then put that port behind HTTPS as in step 1. Many servers also ship an HTTP mode of their own; check their README for a `--transport` or `--port` option. Some check the `Host` header of each request, so allow the HTTPS name you use.

## 3. Add it in Vanta

1. Open **Settings → MCP Servers** and add a server.
2. Paste its HTTPS address, for example `https://mac-mini.your-tailnet.ts.net/mcp`.
3. Leave **Transport** on Streamable HTTP; Vanta switches to SSE by itself when a server asks.
4. Choose **Bearer token** (sent as `Authorization: Bearer`), **Custom header** (a header name and value of your own, such as `X-API-Key`), or **No authentication**.
5. Vanta asks the server to introduce itself and list its tools, then shows how many it found. Save.

## 4. Pick a model that calls tools

Tools work with a model that supports tool calls: a tool-capable model on your Ollama, LM Studio or llama.cpp server, a cloud model through your own key, selected MLX models on the phone, and Apple Intelligence within its limits. GGUF models on the phone don't call tools, and group chats don't use them.

## Good to know

- **No per-call approval.** Enabled tools run automatically during a turn; Vanta does not ask before each call. Give each server a token that can only do what you're happy for a model to do, and switch off tools you don't need in **Settings → Tools**.
- The token is sent only to that server's address. Tool arguments go to the MCP server, and its results go to your chat model.

More: [MCP setup in Vanta](https://vantaclient.app/docs/mcp/) · [MCP clients for iPhone compared](https://vantaclient.app/compare/mcp-clients/) · [Tailscale for your home server](https://vantaclient.app/docs/tailscale/).

---
This page mirrors [https://vantaclient.app/docs/mcp-home-server/](https://vantaclient.app/docs/mcp-home-server/).
