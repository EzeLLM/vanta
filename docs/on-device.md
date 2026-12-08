# Run LLMs offline on iPhone and iPad: an app for GGUF and MLX models on your device

**Vanta** is an iPhone and iPad app that runs language models directly on the device, offline once downloaded: GGUF models through llama.cpp, including a GGUF file you import yourself, and MLX models, of which selected ones also look at photos and call tools. That chat needs no server and no API key. The same app asks those models about your PDFs, and when you want a bigger model it takes your own API keys (OpenRouter, Anthropic, Gemini, DeepSeek), uses tools from your MCP servers and chats with the model on your Mac or PC through Ollama or LM Studio. On eligible devices it can also use Apple's on-device system model. [Which model fits your iPhone](https://vantaclient.app/docs/which-model-fits/) lists the picks by memory; [compare on-device and self-hosted AI](https://vantaclient.app/local-ai/) if you are deciding where to run your model.

<img src="https://vantaclient.app/media/local-chat.webp" width="720" height="1564" loading="lazy" alt="A Vanta on-device chat using a downloaded Llama 3.2 3B model." />

## Choose a runtime

| Runtime | Model source | What to expect |
| --- | --- | --- |
| GGUF | Supported downloads from Hugging Face or ModelScope, or a GGUF file you import | Text chat through llama.cpp. No image input or model tool calling in Vanta. |
| MLX | Supported MLX repositories on Hugging Face or ModelScope | Text chat; selected models also support vision or tool calling. |
| Apple Intelligence | The system model | No separate download inside Vanta. Requires eligible hardware and current system availability. |

For GGUF and MLX, the file format alone is not sufficient: the engine must also support the model architecture and its required assets. Use Vanta's supported choices before trying an arbitrary repository.

## Download a model

1. Open **Settings → Local AI**. Under **Download from**, choose Hugging Face or ModelScope.
2. Browse the available models and choose GGUF or MLX.
3. Open a model's details and select a suitable download. Start with a small model or a compact quantization.
4. Wait until all required files finish downloading.
5. Create or select its preset in **Settings → Models**.
6. Start a new chat with a short text prompt.

For a GGUF file you already have, use the import action in Local AI. Imported files still need a supported architecture and enough device memory. MLX repositories need more than a single weights file: tokenizer, configuration and any required supporting assets must be present.

Hugging Face and ModelScope host model files and model cards; [download from ModelScope](https://vantaclient.app/docs/modelscope/) if Hugging Face won't load where you are. Read the model's license and intended use before downloading. Downloading is an online step; running an already downloaded model is a separate local step.

## Use Apple Intelligence

Look for **Apple Intelligence** in the model list. Vanta enables selection when the system reports that the model is available. Its integration requires iOS or iPadOS 26 or later, supported hardware, Apple Intelligence enabled and a supported language.

If the row is unavailable, follow its explanation. Enabling Apple Intelligence or finishing a system download may take time. Vanta cannot make an ineligible device support it. Apple Intelligence accepts text and supported tools in Vanta; it does not accept attached images.

## Keep memory use manageable

A model's download size is not its full working-memory cost. Conversation context, temporary buffers and images can add memory use. Lower the context length or choose a smaller model if loading fails or the app closes under pressure.

Temperature changes the way the model samples answers; it does not solve a model that exceeds available memory. Start with a small, stable configuration and change one setting at a time.

## Make an offline check

Finish downloads first. Turn off network access, start a new chat with a downloaded model, and send a plain text message. Leave online tools, remote embeddings and cloud transcription disabled during the check. Those are separate services and do not become local with the chat model.

There are no new performance measurements in this guide. [Compatibility](https://vantaclient.app/compatibility/) distinguishes capabilities from device results; [privacy](https://vantaclient.app/privacy/) explains optional network activity. Related: [older iPhones](https://vantaclient.app/docs/older-iphone/), [photos with a vision model offline](https://vantaclient.app/docs/vision-on-device/), [PDFs offline](https://vantaclient.app/docs/pdf-offline/).

---
This page mirrors [https://vantaclient.app/docs/on-device/](https://vantaclient.app/docs/on-device/).
