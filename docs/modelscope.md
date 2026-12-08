# ModelScope on iPhone: download Qwen, GGUF and MLX models when Hugging Face won't load

**Vanta** is an iPhone and iPad app that downloads on-device models from ModelScope (魔搭, `www.modelscope.cn`) as well as from Hugging Face, so Qwen and other models still download where Hugging Face won't load. You choose the source once, in **Settings → Local AI**. Recommended picks, browsing and downloads then use it. Once a model is downloaded, it runs on your iPhone or iPad with no server, no key and no connection. The same app also takes your own API key for DeepSeek, OpenRouter, Anthropic or Gemini, uses tools from your MCP servers, reads your PDFs and photos, and chats with the model on your Mac or PC through Ollama or LM Studio. [Run LLMs offline on iPhone](https://vantaclient.app/docs/on-device/).

## What ModelScope changes

- **Where the files come from.** Model search, model details and downloads come from ModelScope instead of Hugging Face. The model runs on the device the same way whichever site it came from.
- **The recommended models are on both.** Qwen3.5 4B and Qwen3.5 2B download from a fixed revision on ModelScope, and Vanta checks the weights against their known checksum after the download. [Which model fits your iPhone](https://vantaclient.app/docs/which-model-fits/).
- **The starting choice follows your region.** If your App Store account is in mainland China, or your iPhone's region is China mainland, Vanta starts on ModelScope; everywhere else it starts on Hugging Face. Once you pick a source, Vanta keeps your choice.

## Choose ModelScope

1. Open **Settings → Local AI**.
2. Under **Get a model**, tap **Download from** and choose **ModelScope**.
3. Tap **Recommended picks** for models that fit your device, or **Browse ModelScope** to search any GGUF or MLX repository with a fit check.
4. Open a model and download it.
5. Start a chat with it. It works offline from then on.

The same **Download from** row appears in onboarding and in Create preset, wherever a download can start.

## If a source fails

If Hugging Face or ModelScope can't be reached, or refuses a download that the other site could serve, Vanta offers **Try ModelScope** or **Try Hugging Face**. One tap switches the setting and tries there. Vanta makes this offer once per launch, so two failing sites never send you back and forth; the **Download from** row is always there for a deliberate change.

The recommended models download directly from the other site. For a model you found by browsing, Vanta searches the other site for it instead, because the same `owner/name` there can belong to a different publisher.

## Requirements

- Vanta 3.1.3 or later, on iOS or iPadOS 18 or later.
- An internet connection that reaches `www.modelscope.cn` while the model downloads. Running it afterwards needs none.
- Enough memory and storage for the model. Vanta shows a fit rating before you download.

## Limits

- **No ModelScope sign-in.** A model ModelScope offers only to signed-in accounts can't be downloaded; Vanta tells you so. A Hugging Face token, if you saved one, goes to `huggingface.co` only, never to ModelScope.
- **Not every model is on both sites.** If a recommended model isn't on ModelScope, Vanta says so rather than fetching a different model.
- **The same formats as before.** GGUF models are text-only and call no tools; selected MLX models can see images or call tools. A supported format doesn't guarantee that every model loads.
- **Speech models still come from Hugging Face.** WhisperKit voice models download from Hugging Face whichever source you choose.
- **Models you have stay where they are.** Vanta records which site each download came from. Changing the setting doesn't move or download again a model you already have, and a download in progress finishes on the site it started from.

## Questions

### Hugging Face doesn't load where I am. Can I still download models?

Yes. Open **Settings → Local AI**, tap **Download from** and choose **ModelScope**. The recommended models are on ModelScope too, and **Browse ModelScope** searches it for other GGUF and MLX models. If your App Store account or your iPhone's region is in mainland China, Vanta already starts on ModelScope.

### Is Vanta a ModelScope app?

No. Vanta is an independent iPhone and iPad app, not made by ModelScope. It downloads public models from ModelScope's website and runs them on your device.

### Do I need a ModelScope account?

No. Vanta downloads public models without signing in. A model that ModelScope offers only to signed-in accounts can't be downloaded in Vanta.

### Can I go back to Hugging Face?

Yes. Open **Settings → Local AI → Download from** and choose **Hugging Face**. Models you already downloaded keep working.

---
This page mirrors [https://vantaclient.app/docs/modelscope/](https://vantaclient.app/docs/modelscope/).
