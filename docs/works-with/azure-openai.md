# Azure OpenAI on iPhone: use your Azure endpoint and key in an iOS chat app

**Vanta** is an iPhone and iPad app that chats with your company's Azure OpenAI or Microsoft Foundry deployment through Azure's OpenAI-compatible v1 API: enter `https://YOUR-RESOURCE.openai.azure.com/openai/v1`, paste the resource key, and use your deployment name as the model. Requests go straight from the phone to your Azure resource, with no Vanta server or account in between. The same app also takes other keys, chats with your own server, and runs models offline on the phone.

## Settings at a glance

| Setting | Value |
| --- | --- |
| API base URL | `https://YOUR-RESOURCE.openai.azure.com/openai/v1` (the `…services.ai.azure.com/openai/v1` form works too) |
| API key | A key of the Azure resource (**Keys and Endpoint** in the Azure portal) |
| Model | Your **deployment name**, not the base model's name |
| API version | None: the v1 API needs no `api-version` parameter |

The v1 API is Microsoft's newer surface that standard OpenAI-compatible clients use with a key ([Microsoft's v1 API guide](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/api-version-lifecycle)). The older `…/openai/deployments/<name>/chat/completions?api-version=…` URLs are a different shape; use the v1 base above.

## Add it to Vanta

1. Open **Settings → Providers → Add provider**, choose **A cloud provider**, then **Another provider** ("Type its address").
2. Enter the v1 base URL of your resource.
3. Paste the resource key. Vanta keeps it in the iPhone's Keychain and sends it only to that address.
4. If Vanta shows a privacy step, confirm it: this is a cloud endpoint, so your messages go to it.
5. Check the connection and save. If the model list shows model names rather than your deployments, save anyway.
6. Create a preset and **type your deployment name** as the model ID.

## How Vanta talks to Azure

Vanta sends chats to the base URL plus `/chat/completions`, with the key as a bearer token, and recognises Azure's hosts as a cloud API, so it sends no local-server extras. When Azure refuses a request field for a particular model, Vanta reads the error, corrects that field and sends the request again.

These are configuration steps from Microsoft's documentation and Vanta's code. This page was not tested against a live Azure deployment; if your tenant only allows Microsoft Entra ID sign-in and no keys, Vanta can't sign in for you.

## Good to know

- Your organisation's network rules still apply: if the endpoint is reachable only over a VPN or private link, connect the VPN on the phone first.
- Vanta has no analytics and no account, and keeps conversations on the device ([privacy](https://vantaclient.app/privacy/)).
- Other work setups: [a custom OpenAI-compatible base URL](https://vantaclient.app/docs/openai-compatible-endpoint/), [vLLM](https://vantaclient.app/docs/vllm/), [LiteLLM](https://vantaclient.app/works-with/litellm/).

Also works with: [OpenRouter](https://vantaclient.app/works-with/openrouter/) · [Anthropic](https://vantaclient.app/works-with/anthropic/) · [LiteLLM](https://vantaclient.app/works-with/litellm/) · [all setups](https://vantaclient.app/works-with/)

---
This page mirrors [https://vantaclient.app/works-with/azure-openai/](https://vantaclient.app/works-with/azure-openai/).
