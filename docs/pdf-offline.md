# Ask questions about a PDF offline on iPhone, without uploading it anywhere

**Vanta** is an iPhone and iPad app that answers questions about a PDF entirely on the phone: it extracts the text on the device (with on-device OCR for scanned pages), finds the relevant passages with Apple's on-device embeddings, and a GGUF or MLX model on the phone writes the answer. Nothing is uploaded, and it works in Airplane Mode. The same app can also send the question to the model on your Mac or PC, or to a cloud model through your own API key, when you choose to.

## Before you go offline

Do these once, on Wi-Fi:

1. **Download a model:** **Settings → Local AI → Get a model**. Vanta recommends the ones that fit your iPhone ([which model fits](https://vantaclient.app/docs/which-model-fits/)).
2. **Download the language pack** for your documents' language: **Settings → Documents → Language packs**. It lets Vanta index a PDF on the device; without it, Vanta can't build the passage index offline.
3. Leave **Settings → Documents** on **Apple** embeddings ("Free, on-device. Works offline."). The other choice, Cloud, sends text to your active provider.

## Ask about the PDF

1. Open a chat with the on-device preset.
2. Attach the PDF with the attachment control and wait for it to finish processing.
3. Ask a focused question: "Which items have serial numbers starting with 7?" or "What is the notice period?"

A short document can fit in the model's context whole. For a longer one, Vanta searches it and gives the model the passages that match your question. Check important answers against the page; small on-device models miss things a large model would catch.

## Limits

- **One PDF per conversation.** Attaching another replaces it for that chat. A folder of PDFs searched together is not something Vanta does.
- **Up to 30 pages by default, 100 if you choose it** in **Settings → Documents**, and files up to 100 MB. Encrypted PDFs are refused.
- **OCR quality** depends on the scan. A clean scan reads well; a skewed phone photo of a page less so.
- **Context size:** a phone-sized model has a smaller window than a server model, so it sees fewer passages at once.

## What stays on the device

With an on-device model, Apple embeddings and no tools turned on, the document, its index and the conversation never leave your iPhone. If you switch the chat to your own server or a cloud model, the passages needed for each answer are sent to that endpoint, and nowhere else ([privacy](https://vantaclient.app/privacy/)).

For photos rather than PDFs, use an [on-device vision model](https://vantaclient.app/docs/vision-on-device/). All PDF options, including server and cloud models: [chat with PDFs and photos](https://vantaclient.app/docs/files-and-pdfs/). Choosing an app: [apps that answer questions about PDFs and photos offline](https://vantaclient.app/compare/offline-document-apps/).

---
This page mirrors [https://vantaclient.app/docs/pdf-offline/](https://vantaclient.app/docs/pdf-offline/).
