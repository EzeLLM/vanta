# iPhone app for a server behind an API key: llama.cpp --api-key, vLLM, LiteLLM bearer token

**Vanta** is an iPhone and iPad app that connects to an OpenAI-compatible server protected by an API key: it sends the key as `Authorization: Bearer <key>`, which is what llama.cpp's `--api-key`, vLLM's `--api-key` and a LiteLLM master or virtual key expect. Paste the key once; it stays in the iPhone's Keychain. The same app also takes cloud API keys, runs models offline on the phone and uses tools from your MCP servers.

## Set the key on the server

| Server | How it takes a key | Usual port |
| --- | --- | --- |
| [llama.cpp](https://vantaclient.app/works-with/llama-cpp/) | `llama-server --api-key YOUR_KEY` | 8080 |
| [vLLM](https://vantaclient.app/docs/vllm/) | `vllm serve … --api-key YOUR_KEY` | 8000 |
| [LiteLLM](https://vantaclient.app/works-with/litellm/) | The proxy's master key, or a virtual key made from it | 4000 |
| [LM Studio](https://vantaclient.app/works-with/lm-studio/) | Its server's authentication setting | 1234 |

Check it from a computer first. A list request with the key should answer, and one without it should be refused:

```sh
curl http://192.168.1.20:8080/v1/models -H "Authorization: Bearer YOUR_KEY"
```

## Add it to Vanta

1. Open **Settings → Providers → Add provider**, choose **On my computer or server**, then your server, or **More server software → Something else**.
2. Enter the address.
3. At **Does it need a key?**, paste the key. The screen says where it goes: stored in this iPhone's keychain and sent only to that server.
4. Check the connection: Vanta lists the models with the key, then tests one streaming reply.
5. Save, then create a preset with one of the listed models.

To change or remove the key later, open the provider under **Settings → Providers**. A server that needs no key gets no `Authorization` header at all.

## What Vanta sends, and what it can't

- The key goes to that provider's address only, on every chat request and model-list request. It is stored in the Keychain on this device only, not in the chat database, and not synced.
- Vanta sends the key only as a bearer token. A server that wants the key under another header name, such as `X-API-Key`, needs a proxy in front of it that accepts a bearer token.
- A key on a plain `http://` address crosses the network unencrypted. On your own Wi-Fi or over a VPN such as [Tailscale](https://vantaclient.app/docs/tailscale/) that is usually acceptable; on the internet, put the server behind HTTPS.

vLLM notes that `--api-key` does not protect every endpoint of its HTTP server, so a key alone is not a complete boundary for a server open to the internet.

## Related

- [Custom OpenAI-compatible base URL and the /v1/models list](https://vantaclient.app/docs/openai-compatible-endpoint/)
- [A server with a self-signed certificate](https://vantaclient.app/docs/self-signed-certificate/)
- [MCP servers with a bearer token](https://vantaclient.app/docs/mcp-home-server/)

---
This page mirrors [https://vantaclient.app/docs/server-api-key/](https://vantaclient.app/docs/server-api-key/).
