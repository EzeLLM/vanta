# Self-signed certificate on your vLLM or llama.cpp server: connect from iPhone and iPad

**Vanta** is an iPhone and iPad app that connects to a vLLM, llama.cpp or other OpenAI-compatible server with a self-signed certificate once your iPhone trusts the certificate that signed it. Vanta has no "skip certificate check" switch: it uses the same certificate checks as the rest of iOS, so the fix is to install your root certificate on the phone and turn on full trust for it. The same app also takes cloud API keys, runs models offline on the phone and uses tools from your MCP servers.

## Option 1: trust your certificate on the iPhone

1. Get the **root certificate** that signed the server's certificate (your company or homelab CA, or the self-signed certificate itself) as a `.cer`, `.crt` or `.pem` file. Never the private key.
2. Send it to the iPhone by AirDrop, Mail or Files and open it. iOS says a profile was downloaded.
3. Install it in **Settings → General → VPN & Device Management**.
4. Turn on full trust in **Settings → General → About → Certificate Trust Settings**, under "Enable full trust for root certificates" ([Apple's instructions](https://support.apple.com/en-us/102390)).
5. Add the server in Vanta: **Settings → Providers → Add provider → On my computer or server**, choose the software or **Something else**, and enter the `https://` address. Check the connection and save.

If Safari on the phone opens `https://your-server/v1/models` without a warning, Vanta will connect too.

### Why a trusted certificate can still fail

iOS also checks the server certificate itself ([Apple's requirements](https://support.apple.com/en-us/103769)):

- the server's DNS name must be in the **Subject Alternative Name**, not only in the common name;
- it needs the **serverAuth** extended key usage;
- it may be valid for at most **825 days**;
- RSA keys of at least 2048 bits, signed with SHA-256 or another SHA-2 hash.

A quick `openssl req -x509` certificate often misses the first two. Reissue it with a SAN for the exact name you type in Vanta. An IP address you type must be in the SAN as an IP entry.

## Option 2: skip TLS inside a private network

On a company VPN or [Tailscale](https://vantaclient.app/docs/tailscale/), the tunnel already encrypts the traffic. There you can use the server's plain address, such as `http://10.0.4.12:8000`; Vanta keeps `http://` for private and Tailscale addresses ([why](https://vantaclient.app/docs/http-local-network/)). Tailscale can also give a machine an HTTPS address with a certificate iOS already trusts, using Tailscale Serve.

## Option 3: a certificate from a public authority

If the server has a public DNS name, a free certificate from a public authority (for example through a reverse proxy such as Caddy) needs no setup on any phone.

## Related

- [Server behind an API key or bearer token](https://vantaclient.app/docs/server-api-key/)
- [Custom OpenAI-compatible base URL](https://vantaclient.app/docs/openai-compatible-endpoint/)
- [vLLM on iPhone](https://vantaclient.app/docs/vllm/) · [llama.cpp on iPhone](https://vantaclient.app/works-with/llama-cpp/)

---
This page mirrors [https://vantaclient.app/docs/self-signed-certificate/](https://vantaclient.app/docs/self-signed-certificate/).
