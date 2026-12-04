# Sakina AI — Egyptian Arabic Mental Wellness AI Companion

An intelligent mental wellness companion powered by a **Retrieval-Augmented Generation (RAG)** backend designed to provide empathetic, culturally aware support in Egyptian Arabic with grounded source citations.

> 🎥 **[Watch Demo Video](https://drive.google.com/drive/folders/1ehV2zKH38_5BdXAjiDMmzIDPHK5Li08M)**
> 👨‍💻 **My Role:** RAG & AI Backend Engineer (`sakina-rag/`)

---

## ✨ Key Features

- **Knowledge Ingestion & Semantic Chunking:** Extracts text, page numbers, and document names from trusted psychological PDFs (`knowledge/pdfs/`), tagging chunks across mental wellness topics (*Anxiety, Depression, Stress, OCD, PTSD, Panic Attacks, Sleep Problems, Self Esteem, Grief, Social Anxiety*).
- **Multilingual Vector Retrieval:** Generates normalized dense embeddings using Hugging Face (`sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`) via LangChain and persists them in **ChromaDB** for semantic search.
- **Grounded Egyptian Arabic Generation:** Combines retrieved context with an Egyptian Arabic psychological companion prompt via **OpenRouter / Gemini API** and returns source citations (`source`, `page`, `topic`).
- **REST API & Web Interface:** FastAPI backend exposing `POST /chat` (with Swagger `/docs` & ReDoc `/redoc`) paired with a React + TypeScript + Vite frontend.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **RAG & AI Backend** | Python, FastAPI, LangChain, ChromaDB, Hugging Face (`sentence-transformers`), OpenRouter API, Gemini API, PyPDF |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS, Three.js |
| **Deployment** | Render (`render.yaml`), Uvicorn |

---

## 📁 Project Structure

```text
Sakina-AI/
├── sakina-rag/                 # RAG & AI Backend Service (FastAPI)
│   ├── app/
│   │   ├── main.py             # FastAPI entry point & CORS setup
│   │   ├── config.py           # Environment & model configuration
│   │   ├── api/chat.py         # POST /chat RAG endpoint
│   │   ├── ingestion/          # PDF loader, semantic chunker, ingest script
│   │   ├── embeddings/         # HuggingFace multilingual embedder
│   │   ├── vectorstore/        # Persistent ChromaDB store & retriever
│   │   ├── llm/                # OpenRouter LLM client
│   │   └── prompts/            # Egyptian Arabic companion prompt
│   ├── knowledge/pdfs/         # Trusted psychological knowledge base PDFs
│   ├── .env.example
│   └── requirements.txt
├── src/                        # React + TypeScript + Vite Frontend
├── public/
├── package.json
└── render.yaml
```

---

## 🚀 Quick Start

### 1. Run the RAG Backend (`sakina-rag`)

```bash
cd sakina-rag
python -m venv venv
# Windows: venv\Scripts\activate | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
```

Configure `sakina-rag/.env` (based on `sakina-rag/.env.example`):

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
CHROMA_DB_DIR=./chroma_db
```

Ingest the PDF knowledge base and start the API server:

```bash
python app/ingestion/ingest.py
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Interactive API docs will be available at `http://localhost:8000/docs`.

### 2. Run the Frontend

```bash
npm install
npm run dev
```

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).