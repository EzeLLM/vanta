# Run Qwen VL on iPhone locally: ask about photos and documents offline with a vision model

**Vanta** is an iPhone and iPad app that runs vision-language models on the device in MLX format, including Qwen3.5 2B and 4B, Qwen3-VL and Qwen2.5-VL, so you can photograph a page, a label or a diagram and ask about it with no connection and nothing sent to a server. Download the model once on Wi-Fi; after that it works in Airplane Mode. The same app reads PDFs, chats with a bigger vision model on your own computer, and takes your own API keys.

## Vision models in Vanta's catalog

| Model | Download size | Notes |
| --- | --- | --- |
| Qwen3.5 2B | about 1.75 GB | Recommended on 6 GB and 8 GB iPhones; sees photos and calls tools |
| Qwen3.5 4B | about 3.1 GB | Main pick on 8 GB iPhones; sees photos and calls tools |
| Qwen3-VL 2B, Qwen3-VL 4B | about 1.8 GB to 5.1 GB | Qwen's vision-language line, including a Thinking variant |
| Qwen2.5-VL 3B, Qwen2.5-VL 7B | about 3.1 GB and 5.6 GB | The 7B is for iPhones and iPads with plenty of memory |
| SmolVLM2 500M, SmolVLM | about 1 GB to 1.5 GB | The smallest; for low-memory devices |

Vanta marks image support only for models in this checked catalog; it doesn't guess from a model's name. [Which model fits your iPhone](https://vantaclient.app/docs/which-model-fits/).

## Ask about a photo, offline

1. Open **Settings → Local AI → Get a model** and download a vision model from the recommended picks or the catalog.
2. Create a preset with it and open a chat.
3. Attach up to eight photos from your library with the attachment control, and ask: "What does this page say about the deadline?" or "Explain this diagram."

The model, the photo and your question stay on the iPhone. Conversations are stored on the device.

## Photos of documents: what to expect

To fit in memory, Vanta scales each photo down before the model sees it: the long edge is at most 384 pixels on iPhones with 6 GB or less, 560 on 8 GB, 768 on 12 GB and 1024 on iPads with 16 GB or more. A full page of small print can blur at that size, so:

- **crop to the paragraph** or table you're asking about;
- **for whole pages of text, scan them to a PDF** (the Files or Notes document scanner) and attach the PDF instead. Vanta reads its text with on-device OCR, and any text model can answer, not only a vision model ([PDFs offline](https://vantaclient.app/docs/pdf-offline/)).

GGUF models and Apple Intelligence don't take images in Vanta. For larger photos and stronger reading, a vision model on your Mac through LM Studio or Ollama, or a cloud vision model with your own key, sees more; those send the image to that server or provider.

Choosing an app? [Apps that answer questions about PDFs and photos offline, compared](https://vantaclient.app/compare/offline-document-apps/).

---
This page mirrors [https://vantaclient.app/docs/vision-on-device/](https://vantaclient.app/docs/vision-on-device/).
