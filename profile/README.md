# Pemius — Unified AI API Aggregator

**[pemius.com](https://pemius.com)** is an international AI API aggregator providing a single OpenAI-compatible endpoint and API key for leading models (GPT, Claude, Gemini, and multimodal models) with RUB billing.

## Highlights
- **One API key & base URL** for text, reasoning, image, video, audio, and 3D models
- **OpenAI-compatible** integration for Python, Node.js, cURL, Cursor, Cline, and LiteLLM
- **RUB billing** with transparent balance top-ups; USD is an estimate at the current rate
- **Russian cards, SBP, YuMoney and SberPay**; crypto via Trybit when enabled; international cards are coming soon

## Repositories
- [pemius](https://github.com/pemius-ai/pemius) — website and API gateway source (Next.js, TypeScript, SQLite)
- [pemius-models](https://github.com/pemius-ai/pemius-models) — public model catalog and pricing
- [examples](https://github.com/pemius-ai/pemius/tree/main/examples) — OpenAI-compatible examples
- [.github](https://github.com/pemius-ai/.github) — this profile

## Quick Start (Python)
```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_PEMIUS_API_KEY",
    base_url="https://pemius.com/v1",
)

resp = client.chat.completions.create(
    model="gpt-5-2",
    messages=[{"role": "user", "content": "Hello from Pemius"}],
)
print(resp.choices[0].message.content)
```

## Links
- Website: https://pemius.com
- Docs: https://pemius.com/docs
- Models: https://pemius.com/models
- Telegram: https://t.me/pemius_news
- Email: info@pemius.com
