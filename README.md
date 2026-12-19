<div align="center">

  <h1>🤖 Gemini RAG Agent Copilot</h1>

  <p>
    <strong>A Modular Three-Part AI Engineering Workflow Combining FAISS RAG, LangChain Tools, and a Gradio Copilot</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/LangChain-Tools-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
    <img src="https://img.shields.io/badge/FAISS-Vector%20Search-009688?style=for-the-badge" alt="FAISS" />
    <img src="https://img.shields.io/badge/Gradio-UI-FF7C00?style=for-the-badge&logo=gradio&logoColor=white" alt="Gradio" />
    <img src="https://img.shields.io/badge/Gemini-API-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
  </p>

</div>

---

## 📌 Project Overview

**Gemini RAG Agent Copilot** is a practical, three-module AI engineering project built in Google Colab that connects **semantic retrieval (FAISS)**, **reusable LangChain `@tool` wrappers**, and an **interactive Gradio chat interface**.

Designed for portfolio review and reproducible experimentation, the project walks through local document chunking, dense embeddings, tool-assisted lookups, and multi-mode conversational routing.

---

## 🎯 Modules & Pipeline Architecture

### 1. 🔎 Semantic Search & FAISS RAG
- **Document Ingestion:** Splits sample notes and PDF pages (`researchppr.pdf`) into manageable chunks using LangChain text splitters.
- **Dense Embeddings:** Generates vector representations with `all-MiniLM-L6-v2` and verifies cosine similarity.
- **Persistent Index:** Saves the FAISS knowledge base to `faiss_ai_kb/` (354 total chunks in the Colab run: 4 sample docs + 70 PDF chunks).

### 2. 🧩 LangChain Agent Tools
- **Knowledge & Web Retrieval:** Wraps Wikipedia (`WikipediaAPIWrapper`) and DuckDuckGo (`ddgs`) lookups as `@tool` functions.
- **Utility & Context Tools:** Adds local clock/date checks, LLM bullet summarization, and Open-Meteo geocoding + forecast queries.
- **Model Invocation:** Calls `gemini-3.5-flash-lite` via `langchain-google-genai` for grounded responses.

### 3. 💬 Gradio Copilot Interface
- **Interactive UI:** Built with `gradio` (`gr.Blocks`, `gr.ChatInterface`, `gr.themes.Ocean`) and supports a shareable launch link.
- **Execution Modes:** Switches between `Auto (RAG + Tools)`, `RAG Only`, and `Chat Only` with session chat history.
- **Graceful Fallback:** Spins up a small in-memory FAISS index if `faiss_ai_kb/` has not been generated yet.

### 🔄 Data Flow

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

---

## 📊 Module Breakdown

| Module | Notebook | Core Focus | Output / Behavior |
| :--- | :--- | :--- | :--- |
| **Module 1** | `notebooks/01_semantic_search_faiss_rag.ipynb` | Chunking, embeddings, similarity checks, FAISS persistence | Writes index to `faiss_ai_kb/` |
| **Module 2** | `notebooks/02_agent_tools_langchain.ipynb` | `@tool` definitions for time, weather, Wikipedia, DDGS, summary | Tool-backed lookups with Gemini |
| **Module 3** | `notebooks/03_ai_engineer_copilot_gradio.ipynb` | RAG retrieval, live context, history, Gradio `Blocks` UI | Multi-mode chat copilot |

### 💡 Key Takeaways
- **Modular Separation:** Keeping indexing, tool definitions, and UI routing in separate notebooks makes debugging and reuse straightforward.
- **Zero-Key-Leak Hygiene:** Reading `GOOGLE_API_KEY` from environment variables or Colab Secrets keeps credentials out of version control.

---

## 🛠️ Tech Stack

- **LLM & Integration:** `langchain-google-genai` (`gemini-3.5-flash-lite`), `langchain`, `langchain-core`, `langchain-community`
- **Embeddings & Vector Store:** `faiss-cpu`, `langchain-huggingface`, `sentence-transformers` (`all-MiniLM-L6-v2`)
- **Parsing & Analytics:** `pypdf`, `scikit-learn`, `pandas`, `langchain-text-splitters`
- **External Tools & APIs:** `wikipedia`, `ddgs`, `requests` (Open-Meteo REST APIs)
- **Interface & Runtime:** `gradio`, Google Colab

---

## 📂 Repository Structure

```text
gemini-rag-agent-copilot/
├── README.md
├── .gitignore
├──  LICENSE
├── requirements.txt
├── notebooks/
│   ├── 1_semantic_search_faiss_rag.ipynb
│   ├── 2_agent_tools_langchain.ipynb
│   └── 3_ai_engineer_copilot_gradio.ipynb
├── data/
│   └── researchppr.pdf          # Place researchppr.pdf here if licensed to share
```

---

## 🚀 Quick Start Guide

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/gemini-rag-agent-copilot.git
   cd gemini-rag-agent-copilot
   ```

2. **Set up a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure your API key:**
   ```bash
   export GOOGLE_API_KEY="your_gemini_api_key_here"
   ```

5. **Run in order:**
   - Execute **Module 1** to build `faiss_ai_kb/` (update `pdf_path` from Google Drive if using a local file).
   - Execute **Module 2** to test individual `@tool` calls.
   - Execute **Module 3** to launch the Gradio copilot.

---

## 🔮 Future Enhancements

- **Native Tool Calling:** Replace substring/keyword routing in Module 3 with structured LLM tool-calling loops.
- **Dependency Modernization
