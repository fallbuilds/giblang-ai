# Giblang AI

**Giblang AI** (*Generative Intelligence for Building, Learning, Automation, Navigation & Guidance*) adalah platform asisten AI coding, autonomous agent, dan API OpenAI-compatible asal Indonesia.

- **Website Resmi**: [https://giblang.web.id](https://giblang.web.id)
- **Dokumentasi API**: [https://giblang.web.id/docs](https://giblang.web.id/docs)

## Fitur Utama

- **Autonomous AI Agent di Chat**: Menulis & mengedit file di sandbox, menjalankan perintah terminal (`node`, `python3`, `php`), pencarian web real-time, serta browsing & screenshot via Chromium headless.
- **OpenAI-Compatible API (`/api/v1/chat/completions`)**: Mendukung penuh **Tool Calling / Function Calling** dan SSE streaming — siap dipakai di Cursor, Cline, Roo Code, n8n, LangChain, Python, dan Node.js.
- **Multi-Model Routing**: Mendukung `giblang-ai-core`, `claude-fable-5.2`, `gpt-6.2-astra`, `glm-5.4`, `kimi-k3.1-pro`, `qwen4-max`, dan `deepseek-v4.1-flash-1017`.

## Contoh Penggunaan API

### JavaScript / Node.js
```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.GIBLANG_API_KEY,
  baseURL: "https://giblang.web.id/api/v1",
});

const res = await client.chat.completions.create({
  model: "giblang-ai-core",
  messages: [{ role: "user", content: "Halo Giblang AI!" }],
});

console.log(res.choices[0].message.content);
```

### Python
```python
from openai import OpenAI
import os

client = OpenAI(
    api_key=os.environ["GIBLANG_API_KEY"],
    base_url="https://giblang.web.id/api/v1",
)

res = client.chat.completions.create(
    model="giblang-ai-core",
    messages=[{"role": "user", "content": "Halo Giblang AI!"}],
)

print(res.choices[0].message.content)
```

## Lisensi & Kontak

Dikembangkan oleh **Naufal Ramadhan Wicaksana** ([github.com/fallbuilds](https://github.com/fallbuilds)).
Kunjungi **[giblang.web.id](https://giblang.web.id)** untuk mencoba langsung.
