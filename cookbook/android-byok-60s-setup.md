# Android BYOK 60-Second Setup Guide

Set up **HeyCC on Android** with your own API key (Bring Your Own Key) in under a minute. HeyCC connects directly from your device to your chosen model provider — no middleman proxy, no subscription markup, and your keys stay encrypted locally in Android Keystore.

---

## Supported Providers

| Provider | Default Base URL | Example Models |
| :--- | :--- | :--- |
| **Anthropic (Claude)** | `https://api.anthropic.com` | Claude Sonnet 4, Claude Opus 4, Claude Haiku |
| **Google Gemini** | `https://generativelanguage.googleapis.com` | Gemini 2.5 Pro, Gemini 2.5 Flash |
| **OpenAI** | `https://api.openai.com/v1` | GPT-4.1, o3, o4-mini |
| **OpenRouter** | `https://openrouter.ai/api/v1` | Any OpenRouter model slug |
| **DeepSeek** | `https://api.deepseek.com/v1` | `deepseek-chat`, `deepseek-reasoner` |
| **Local / LAN (Ollama, LM Studio, vLLM)** | `http://<LAN-IP>:11434/v1` | Any locally hosted OpenAI-compatible model |

---

## Step-by-Step (60 Seconds)

### 1. Copy Your Provider API Key
Create an API key from your preferred provider console:
- Anthropic Console (`sk-ant-...`)
- Google AI Studio (`AIza...`)
- OpenAI Platform (`sk-...`)
- Or your OpenAI-compatible gateway / self-hosted endpoint

### 2. Add the Provider in HeyCC
1. Open **HeyCC** and tap **Settings** (gear icon).
2. Go to **Providers / API Keys** and tap **Add Provider**.
3. Choose the provider preset (**Anthropic**, **Gemini**, **OpenAI**, or **OpenAI-Compatible**).
4. Paste your **API Key** (and **Base URL** if using a custom or LAN endpoint).
5. Select your default model and tap **Test Connection**.

### 3. Start Chatting
Return to the main screen, tap **New Chat**, and send a test prompt (e.g., `Hello, confirm which model is responding.`).

---

## Privacy & Security Model

- **On-Device Key Storage**: Credentials are stored locally using Android Keystore encryption.
- **Direct Requests**: API requests go straight from your Android device to the provider endpoint you configured.
- **Multi-Profile Switching**: You can configure multiple providers (e.g., Gemini Flash for quick tasks, Claude Sonnet for coding/agent loops, local Ollama on home Wi-Fi) and switch per conversation.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `401 Unauthorized` | Extra whitespace or revoked key | Re-copy the key without leading/trailing spaces and verify billing is active on the provider account. |
| `404 Not Found` | Missing `/v1` on custom OpenAI-compatible URL | Ensure the Base URL ends with `/v1` (e.g., `https://openrouter.ai/api/v1`). |
| Connection timeout on LAN Ollama | Ollama bound only to `127.0.0.1` | Start Ollama with `OLLAMA_HOST=0.0.0.0` and verify your phone is on the same Wi-Fi/Tailscale network. |
| `429 Rate Limit` | Provider tier quota reached | Switch to a lighter model or check usage limits in your provider dashboard. |

---

**Next**: [Connect Mobile MCP Servers →](android-mcp-mobile.md)
