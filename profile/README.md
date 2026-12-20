# Pemius — Unified AI API Aggregator

**[pemius.com](https://pemius.com)** is an international AI API aggregator providing a single OpenAI-compatible endpoint and API key for leading models (GPT, Claude, Gemini, and multimodal models) with RUB billing support.

## Highlights
- **One API key & base URL** for text, reasoning, image, video, and audio models
- **OpenAI-compatible** integration for Python, Node.js, cURL, Cursor, Cline, and LiteLLM
- **RUB/USD/USDT/EUR billing** with transparent balance top-ups and B2B/enterprise options

## Quick Start (Python)
```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_PEMIUS_API_KEY",
    base_url="[https://pemius.com/v1](https://pemius.com/v1)",
)

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Hello from Pemius"}],
)
print(resp.choices[0].message.content)
