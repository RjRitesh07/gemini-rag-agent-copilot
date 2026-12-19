# Gemini RAG Agent Copilot

A modular three-part AI engineering project built in Google Colab that combines **semantic search & FAISS RAG**, **reusable LangChain `@tool` functions**, and an **interactive Gradio chat copilot**.

## Project Modules

| Module | Notebook | Purpose | Key Output / Behavior |
| :--- | :--- | :--- | :--- |
| **Module 1** | `notebooks/01_semantic_search_faiss_rag.ipynb` | Chunks sample notes and PDF pages (`researchppr.pdf`), computes embeddings with `all-MiniLM-L6-v2`, checks cosine similarity, and persists a FAISS index. | Saves vector index to `faiss_ai_kb/` (354 total chunks in the Colab run: 4 sample docs + 70 PDF chunks). |
| **Module 2** | `notebooks/02_agent_tools_langchain.ipynb` | Defines LangChain `@tool` wrappers for Wikipedia, DuckDuckGo search, LLM bullet summarization, clock/date, and Open-Meteo weather. | Invokes tools with `gemini-3.5-flash-lite` for grounded lookups and summaries. |
| **Module 3** | `notebooks/03_ai_engineer_copilot_gradio.ipynb` | Combines FAISS RAG retrieval, live weather/clock/Wikipedia/DDGS context, chat history, and a Gradio `Blocks` UI. | Supports `Auto (RAG + Tools)`, `RAG Only`, and `Chat Only` modes with a shareable launch link. |

## Architecture Overview

```text
User Query (Gradio UI)
   │
   ├── Mode: RAG Only / Auto ──▶ FAISS Vectorstore (faiss_ai_kb/ + all-MiniLM-L6-v2)
   │
   ├── Mode: Auto (Tools) ─────▶ Open-Meteo Geocoding & Forecast API
   │                        ├──▶ Local Clock (datetime)
   │                        ├──▶ WikipediaAPIWrapper
   │                        └──▶ DDGS Web Search
   │
   └── Chat History + Context ─▶ ChatGoogleGenerativeAI (gemini-3.5-flash-lite)
```

## Tech Stack

* **LLM & Embeddings:** `langchain-google-genai` (`gemini-3.5-flash-lite`), `langchain-huggingface` / `sentence-transformers` (`all-MiniLM-L6-v2`)
* **Vector Store & Parsing:** `faiss-cpu`, `langchain-community`, `langchain-text-splitters`, `pypdf`
* **Tools & APIs:** `wikipedia`, `ddgs`, `requests` (Open-Meteo Geocoding & Forecast REST APIs)
* **Interface:** `gradio` (`gr.Blocks`, `gr.ChatInterface`, `gr.themes.Ocean`)

## Setup & Environment Variables

1. Clone the repository and install dependencies:

```bash
git clone [https://github.com/](https://github.com/)<your-username>/gemini-rag-agent-copilot.git
cd gemini-rag-agent-copilot
pip install -r requirements.txt
```

2. Configure your Gemini API key (do not hardcode keys in notebooks):

* **Colab:** Add `GOOGLE_API_KEY` under **Secrets** (key icon) in the left sidebar.
* **Local shell:**

```bash
export GOOGLE_API_KEY="your_gemini_api_key_here"
```

## Execution Order

1. Run **Module 1** first to generate `faiss_ai_kb/` (update the PDF path from `/content/drive/MyDrive/Colab Notebooks/researchppr.pdf` if running locally).
2. Run **Module 2** to verify individual `@tool` calls (`datetime_tool`, `weather_tool`, `wikipedia_tool`, `duckduckgo_search`, `summarizer_tool`).
3. Run **Module 3** to launch the Gradio copilot. If `faiss_ai_kb/` is absent, the app falls back to a small in-memory FAISS index.

## Known Caveats & Limitations

* **Hardcoded key cleanup:** Remove any literal fallback token in `userdata.get("GOOGLE_API_KEY")` `except` blocks before publishing.
* **Package deprecation:** `langchain-community` emits a deprecation warning in current LangChain releases; standalone packages can replace legacy wrappers over time.
* **Keyword tool routing:** Module 3 uses simple substring checks (such as `weather`, `mumbai`, `wadala`, `badlapur`, `time`, `wiki`, `news`) rather than native LLM tool-calling loops.
* **External PDF dependency:** Module 1 expects `researchppr.pdf` in Google Drive unless you point `pdf_path` to a local file.