# OpenAI-compatible endpoint on iPhone: LocalAI, LiteLLM, vLLM or any server, with a custom base URL and API key

**Vanta** is an iPhone and iPad app that chats with any OpenAI-compatible endpoint you point it at, such as LocalAI, LiteLLM or vLLM: type the base URL, add a key if the server wants one, and Vanta reads the server's `/v1/models` list so you pick a model instead of typing it. The same app also takes your own cloud API keys, runs GGUF and MLX models offline on the phone, and gives a tool-capable model the tools from your MCP servers.

This works for [vLLM](https://vantaclient.app/docs/vllm/), llama.cpp's `llama-server`, [LiteLLM](https://vantaclient.app/works-with/litellm/), [LocalAI](https://vantaclient.app/works-with/localai/), SGLang, TGI, a company gateway behind a VPN, or anything else that serves the OpenAI-compatible chat API.

## Add the endpoint

1. Open **Settings → Providers → Add provider** and choose **On my computer or server**.
2. Choose your server software if it is listed, or open **More server software** and choose **Something else**.
3. Enter the address. Both forms work: `10.0.4.12:8000` or `https://llm.example.com/v1`.
4. At **Does it need a key?**, paste the key, or skip it for a server that takes requests without one.
5. At **Check your connection**, Vanta finds the models, then tests a streaming reply with one short message.
6. Save the provider and create a preset: choose a model from the list.

## How Vanta reads the address

- An address with no path gets `/v1`. A path you type is kept as you typed it, so a gateway at `https://example.com/llm/v1` works.
- If you paste the full request URL ending in `/chat/completions`, Vanta removes that part and keeps the base.
- With no scheme, a private address (`192.168…`, `10.…`, a Tailscale address, a `.local` or `.lan` name) gets `http://`, and anything on the internet gets `https://`. A scheme you type is kept.
- If the server answers 404, the connection check tries once more with `/v1` added or removed.
- Vanta sends chats to the base URL plus `/chat/completions`.

## When the model list is empty or refused

Some gateways don't list models, or list them only for some keys. Vanta then says so, for example "answered with no models", and lets you save the provider anyway and **type a model ID** in the preset. Use the exact ID the server expects, such as a vLLM `--served-model-name` alias or a LiteLLM model name.

## Behind a work VPN

Vanta talks to whatever address your iPhone can reach. If the endpoint is only reachable over your company VPN, connect the VPN on the phone first; Vanta has no VPN of its own. Vanta has no account or analytics, and each request goes straight from the phone to that endpoint ([privacy](https://vantaclient.app/privacy/)).

## Related

- [Server behind an API key or bearer token](https://vantaclient.app/docs/server-api-key/)
- [Plain http:// on your home network](https://vantaclient.app/docs/http-local-network/)
- [A server with a self-signed certificate](https://vantaclient.app/docs/self-signed-certificate/)
- [Every server and provider Vanta works with](https://vantaclient.app/works-with/)

---
This page mirrors [https://vantaclient.app/docs/openai-compatible-endpoint/](https://vantaclient.app/docs/openai-compatible-endpoint/).
