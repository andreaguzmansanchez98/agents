# agents
Agentic flow tests.

## Guías para aprender a usar LLMs por API

- [`notebooks/01_openai_basico.ipynb`](notebooks/01_openai_basico.ipynb): API de OpenAI.
- [`notebooks/02_gemini_basico.ipynb`](notebooks/02_gemini_basico.ipynb): API de Gemini.

## Cómo empezar

1. Instala [uv](https://docs.astral.sh/uv/).
2. Instala las dependencias: `uv sync`
3. Copia `.env.example` a `.env` y pon tus keys (`OPENAI_API_KEY` y `GOOGLE_API_KEY`).
4. Abre un notebook en VS Code y elige el kernel del entorno `.venv`.

`.env` está ignorado por Git: no subas tus keys.

Ejecutar los notebooks consume tu cuota de las APIs. La generación de imágenes está desactivada por defecto (`GENERAR_IMAGEN = False`).
