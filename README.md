# AI Agent PDF Reader & Chat Assistant

An AI-powered document intelligence application that allows users to upload PDF documents, interact with their content, and get context-aware answers through natural-language conversations.

Built with **FastAPI, Retrieval-Augmented Generation (RAG), Ollama, Qdrant, and PostgreSQL**, the application combines document processing, semantic search, and large language models to make information extraction and document understanding easier.

## Key Features

- **PDF Upload & Processing:** Upload and process PDF documents for information extraction.
- **AI-Powered Chat:** Ask natural-language questions about uploaded documents.
- **Retrieval-Augmented Generation (RAG):** Retrieve relevant document context to generate more relevant answers.
- **Semantic Search:** Use vector-based retrieval through Qdrant.
- **Multimodal PDF Processing:** Support document extraction workflows involving text, tables, images, and OCR.
- **Table & Chart Extraction:** Dedicated processing modules for extracting structured information from documents.
- **Conversation Management:** Store and manage chat history.
- **Authentication & Authorization:** Secure API access with authentication functionality.
- **Database Integration:** PostgreSQL for persistent application data.
- **Containerized Deployment:** Docker and Docker Compose support for running the application and its services.

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, FastAPI |
| AI / LLM | Ollama, Qwen |
| RAG & Retrieval | LangChain, Qdrant |
| Embeddings | BGE-M3, Sentence Transformers |
| Database | PostgreSQL, SQLAlchemy |
| PDF Processing | PyMuPDF, PyPDF, Docling, PDFPlumber |
| OCR & Vision | PaddleOCR, Tesseract, OpenCV |
| Caching | Redis |
| Migrations | Alembic |
| Testing | Pytest |
| Deployment | Docker, Docker Compose |

## System Architecture

The application follows a document-processing and retrieval-based workflow:

1. **Document Upload:** The user uploads a PDF through the application API.
2. **Document Processing:** The PDF processing pipeline extracts text and relevant document structures.
3. **Chunking & Embeddings:** Extracted content is divided into smaller chunks and converted into vector embeddings.
4. **Vector Storage:** Embeddings are stored in Qdrant for semantic retrieval.
5. **User Query:** The user asks a question about the uploaded document.
6. **Context Retrieval:** The RAG pipeline retrieves relevant document chunks.
7. **AI Response:** The retrieved context is passed to the language model through Ollama to generate a response.
8. **Conversation Storage:** Relevant application and conversation data is persisted in PostgreSQL.

## Project Structure

```text
AI-Agent-PDF-Reader-Chat-Assistant/
│
├── app/
│   ├── ai/             # AI, RAG, LLM and PDF processing
│   ├── api/            # API routes and endpoints
│   ├── core/           # Configuration and security
│   ├── db/             # Database configuration
│   ├── models/         # Database models
│   ├── repositories/   # Data access layer
│   ├── schemas/        # Pydantic schemas
│   ├── services/       # Application business logic
│   └── utils/          # Utility functions
│
├── alembic/            # Database migrations
├── docs/               # Architecture documentation
├── loadtest/           # Load testing
├── scripts/            # Backup and restore scripts
├── static/uploads/     # Uploaded document storage
├── tests/              # Automated tests
│
├── docker-compose.yml
├── docker-compose.gpu.yml
├── Dockerfile
├── requirements.txt
├── pyproject.toml
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.11+
- Docker Desktop
- Docker Compose
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/saurabhrana7699/AI-Agent-PDF-Reader-Chat-Assistant.git

cd AI-Agent-PDF-Reader-Chat-Assistant
```

### 2. Configure Environment Variables

Create a `.env` file in the project root and configure the required application settings.

Refer to the project configuration and deployment documentation for the complete list of environment variables.

**Important:** Use your own secure credentials and never commit secrets or production environment files to GitHub.

### 3. Start the Application

Build and start the services using Docker Compose:

```bash
docker compose up --build -d
```

### 4. Download the Required Ollama Models

Pull the models configured by the application:

```bash
docker compose exec ollama ollama pull qwen3:8b
```

```bash
docker compose exec ollama ollama pull bge-m3
```

### 5. Access the API

Once the services are running:

- **API Base URL:** `http://localhost:8000`
- **Interactive API Documentation:** `http://localhost:8000/docs`
- **Health Check:** `http://localhost:8000/health/`

## Running Tests

Run the automated test suite with:

```bash
pytest
```

## Deployment

The project includes Docker-based deployment configuration:

- `Dockerfile` – Builds the FastAPI application image.
- `docker-compose.yml` – Configures the application and supporting services.
- `docker-compose.gpu.yml` – Provides optional GPU-oriented deployment configuration.

Refer to [DEPLOYMENT.md](DEPLOYMENT.md) for additional deployment details.

## Future Improvements

- Enhance document retrieval accuracy.
- Improve response quality and citation handling.
- Extend support for additional document formats.
- Optimize processing performance for large documents.
- Improve monitoring and application observability.

## Author

**Saurabh Rana**

GitHub: [@saurabhrana7699](https://github.com/saurabhrana7699)

---

If you find this project useful, consider giving the repository a ⭐.
