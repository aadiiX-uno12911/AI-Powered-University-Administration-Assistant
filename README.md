# AI-Powered University Administration Assistant

A Retrieval-Augmented Generation (RAG) application that helps students and university users find academic and administrative information from approved PDF documents. It retrieves relevant document passages, generates contextual answers with Google Gemini, and displays ranked source references so users can check the supporting material.

Developed as a collaborative MCA academic project at J.C. Bose University of Science & Technology, YMCA, Faridabad.

## Problem statement

Information about courses, syllabi, rules, notices and administrative procedures is often distributed across multiple documents. Searching manually can be time-consuming. This project demonstrates a central, document-based assistant that can be updated without retraining a language model.

## Key features

- Natural-language chat interface built with Streamlit.
- PDF ingestion, text extraction and cross-page chunking with page metadata.
- Local sentence embeddings and persistent ChromaDB vector storage.
- Hybrid retrieval combining vector similarity and heuristic keyword, phrase and filename scoring.
- Neighbour-chunk expansion to preserve context across consecutive document pages.
- Gemini-powered answer generation using retrieved passages.
- Ranked document and page references for verification.
- Admin portal for uploading, replacing, deleting and indexing PDFs, monitoring the knowledge base, and clearing the database with confirmation.
- Chat history display and a clear-conversation action.

## Technology stack

| Component | Technology |
| --- | --- |
| Language | Python (3.12 used during development) |
| User interface | Streamlit |
| RAG framework | LangChain |
| Vector database | ChromaDB, LangChain-Chroma |
| Embeddings | ChromaDB default local embedding function |
| Language model | Google Gemini via LangChain Google GenAI |
| PDF processing | PyPDFLoader, pypdf |
| Text splitting | RecursiveCharacterTextSplitter |
| Configuration | python-dotenv, Streamlit secrets |

## System architecture

```mermaid
flowchart TD
    A[Administrator] --> B[Admin portal]
    B --> C[Approved PDF documents]
    C --> D[PDF text extraction and page mapping]
    D --> E[Overlapping text chunks]
    E --> F[Local embeddings]
    F --> G[(Persistent ChromaDB)]
    H[University user] --> I[Streamlit chat]
    I --> J[Query embedding]
    J --> G
    G --> K[Candidate retrieval]
    K --> L[Hybrid reranking]
    L --> M[Neighbour-chunk expansion]
    M --> N[Context and question]
    N --> O[Google Gemini]
    O --> P[Answer]
    L --> Q[Ranked sources]
    P --> I
    Q --> I
```

### How the RAG pipeline works

**Document ingestion**

1. An administrator uploads a text-based PDF.
2. The application extracts page text, joins it into a continuous stream, and records page boundaries.
3. Text is split into 1,200-character chunks with a 300-character overlap.
4. The local embedding function converts each chunk into a vector.
5. ChromaDB stores embeddings, text, document names, chunk identifiers and page labels on disk.

**Question answering**

1. A user submits a natural-language question.
2. The vector store retrieves up to 25 similarity candidates.
3. The application applies heuristic reranking using keywords, phrase matches and document-name affinity, and selects the top five by default.
4. It expands the selected matches with neighbouring chunks to capture multi-page context.
5. Gemini receives the question and assembled document context and generates an answer.
6. The chat displays the answer and ranked document/page references.

## Project structure

```text
AI-Powered-University-Administration-Assistant/
├── app.py                     # Streamlit application entry point
├── core/
│   ├── __init__.py
│   ├── config.py              # Configuration, embeddings and model setup
│   ├── qa_engine.py           # Retrieval, reranking and answer generation
│   └── vectorstore.py         # PDF ingestion and ChromaDB management
├── views/
│   ├── __init__.py
│   ├── admin_view.py          # Login and document management
│   └── user_view.py           # Chat and ranked references
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

The application creates the local `documents/` and `chroma_db/` directories at runtime. Uploaded PDFs, the generated vector database and private credentials are intentionally excluded from Git.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/aadiiX-uno12911/AI-Powered-University-Administration-Assistant.git
cd AI-Powered-University-Administration-Assistant
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

- Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
- macOS/Linux: `source .venv/bin/activate`

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy `.env.example` to `.env` and fill in your own values.

```dotenv
GOOGLE_GEMINI_API_KEY=YOUR_GEMINI_API_KEY
ADMIN_USERNAME=YOUR_ADMIN_USERNAME
ADMIN_PASSWORD=YOUR_STRONG_UNIQUE_PASSWORD
```

The code also accepts `GOOGLE_API_KEY` or equivalent Streamlit secrets. Set the model to an available Gemini model using the optional `GEMINI_MODEL_NAME` environment variable if the default model is not available for your API account.

Never commit your real `.env` or `.streamlit/secrets.toml`. Admin access is disabled until you configure both credentials. Initial dependency installation, the first local embedding model download, and Gemini answer generation require internet access.

### 5. Run the application

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit (typically `http://localhost:8501`).

1. Select **Admin** in the top-right corner and log in with your configured credentials.
2. Upload approved text-based PDF documents, then select **Process & Index**.
3. Return to the chat page and ask a question, for example: "What are the units in the Web Technologies syllabus?"
4. Expand **Sources (Ranked by Best Match)** to inspect the document references.

## Results and testing

The academic project report describes manual tests of syllabus questions, out-of-scope questions, conversation clearing, invalid admin login, dashboard metrics, PDF indexing, document management and reset confirmation. These are reported development observations, not a formal accuracy benchmark.

## Limitations and future work

- Text-based PDFs only; scanned/image-only PDFs require OCR.
- Chat history is displayed but is not passed to the answer-generation model for follow-up questions.
- Answers depend on source-document quality and Gemini availability; relevant-looking retrieval does not guarantee a correct response or source attribution.
- A single admin account and basic session authentication are suitable for a local prototype, not production security.
- Retrieved document excerpts are sent to the external language model, so use only documents approved for that purpose.
- Planned enhancements include OCR, multilingual support, stronger retrieval and evaluation, conversation memory, role-based access, clickable source-page links and additional university document sources.

## Demo

This repository provides the source code and local setup instructions. No hosted live demo has been configured.

## Acknowledgements

This is a collaborative university academic project. The original project source referenced in the report is [mca_project](https://github.com/Rohiitkumaar/mca_project). The project uses Streamlit, LangChain, ChromaDB and Google Gemini. It is not an official university service.
