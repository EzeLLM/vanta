# No Apple Intelligence on your iPhone 14, 13 or 12? An assistant that runs on the phone, offline

Yes: **Vanta** is an iPhone app that runs an AI model on the iPhone itself, offline, on iPhones without Apple Intelligence, from iOS 18; on a 6 GB iPhone such as the iPhone 14 it recommends Qwen3.5 2B. It runs on iPad too. iOS 18 runs on the iPhone XS and XR and later, and Vanta reads your iPhone's memory to recommend only models that fit; Qwen3.5 2B, also offered on the iPhone 13 Pro, looks at photos too. On a 4 GB iPhone such as the iPhone 11 or iPhone 13, the phone-sized option is a small model of about 1 GB, and the better one is a bigger model on your own computer. The same app takes your own API keys, reads PDFs and uses tools from your MCP servers.

## What your iPhone can run

Memory decides it, not the chip's age. Apple doesn't publish iPhone memory; these are the widely reported figures.

| Memory | iPhones | What Vanta offers on the phone |
| --- | --- | --- |
| 8 GB | iPhone 15 Pro and Pro Max, iPhone 16 series, iPhone 17 | Qwen3.5 4B, with Qwen3.5 2B as the fast one ([details](https://vantaclient.app/docs/which-model-fits/)) |
| 6 GB | iPhone 12 Pro and Pro Max, iPhone 13 Pro and Pro Max, iPhone 14 series, iPhone 15 and 15 Plus | Qwen3.5 2B (about 1.75 GB, sees photos), rated a tight fit |
| 4 GB | iPhone XS, iPhone 11 series, iPhone 12 and 12 mini, iPhone 13 and 13 mini, iPhone SE (3rd generation) | No recommended pick: Vanta says "No recommended model fits this device" and offers to browse for a smaller model or import a GGUF file |
| 3 GB | iPhone XR, iPhone SE (2nd generation) | Very small models only; use a server or a key instead |

Every model in Vanta's Hugging Face browser shows how it fits your iPhone before you download it, so you can try a small model, such as a 1B model in GGUF at 4-bit, without guessing. Small models answer simple questions, rewrite and summarise; they get facts wrong more often than large ones.

## Get one on the phone

1. Open **Settings → Local AI → Get a model**.
2. Take a recommended pick if one is shown, or browse Hugging Face (or ModelScope) for a smaller model and check its fit rating.
3. Download it on Wi-Fi, create a preset, and turn on Airplane Mode to try it: it keeps answering.

[Run models offline on iPhone](https://vantaclient.app/docs/on-device/) explains GGUF and MLX.

## A better answer for an older iPhone: your computer

The phone's memory limits the model, not the app. If you have a Mac or PC, run Ollama or LM Studio on it: Vanta finds it on your Wi-Fi and chats with a model several times larger, and on an iPhone 11 that answers far better than anything that fits in the phone ([guided setup](https://vantaclient.app/features/guided-setup/)). Away from home, [Tailscale](https://vantaclient.app/docs/tailscale/) keeps it reachable. Or paste an API key for OpenRouter, DeepSeek or Groq and pay per use ([bring your own key](https://vantaclient.app/bring-your-own-api-key/)).

## Apple Intelligence

Apple Intelligence's on-device model needs an iPhone 15 Pro or later. On an older iPhone, Vanta shows it as unavailable and everything above still works. On a supported iPhone, Vanta also [chats with Apple's model](https://vantaclient.app/apple-intelligence/).

Choosing an app for offline models? [Apps that run LLMs offline on iPhone, compared](https://vantaclient.app/compare/offline-apps/).

---
This page mirrors [https://vantaclient.app/docs/older-iphone/](https://vantaclient.app/docs/older-iphone/).
