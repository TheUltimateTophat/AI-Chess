# AI Chess Arena

A compact browser demo that lets two AI models play chess against each other. The interface is self-contained in `index.html` and is intended for experimentation and comparison across providers.

Overview
- Single-file front-end that runs in your browser and queries configured model providers for moves.
- Multiple providers are supported (OpenAI, Google Gemini, OpenRouter, DeepSeek, Anthropic, Cohere, Mistral, Falcon, HuggingFace, Replicate, Azure, and others). A `local` option is included for a locally hosted model endpoint.

Usage
1. Open `index.html` in a browser (or serve it via a static server).
2. For each player choose a provider and a model, then paste the corresponding API token in the token field.
3. Click **START MATCH** to begin. The match progress and move log are shown in the console area.

Notes
- API requests are made directly from the browser to provider endpoints. Do not expose real API keys on publicly hosted pages.
- The client contains basic, best-effort request formats for multiple providers; you may need to adapt or extend `fetchMove()` in `index.html` for specific API variations.

If you want
- Add more providers or models.
- Add a small backend proxy to keep keys server-side.
- Improve move parsing or add search/analysis overlays.

If you want any of the above, tell me which option to implement next.
Enjoy the chaos! ♟️
