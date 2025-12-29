# Product Analytics MCP and LangGraph Project

A comprehensive RAG (Retrieval-Augmented Generation) pipeline for processing marketing books and documents using Apache Airflow, Pinecone vector database, and LangGraph for intelligent query processing. Features a Crime Analysis Assistant built with Streamlit.

## 📋 Table of Contents

- [Architecture Overview](#architecture-overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Environment Setup](#environment-setup)
- [Step-by-Step Installation](#step-by-step-installation)
- [Running the Project](#running-the-project)
- [API Endpoints](#api-endpoints)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           User Interface                                 │
│                    (Streamlit Crime Analysis App)                        │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         FastAPI Backend (MCP Server)                     │
│                    Query Processing & Report Generation                  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
              ┌──────────┐   ┌──────────┐   ┌──────────────┐
              │ Pinecone │   │  OpenAI  │   │     S3       │
              │  Vector  │   │   API    │   │   Storage    │
              │    DB    │   │          │   │              │
              └──────────┘   └──────────┘   └──────────────┘
                                    ▲
                                    │
┌─────────────────────────────────────────────────────────────────────────┐
│                     Apache Airflow Pipeline                              │
│         PDF → Mistral OCR → Markdown → Chunks → Vectors → Pinecone     │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

- **Document Processing Pipeline**: Automated PDF processing with Mistral OCR
- **Vector Search**: Semantic search using Pinecone vector database
- **LangGraph Integration**: Intelligent query orchestration with LangGraph
- **MCP Server**: FastAPI-based Model Context Protocol server
- **Streamlit UI**: Interactive Crime Analysis Assistant interface
- **Multi-Model Support**: Integration with OpenAI, Anthropic, Groq, and Google AI
- **Apache Airflow**: Orchestrated data pipelines with monitoring

---

## 📦 Prerequisites

Before starting, ensure you have the following installed:

| Requirement | Version | Purpose |
|-------------|---------|---------|
| **Python** | 3.10+ | Core runtime |
| **Docker** | 20.10+ | Container runtime |
| **Docker Compose** | 2.0+ | Multi-container orchestration |
| **Git** | Latest | Version control |

### Required API Keys

You'll need accounts and API keys for:

- **OpenAI** - For embeddings and LLM (https://platform.openai.com)
- **Pinecone** - Vector database (https://www.pinecone.io)
- **Mistral AI** - PDF OCR processing (https://mistral.ai)
- **AWS** - S3 storage (https://aws.amazon.com)
- **SerpAPI** (optional) - Web search (https://serpapi.com)
- **Tavily** (optional) - AI search (https://tavily.com)

---

## 📁 Project Structure

```
product-analytics-mcp-and-langgraph-project/
├── docker-compose.yml          # Docker orchestration for Airflow
├── pyproject.toml              # Python project dependencies
├── requirements.txt            # Additional Python requirements
├── setup_pinecone.py           # Pinecone index setup script
├── streamlit_app.py            # Streamlit Crime Analysis UI
├── POC.ipynb                   # Proof of concept notebook
├── .env                        # Environment variables (create this)
│
├── Airflow/                    # Apache Airflow configuration
│   ├── Dockerfile              # Custom Airflow image
│   ├── requirements.txt        # Airflow-specific dependencies
│   ├── packages.txt            # System packages
│   ├── config/
│   │   └── book.json           # Book processing configuration
│   ├── dags/
│   │   ├── book_to_vector_pipeline.py  # Main processing DAG
│   │   ├── exampledag.py
│   │   ├── pineconetest.py
│   │   └── utils/
│   │       ├── chunking.py     # Text chunking utilities
│   │       ├── mistralparsing_userpdf.py
│   │       └── patching.py
│   └── tests/
│
├── Backend/
│   └── parsing_methods/
│       └── mistralparsing.py   # Mistral OCR integration
│
├── langGraph/
│   ├── __init__.py
│   └── pipeline.py             # LangGraph workflow definition
│
├── mcp/
│   ├── __init__.py
│   └── server.py               # FastAPI MCP server
│
├── agents/
│   └── __init__.py
│
├── clients/
│   └── __init__.py
│
└── source-books/               # Place PDF files here (create this)
```

---

## 🔐 Environment Setup

### Step 1: Create Environment File

Create a `.env` file in the project root:

```bash
# OpenAI Configuration
OPENAI_API_KEY=sk-your-openai-api-key

# Pinecone Configuration
PINECONE_API_KEY=your-pinecone-api-key
PINECONE_INDEX_NAME=healthcare-product-analytics

# Mistral AI Configuration
Mistral_API_KEY=your-mistral-api-key

# AWS Configuration
AWS_ACCESS_KEY_ID=your-aws-access-key
AWS_SECRET_ACCESS_KEY=your-aws-secret-key
AWS_DEFAULT_REGION=us-east-1

# Optional: Additional LLM Providers
ANTHROPIC_API_KEY=your-anthropic-key
GROQ_API_KEY=your-groq-key
GOOGLE_API_KEY=your-google-api-key

# Optional: Search APIs
SERPAPI_API_KEY=your-serpapi-key
TAVILY_API_KEY=your-tavily-key

# Airflow Configuration (for Docker)
AIRFLOW_UID=50000
```

---

## 🚀 Step-by-Step Installation

### Step 1: Clone the Repository

```powershell
git clone <repository-url>
cd product-analytics-mcp-and-langgraph-project
```

### Step 2: Create Python Virtual Environment

```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment (Windows)
.\venv\Scripts\Activate

# Activate virtual environment (Linux/Mac)
source venv/bin/activate
```

### Step 3: Install Python Dependencies

```powershell
# Install main dependencies using pip
pip install -r requirements.txt

# Or using Poetry (recommended)
pip install poetry
poetry install
```

### Step 4: Create Required Directories

```powershell
# Create source-books directory for PDF files
mkdir source-books

# Create Airflow directories
mkdir Airflow\logs
mkdir Airflow\plugins
```

### Step 5: Set Up Pinecone Index

```powershell
# Run the Pinecone setup script
python setup_pinecone.py
```

This will create a Pinecone index with:
- **Dimension**: 1536 (OpenAI ada-002 embeddings)
- **Metric**: Cosine similarity
- **Region**: AWS us-east-1

### Step 6: Configure Book Processing (Optional)

Edit `Airflow/config/book.json` to configure your document processing:

```json
{
  "AWS_CONN_ID": "aws_default",
  "S3_BUCKET": "your-s3-bucket-name",
  "S3_BASE_FOLDER": "book-content",
  "BOOK_NAME": "your-book.pdf",
  "BOOK_S3_PATH": "books/your-book.pdf",
  "BOOK_LOCAL_PATH": "/opt/airflow/source-books/your-book.pdf",
  "CHUNK_SIZE": 1000,
  "CHUNK_OVERLAP": 200,
  "BATCH_SIZE": 50,
  "MAX_WORKERS": 4,
  "EMBEDDING_DIMENSION": 1536,
  "PINECONE_INDEX_NAME": "healthcare-product-analytics"
}
```

---

## 🏃 Running the Project

### Option 1: Run with Docker Compose (Recommended for Airflow)

#### Start All Services

```powershell
# Build custom Airflow image and start all services
docker-compose up --build -d
```

#### Verify Services are Running

```powershell
# Check running containers
docker-compose ps
```

Expected running services:
- `airflow-webserver` - Port 8080
- `airflow-scheduler`
- `airflow-worker`
- `airflow-triggerer`
- `airflow-postgres`
- `airflow-redis`

#### Access Airflow UI

Open your browser and navigate to: **http://localhost:8080**

Default credentials:
- **Username**: `admin`
- **Password**: `admin`

### Option 2: Run Individual Components

#### Start MCP Server (FastAPI Backend)

```powershell
# Navigate to project root
cd product-analytics-mcp-and-langgraph-project

# Run the MCP server
python -m mcp.server
```

The MCP server will start on **http://localhost:8001**

#### Start Streamlit Application

```powershell
# In a new terminal, activate virtual environment
.\venv\Scripts\Activate

# Run Streamlit app
streamlit run streamlit_app.py
```

The Streamlit app will open in your browser at **http://localhost:8501**

---

## 🔄 Running the Data Pipeline

### Step 1: Add Your PDF Document

1. Place your PDF file in the `source-books/` directory
2. Update `Airflow/config/book.json` with your book details
3. Ensure the PDF is also uploaded to S3 if using S3 source

### Step 2: Trigger the Pipeline

#### Via Airflow UI:

1. Navigate to http://localhost:8080
2. Find the `book_to_vector_pipeline` DAG
3. Enable the DAG using the toggle
4. Click the "Trigger DAG" button (▶️)

#### Via Airflow CLI:

```powershell
docker exec airflow-scheduler airflow dags trigger book_to_vector_pipeline
```

### Step 3: Monitor Pipeline Progress

The pipeline consists of these stages:
1. **PDF Download**: Fetch PDF from S3 or local storage
2. **OCR Processing**: Convert PDF to Markdown using Mistral OCR
3. **Text Chunking**: Split text into semantic chunks
4. **Embedding Generation**: Create vector embeddings with OpenAI
5. **Pinecone Upload**: Store vectors in Pinecone database

Monitor progress in the Airflow UI under the "Graph" or "Grid" view.

---

## 📡 API Endpoints

### MCP Server (Port 8001)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/generate_summary` | POST | Generate summary from vector search |
| `/health` | GET | Health check endpoint |

#### Example Request

```bash
curl -X POST "http://localhost:8001/generate_summary" \
  -H "Content-Type: application/json" \
  -d '{"query": "What are the key marketing strategies?"}'
```

### Streamlit App (Port 8501)

The Streamlit application provides:
- Interactive query interface
- Region-based crime analysis
- Multiple AI model selection
- Report generation and download

---

## ⚙️ Configuration

### pyproject.toml Settings

The project uses Poetry for dependency management. Key configurations:

```toml
[project]
name = "rag-pipeline-airflow"
version = "0.1.0"
requires-python = ">=3.10,<4.0"

[tool.fastapi_url]
# Add your FastAPI URL here
```

### Docker Compose Environment

Key environment variables in `docker-compose.yml`:

| Variable | Description |
|----------|-------------|
| `AIRFLOW__CORE__EXECUTOR` | CeleryExecutor for distributed processing |
| `AIRFLOW__DATABASE__SQL_ALCHEMY_CONN` | PostgreSQL connection string |
| `AIRFLOW__CELERY__BROKER_URL` | Redis broker URL |

---

## 🛠️ Troubleshooting

### Common Issues

#### 1. Docker containers won't start

```powershell
# Check logs
docker-compose logs -f

# Reset and rebuild
docker-compose down -v
docker-compose up --build -d
```

#### 2. Pinecone connection errors

- Verify `PINECONE_API_KEY` is correct in `.env`
- Run `python setup_pinecone.py` to verify index exists
- Check Pinecone dashboard for index status

#### 3. Airflow DAG not visible

```powershell
# Check for syntax errors
docker exec airflow-scheduler python -c "import sys; sys.path.insert(0, '/opt/airflow/dags'); import book_to_vector_pipeline"

# Restart scheduler
docker-compose restart airflow-scheduler
```

#### 4. Memory issues with PDF processing

Increase Docker memory limits in Docker Desktop settings, or adjust `BATCH_SIZE` in `book.json`:

```json
{
  "BATCH_SIZE": 25,
  "MAX_WORKERS": 2
}
```

#### 5. Streamlit app can't connect to FastAPI

Ensure the MCP server is running and update `pyproject.toml`:

```toml
[fastapi_url]
fastapi_url = "http://localhost:8001"
```

### Useful Commands

```powershell
# View Airflow logs
docker-compose logs -f airflow-webserver

# Access Airflow CLI
docker exec -it airflow-scheduler airflow info

# Check worker status
docker exec -it airflow-worker celery -A airflow.executors.celery_executor inspect active

# Restart all services
docker-compose restart
```

---

## 📊 Monitoring & Logs

### Airflow Logs

Logs are stored in `Airflow/logs/` directory, organized by:
```
logs/
├── dag_id=book_to_vector_pipeline/
│   ├── run_id=manual__2025-01-01T00:00:00+00:00/
│   │   ├── task_id=download_pdf/
│   │   ├── task_id=process_ocr/
│   │   └── ...
```

### Processing Metrics

The pipeline tracks:
- Page processing times
- Chunk statistics
- Embedding generation rates
- Memory usage samples
- Error counts and recovery attempts

---

## 🧪 Testing

### Run DAG Tests

```powershell
# Run Airflow DAG tests
docker exec airflow-scheduler pytest /opt/airflow/dags/tests/
```

### Test Pinecone Connection

```powershell
python -c "
from pinecone import Pinecone
import os
from dotenv import load_dotenv
load_dotenv()
pc = Pinecone(api_key=os.getenv('PINECONE_API_KEY'))
print(pc.list_indexes().names())
"
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙏 Acknowledgments

- Apache Airflow community
- Pinecone for vector database
- Mistral AI for OCR capabilities
- LangChain and LangGraph teams
