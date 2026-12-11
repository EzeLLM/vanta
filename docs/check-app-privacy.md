# Confidential notes on iPhone: an AI app where nothing leaves the phone, and how to check it

With a model downloaded to the phone, **Vanta** answers with nothing sent anywhere: it works in Airplane Mode, has no account and no analytics, and iOS's App Privacy Report shows you what it contacts. Vanta is an iPhone and iPad AI chat app with no analytics SDK, no crash-reporting service and no server of its own, so your chats are never sent to Vanta and never used by Vanta for training. You don't have to take an app's word for that: iOS's **App Privacy Report** lists every domain each app contacts, and below is what Vanta contacts and when. Run a model on the phone and the list for a chat is empty. The same app also chats with your own server and takes your own API keys, each of which you add yourself.

## Check any app yourself

1. Open **Settings → Privacy & Security → App Privacy Report** and turn it on. It records from that moment, for seven days ([Apple's guide](https://support.apple.com/en-us/102188)).
2. Use the app as you normally would for a day.
3. Open the report and tap the app under **App Network Activity**: it lists each domain the app contacted.

Domains of analytics and crash-reporting services stand out next to the AI provider you chose. Also read the app's **App Privacy** label on the App Store, which the developer declares and Apple doesn't verify; the report shows what actually happened.

## What Vanta contacts, and when

| Domain | When |
| --- | --- |
| Your server's address (for example `192.168.1.20`) | When you chat with your own Ollama, LM Studio or other server, open its model list, or let guided setup look for it on your Wi-Fi |
| Your provider's API (OpenRouter, Anthropic, DeepSeek…) | When you chat with a preset that uses that key; also for titles and memory extraction if that preset is active |
| `huggingface.co` or `modelscope.cn` and their download hosts | When you browse or download an on-device or speech model |
| `api.tavily.com` | When a chat uses web search or Deep Research with your Tavily key |
| Your MCP servers | When a model calls one of their tools |
| `api.open-meteo.com` | Only if you turned on weather in templates |
| A remote embedding or transcription service | Only if you set one up instead of the on-device defaults |

With a downloaded model on the phone and no tools in use, a chat contacts nothing. Vanta's privacy manifest declares no tracking and no collected data, and its App Store label says Data Not Collected. Keys are stored in the Keychain on that device only; conversations stay in the app's local database, with no cloud sync. Full list of data flows: [privacy](https://vantaclient.app/privacy/).

## "Not used for training": who can promise it

An app can only promise what happens on its own servers. Vanta has none, so the question moves to where your messages actually go:

- **A model on the phone, or your own server:** no third party receives the chat, so no one can train on it.
- **A cloud API key:** the provider receives the request. Whether it may keep or train on API traffic is in that provider's API terms and account settings, not in any chat app's promise. Read them for the provider you use.

For confidential work, such as interview notes, choose an on-device model, or the model on your own computer, and leave web search and MCP tools off for that chat.

Choosing an app? [Private AI chat apps for iPhone with no account, compared](https://vantaclient.app/compare/private-apps/).

---
This page mirrors [https://vantaclient.app/docs/check-app-privacy/](https://vantaclient.app/docs/check-app-privacy/).
