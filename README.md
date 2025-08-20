<div align="center">
  <h1 align="center">📄 RAG Chat over PDF</h1>
  <p align="center">
    An AI-powered application that lets you <b>chat with your PDFs</b> using Retrieval-Augmented Generation (RAG).  
    Upload documents, ask questions, and get accurate, context-aware answers in real time.
  </p>
  <br/>
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/LangChain-1DA1F2?style=for-the-badge&logoColor=white" alt="LangChain"/>
  <img src="https://img.shields.io/badge/Qdrant-FF6F00?style=for-the-badge&logo=qdrant&logoColor=white" alt="Qdrant"/>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License"/>
</div>

---

## 📋 Table of Contents

- [🌟 Features](#features)
- [⚙️ Tech Stack](#tech-stack)
- [🚀 Getting Started](#getting-started)
- [📚 Project Structure](#project-structure)
- [🔄 Workflow](#workflow)
- [🐳 Docker Setup](#docker-setup)
- [🗺️ Roadmap](#roadmap)
- [🤝 Contributing](#contributing)
- [📄 License](#license)

---

<a name="features"></a>

## 🌟 Features

- 📂 **PDF Uploads** – Supports single and multi-document ingestion
- 🔍 **Semantic Search** – Vector-based retrieval powered by Qdrant
- 💬 **Chat Interface** – Ask natural language questions and get grounded responses
- 🧠 **RAG Pipeline** – Combines retrieval with generative AI for accurate answers
- ⚡ **Fast & Scalable** – Optimized with FastAPI and Dockerized for deployment
- 🔒 **Private & Secure** – Your documents are stored locally or in your own containerized DB

---

<a name="tech-stack"></a>

## ⚙️ Tech Stack

- **Backend Framework**: Python
- **Vector Database**: Qdrant (Dockerized)
- **AI Orchestration**: LangChain
- **Embedding & LLMs**: OpenAI API (configurable)
- **Deployment**: Docker + docker-compose
- **Frontend (optional extension)**: Can be integrated with Streamlit / React

---

<a name="getting-started"></a>

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Docker & Docker Compose
- OpenAI API key (or another LLM provider)

### Clone the Repository

```bash
git clone https://github.com/rahulkpr2510/pdf-chat-rag.git
cd pdf-chat-rag
```

### Create Virtual Environment & Install Deps

```
python -m venv venv
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows

pip install -r requirements.txt
```

### Configure Environment

Create a .env file:

```
OPENAI_API_KEY=your_api_key
QDRANT_URL=http://localhost:6333
```

### Project Structure

├── chat.py # Chat logic (retrieval + response generation)
├── main.py # FastAPI entrypoint
├── docker-compose.yml # Qdrant vector DB setup
├── requirements.txt # Python dependencies
└── README.md # Documentation

### Workflow

    1.	User uploads a PDF
    2.	Document is split into chunks → embeddings generated via OpenAI
    3.	Embeddings stored in Qdrant
    4.	Query asked in chat → converted to embedding → top matches retrieved
    5.	RAG pipeline → Combine retrieved chunks + query → LLM generates grounded response

### Docker Setup

1. **Start Qdrant Vector DB**

```
docker-compose up -d
```

This will spin up Qdrant at http://localhost:6333.

2. Run API Server

```
uvicorn main:app --reload
```

Visit API docs at: http://127.0.0.1:8000/docs

---

### 🗺️ Roadmap

    •	Multi-PDF querying & cross-references
    •	Frontend integration (Streamlit/Next.js)
    •	Advanced query types: summaries, comparisons, highlights
    •	Role-based access & authentication
    •	Cloud deployment on AWS/GCP

## 🤝 Contributing

Contributions are welcome! Please: 1. Fork the repo 2. Create a feature branch 3. Commit changes 4. Open a Pull Request 🚀

## 📄 License

This project is licensed under the MIT License.

<div align="center">
⚡ Built with ❤️ using  <b>LangChain</b>, and <b>Qdrant</b>.
</div>
