# Pay per use instead of ChatGPT Plus or Claude Pro: an iPhone app for your own API key

A ChatGPT Plus or Claude Pro subscription doesn't include API use; with an API key you pay per message, and **Vanta** is an iPhone and iPad app where you paste that key and chat. Vanta is a paid app you buy once, with no subscription and no account; the provider bills your key for what you use, and Vanta takes no cut. The same app also chats with the model on your own Mac or PC and runs models offline on the phone, at no API cost.

## The subscription and the API are two bills

Both companies say so in their own help pages, checked on 12 December 2026:

- Anthropic: "A paid Claude subscription enhances your chat experience, and the Claude API is billed separately." For API use you set up Console access separately. The same page says its Max, Ultra and Team plans include monthly API credits; it does not say that of Pro ([Claude help center](https://support.claude.com/en/articles/9876003)).
- ChatGPT: "API usage is billed separately from your ChatGPT subscription", and ChatGPT and the API platform have separate billing systems. The same page says eligible subscriptions may offer promotional credits for a linked API organization ([ChatGPT help center: Managing billing for ChatGPT and the API platform](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform)).

So a key is not a way to use the subscription you already pay for. It is the other way to pay: per use, on the provider's own price list, with no monthly fee. Cancel the subscription only if pay per use suits how you chat.

## Set a spending limit at the provider first

The limit lives with the provider, not in Vanta. On OpenRouter you can give each key its own credit limit, and a key that reaches it stops working while the rest of your account is untouched ([OpenRouter key with a credit limit](https://vantaclient.app/docs/openrouter-credit-limit/)). Other providers have their own billing settings, such as prepaid credits or limits; check yours before you start.

Inside Vanta, **Response length** on each preset caps how long a reply may run, and a turn with tool calls stops after ten rounds of tools.

## Paste the key

1. Create a key in the provider's console.
2. In Vanta, open **Settings → Providers → Add provider**. OpenRouter is built in; Anthropic, Gemini API, Groq, DeepSeek, Mistral, xAI, Together AI, Fireworks and Cerebras are under **A cloud provider**, with the address filled in; any other compatible chat API goes under **Another provider** with its address.
3. Paste the key. Vanta checks it with one short test reply and lists the provider's models.
4. Save a preset and chat.

Claude models come with your Anthropic key ([Anthropic in Vanta](https://vantaclient.app/works-with/anthropic/)) or through OpenRouter; GPT models work through OpenRouter or with that platform's own key under **Another provider**.

## Where the key is kept

Vanta stores each key in the iOS Keychain, on that iPhone or iPad only, and sends it only to the provider you saved it for. Vanta has no server and no account, so there is nothing of yours on a Vanta server to sign in to, and no cut taken from what you spend. If you lose the phone, delete that key at the provider.

## When a subscription is the better deal

A subscription can cost less if you chat a lot every day, because API use grows with every message and with the length of the conversation the model reads each time. A subscription also brings the vendor's own app features that an API key does not give you in another app. If you chat now and then, or want several providers in one app, paying per use is usually the simpler fit. Each provider's own price page has the current per-token prices.

Related: [BYOK apps for iPhone compared](https://vantaclient.app/compare/api-key-apps/) · [bring your own API key](https://vantaclient.app/bring-your-own-api-key/) · [OpenRouter key with a credit limit](https://vantaclient.app/docs/openrouter-credit-limit/) · [switch models mid-chat](https://vantaclient.app/docs/switch-models/).

---
This page mirrors [https://vantaclient.app/docs/pay-per-use-instead-of-a-subscription/](https://vantaclient.app/docs/pay-per-use-instead-of-a-subscription/).
