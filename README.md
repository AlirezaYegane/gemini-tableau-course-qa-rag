# Tableau Course Q&A — RAG Chatbot with Gemini

> A retrieval-augmented generation pipeline that answers student questions about a Tableau course, grounded entirely in the actual lecture transcript.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-Framework-1C3C3C?logo=langchain&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-API-4285F4?logo=google&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20Store-FF6F61)

---

## Overview

This project builds a Q&A chatbot that can answer real student questions about an *Introduction to Tableau* course — using only the instructor's own words from the lecture transcript. The system retrieves relevant passages from the transcript, then generates a grounded answer with Gemini. No hallucination, no guessing.

The full pipeline runs inside a single Jupyter notebook:

```
PDF transcript → structural split → token split → (optional LLM cleanup)
    → embed with Gemini → persist in ChromaDB
    → retrieve relevant chunks → generate grounded answer
```

---

## Why This Project

Online course platforms generate thousands of student questions. Most of these have answers already embedded somewhere in the lecture material — students just can't find them. A RAG chatbot that retrieves directly from the transcript can resolve common questions instantly, without requiring human TA intervention.

This project is a working prototype of that idea, built end to end.

---

## Key Features

- **Structural chunking** — splits the transcript by lecture headers, not arbitrary page breaks, so each chunk maps to a real topic boundary
- **Two-stage splitting** — header-based split first, then token-level split with overlap for embedding quality
- **Optional transcript cleanup** — LLM-powered formatting pass (toggleable) to fix auto-caption noise before indexing
- **Gemini embeddings** — 3072-dimensional vectors from `gemini-embedding-2-preview` for high-resolution semantic search
- **Persistent vector store** — ChromaDB with timestamped directories, so runs are isolated and reproducible
- **Multi-step chain** — question optimization → retrieval → context formatting → answer generation, all composable via LangChain
- **Hallucination guardrails** — system prompt constrains answers to transcript content; the model flags insufficient evidence explicitly
- **API resilience** — exponential backoff with jitter for handling Gemini rate limits

---

## Project Structure

```
gemini-tableau-course-qa-rag/
├── notebooks/
│   └── 01_tableau_qa_chatbot_gemini.ipynb   # Full RAG pipeline
├── data/
│   └── Introduction_to_Tableau.pdf          # Course transcript (source)
├── chroma_db*/                              # Persisted vector stores (generated)
├── .env.example                             # API key template
├── .gitignore
└── README.md
```

---

## Methodology

### 1. Data Loading
The course transcript PDF (49 pages) is loaded with `PyPDFLoader` and concatenated into a single document string.

### 2. Document Chunking
A two-stage chunking strategy:
- **Structural split** — `MarkdownHeaderTextSplitter` splits on `#` (section) and `##` (lecture) headers, producing 25 semantically coherent chunks
- **Token split** — `TokenTextSplitter` further breaks long chunks into ~500-token pieces with 50-token overlap, yielding 44 final chunks

### 3. Transcript Cleanup (Optional)
A Gemini-powered chain cleans raw caption text — fixing formatting, punctuation, and line breaks — while preserving the original meaning. This step is behind a feature flag for easy A/B comparison.

### 4. Embedding & Indexing
Each chunk is embedded with `gemini-embedding-2-preview` (3072-dim vectors) and stored in a persistent ChromaDB collection alongside its metadata (section title, lecture title).

### 5. Retrieval
Given a question, the system embeds the query, retrieves the top-*k* most similar chunks from ChromaDB, and formats them with metadata for the LLM.

### 6. Answer Generation
A multi-step LangChain chain:
1. Optimizes the raw student question into a retrieval-friendly query
2. Retrieves relevant transcript chunks
3. Formats context with metadata boundaries
4. Generates a grounded answer via Gemini with strict context-only instructions

---

## Getting Started

### Prerequisites

- Python 3.10+
- A [Google Gemini API key](https://aistudio.google.com/apikey)

### Installation

```bash
git clone https://github.com/[your-username]/gemini-tableau-course-qa-rag.git
cd gemini-tableau-course-qa-rag
```

```bash
python -m venv .venv
source .venv/bin/activate   # Linux/Mac
.venv\Scripts\activate      # Windows
```

```bash
pip install python-dotenv langchain-community langchain-text-splitters \
    langchain-google-genai langchain-chroma langchain-core chromadb pypdf tiktoken
```

### Configuration

Copy the example environment file and add your Gemini API key:

```bash
cp .env.example .env
```

```env
GOOGLE_API_KEY="your_gemini_api_key_here"
```

### Running the Notebook

```bash
jupyter notebook notebooks/01_tableau_qa_chatbot_gemini.ipynb
```

Run cells sequentially. The pipeline will:
1. Load and chunk the course transcript
2. Embed and index chunks in ChromaDB
3. Demonstrate retrieval and answer generation with a sample question

---

## Results

The system correctly retrieves relevant lecture content and generates grounded answers. For example, when asked *"Why are we using SUM here?"* about the GM% calculation, the chatbot:

- Retrieves the exact passage from the *"Adding a Custom Calculation"* lecture
- Explains that SUM is needed to divide total figures for each month
- Stays within transcript evidence — no fabricated details

---

## Limitations

- **Single-document scope** — currently covers one course transcript; scaling to multiple courses would need a more involved indexing strategy
- **No conversation memory** — each question is answered in isolation; multi-turn context would improve follow-up handling
- **Transcript quality** — the PDF source is auto-generated captions, so some passages are garbled; the optional cleanup step helps but isn't perfect

## Future Improvements

- Add a Streamlit or Gradio frontend for interactive Q&A
- Evaluate retrieval quality systematically with a labeled question set
- Experiment with re-ranking retrieved chunks before generation
- Support multi-course indexing with per-course collection isolation

---

## Built With

| Component | Technology |
|-----------|-----------|
| LLM | Google Gemini 2.5 Flash |
| Embeddings | Gemini Embedding 2 Preview |
| Framework | LangChain |
| Vector Store | ChromaDB |
| Language | Python 3.13 |
