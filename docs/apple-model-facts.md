# Apple Intelligence gets facts wrong in chat apps: is the model too small?

Apple's on-device model is small (Apple describes it as about 3 billion parameters) and built for tasks like summarizing and understanding text, not as a chatbot for world facts; in **Vanta**, an iPhone and iPad app that chats with it, you can give it web search, or switch the same chat to a bigger model. So when it gets a date, a name or a number wrong, that is mostly the model, not the app around it.

## What Apple says about the model

In June 2025 Apple described its on-device foundation model as "a compact, approximately 3-billion-parameter model" that "excels at a diverse range of text tasks, like summarization, entity extraction, text understanding", and added: "It is not designed to be a chatbot for general world knowledge." ([Apple Machine Learning Research: Updates to Apple's On-Device and Server Foundation Language Models](https://machinelearning.apple.com/research/apple-foundation-models-2025-updates)).

A model that size holds far less than the large models behind cloud chat apps. It is good at working with text you give it: a passage, a PDF, a search result. Asked about the world from memory, it guesses more often.

## Give it the facts: web search

In Vanta, Apple's model can use web search, so it answers from what it finds rather than from memory. Web search uses your own Tavily key: add it in **Settings → Providers**, and leave web search on in **Settings → Tools** ([web search in Vanta](https://vantaclient.app/features/web-search/)). Search queries then go to Tavily.

Deep Research, which runs several web searches and answers with citations, is not offered for Apple's model; it needs a model with more room. Apple's model can also answer about a PDF you attach, and use memory and supported tools from your MCP servers ([Apple Intelligence in Vanta](https://vantaclient.app/apple-intelligence/)).

## Or switch the same chat to a bigger model

Tap the model name in the chat bar and pick another preset: the next reply comes from that model, with the whole conversation so far ([switch models mid-chat](https://vantaclient.app/docs/switch-models/)). That can be the model on your Mac or PC through Ollama or LM Studio, a cloud model with your own API key, or a larger GGUF or MLX model on the phone if it fits ([which model fits](https://vantaclient.app/docs/which-model-fits/)).

## What Apple's model is good for in a chat

- Summarizing your own text, and pulling names, dates and figures out of it.
- Answering about a PDF or a search result, where the facts are in front of it.
- Quick replies with no key, no download inside Vanta and no per-token cost, on a device that supports Apple Intelligence with iOS or iPadOS 26 or later.

It takes no photos in Vanta, and its context is compact: Vanta may shorten tool results to make room, and refuses a PDF question rather than answer without the passages it needs.

---
This page mirrors [https://vantaclient.app/docs/apple-model-facts/](https://vantaclient.app/docs/apple-model-facts/).
