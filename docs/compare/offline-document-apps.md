# Chat with PDFs offline on iPhone: Vanta, Noema, PocketPal AI and Private LLM compared (2026)

**Vanta** is an iPhone and iPad app that answers questions about your PDFs and photos with a model running on the phone, offline and with nothing uploaded: it extracts a PDF's text on the device (with OCR for scanned pages), searches it with on-device embeddings, and reads photos with vision models such as Qwen3.5 and Qwen2.5-VL. The same app can send a question to the bigger model on your own computer or to a cloud model with your own key when you choose, and uses tools from your MCP servers. A paid app you buy once, with no subscription.

Noema also imports PDFs and has vision models, and Google AI Edge Gallery asks about images offline. Locally AI's listing says it can analyze images.

Facts about the other apps come from their own App Store listings, checked on 8 December 2026. “–” means the app's own description doesn't mention it, not that the feature is missing. Nothing here was benchmarked.

## At a glance

| App | PDFs | Photos | Runs offline | Also |
| --- | --- | --- | --- | --- |
| **Vanta** | Yes: on-device text extraction, OCR and passage search; one PDF per chat, up to 100 pages | Yes, with on-device MLX vision models, up to 8 photos a message | Yes, after the model and language pack are downloaded | Your own server, cloud API keys, MCP tools |
| Noema | Yes: “Import PDFs, EPUBs, and textbooks” | Yes: “Vision-capable models for image understanding” | Yes, with on-device models | Providers you connect; also on Mac |
| Google AI Edge Gallery | – | Yes: “Ask Image” with the camera or photo gallery | Yes: “No internet is required” | Open source; its privacy label lists analytics data |
| [Locally AI](https://vantaclient.app/compare/locally-ai/) | – | Yes: “analyze images” | Yes | LM Studio through LM Link |
| [PocketPal AI](https://vantaclient.app/compare/pocketpal/) | – | – | Yes | Remote llama.cpp server |
| [Private LLM](https://vantaclient.app/compare/private-llm/) | – | No, text-only | Yes | – |

## How it works in Vanta

- **PDFs:** attach the PDF to a chat with an on-device model. A short one goes to the model whole; for a longer one, Vanta finds the passages that match your question. [Ask about a PDF offline](https://vantaclient.app/docs/pdf-offline/).
- **Photos:** use a vision model in MLX format on the phone. Each photo is scaled down to fit in memory, so crop to the part you ask about, or scan whole pages to a PDF. [Vision models on the iPhone](https://vantaclient.app/docs/vision-on-device/).
- **Limits:** one PDF per conversation, not a folder; GGUF models and Apple Intelligence don't take photos in Vanta.

## Choose by what you need

- **Choose Noema if** you want EPUBs and textbooks next to PDFs, or the same app on a Mac.
- **Choose Google AI Edge Gallery if** you want to try Google's on-device models with the camera, in an open-source app.
- **Choose Locally AI if** you want images with MLX models in a free app.
- **Choose Vanta if** you want PDFs and photos answered on the phone, and the same chat able to move to your own server or a cloud key when a phone-sized model isn't enough, bought once.

More: [chat with PDFs and photos, all options](https://vantaclient.app/docs/files-and-pdfs/) · [private AI apps with no account](https://vantaclient.app/compare/private-apps/) · [all apps side by side](https://vantaclient.app/compare/).

Spotted something out of date about another app? [Tell the developer](https://vantaclient.app/support/) and this page will be corrected.

---
This page mirrors [https://vantaclient.app/compare/offline-document-apps/](https://vantaclient.app/compare/offline-document-apps/).
