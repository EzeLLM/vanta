# OpenRouter on iPhone with a pasted key and a credit limit, no account sign-in

**Vanta** is an iPhone and iPad app that takes an OpenRouter **API key you paste**, not a sign-in to your OpenRouter account, so you can make a separate key for your phone and give it its own credit limit on OpenRouter. When the key reaches its limit, OpenRouter refuses further requests with it, and the rest of your account is untouched. The same app also takes other keys such as Anthropic or DeepSeek, chats with your own Ollama or LM Studio server, and runs models offline on the phone.

## Make a key with a limit

1. On OpenRouter's [API keys page](https://openrouter.ai/keys), create a key for your phone.
2. Choose a credit limit for it. OpenRouter also offers limits that reset daily, weekly or monthly ([OpenRouter's key docs](https://openrouter.ai/docs/api-keys)).
3. Copy the key.

To raise or remove the limit later, edit the key on OpenRouter; nothing changes in Vanta.

## Paste it into Vanta

1. Open **Settings → Providers → Add provider** and choose **OpenRouter** ("One key for hundreds of models").
2. Paste the key. Vanta stores it in this iPhone's Keychain, on this device only, and sends it only to OpenRouter.
3. Create a preset with a model from OpenRouter's list, free `:free` variants included ([OpenRouter in Vanta](https://vantaclient.app/works-with/openrouter/)).

Vanta never sees your OpenRouter account, balance or other keys. If you lose the phone, delete that one key on OpenRouter.

## Keep each reply from running long

A key limit caps the total. Inside Vanta, two things cap a single turn:

- **Response length** on each preset (Settings → Models → the preset) sets the most tokens a reply may use; leave it on automatic or set a number.
- A turn with tool calls stops after ten rounds of tools, so a model can't loop on a tool forever.

Deep Research and web search make more model calls than a plain question, and background work such as conversation titles and memory extraction uses the active model too. Turn memory extraction off in Settings if you want only your own messages to spend credits.

## Other providers

DeepSeek, Groq and most other providers bill against your account balance, and how you cap spending differs by provider: check the provider's billing settings. Whatever the limit, Vanta holds no money and sells no credits; each provider bills you directly.

Related: [bring your own API key](https://vantaclient.app/bring-your-own-api-key/) · [BYOK apps for iPhone compared](https://vantaclient.app/compare/api-key-apps/) · [switch models mid-chat](https://vantaclient.app/docs/switch-models/).

---
This page mirrors [https://vantaclient.app/docs/openrouter-credit-limit/](https://vantaclient.app/docs/openrouter-credit-limit/).
