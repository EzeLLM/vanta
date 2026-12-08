# One Mac mini as the AI for the whole family: Ollama at home, an app on every iPhone

**Vanta** is an iPhone and iPad app that turns one always-on Mac mini running Ollama into the AI for the whole household: install Ollama on the Mac once, then on each phone Vanta finds it on the Wi-Fi and is ready to chat. Vanta is bought once and its App Store listing includes Family Sharing, so the family's phones don't need a purchase each. There are no accounts to create, and each person's conversations stay on their own phone. The same app also runs small models offline on each phone for when someone is away.

## On the Mac mini (once)

1. Install [Ollama](https://ollama.com/) and download a model that fits the Mac's memory. Vanta can also download one from a phone (step 2 below).
2. In the Ollama app, turn on **Expose Ollama to the network**, so phones can reach it ([Ollama guide](https://vantaclient.app/docs/ollama/)).
3. Keep the Mac awake: in macOS Energy settings, prevent automatic sleep when the display is off, and make sure Ollama starts when the Mac restarts.
4. Give the Mac a fixed address on your router, so the phones' saved address never changes.

## On each iPhone (a minute per phone)

1. Install Vanta; with Family Sharing on, family members find it under their purchases.
2. Open **Settings → Providers → Add provider → On my computer or server → Ollama**. Vanta looks for Ollama on the Wi-Fi, asks iOS for Local Network access, and shows the Mac.
3. Pick a model, or have Vanta download a first one to the Mac (Gemma 3 1B, Llama 3.2 3B or Gemma 3 4B), and Vanta tests one reply.
4. Save. From then on, opening Vanta opens a chat with the family model.

For a parent's phone you set up yourself, that's it: one app, one model, no settings to touch. [How guided setup works](https://vantaclient.app/features/guided-setup/).

## Make it smooth

- **Keep the model loaded.** On Vanta's server page, **Keep loaded** stops Ollama from unloading the model between questions, so the first answer of the day isn't slow ([Ollama models](https://vantaclient.app/docs/ollama-models/)).
- **Several people at once** share the Mac's memory and speed: when two people ask together, one answer may wait for the other. A model that leaves room in memory helps.
- **Away from home:** install [Tailscale](https://vantaclient.app/docs/tailscale/) on the Mac and on each phone, and save the Mac's Tailscale address instead; it works at home too.
- **Offline backup:** a small model downloaded on each phone answers on a plane ([older iPhones](https://vantaclient.app/docs/older-iphone/)).

## Privacy in a shared setup

Vanta stores each person's conversations on their own phone, not on the Mac, so nobody else in the family sees them in Vanta. Ollama itself has no sign-in, so anyone on your Wi-Fi can use it: keep guests on a guest network. Nothing goes to a cloud service unless someone adds a cloud key on their own phone ([privacy](https://vantaclient.app/privacy/)).

Choosing an app for Ollama? [Ollama and LM Studio apps for iPhone compared](https://vantaclient.app/compare/ollama-apps/).

---
This page mirrors [https://vantaclient.app/docs/family-server/](https://vantaclient.app/docs/family-server/).
