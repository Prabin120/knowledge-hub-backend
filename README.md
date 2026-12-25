# Knowledge Hub Backend

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![FastAPI](https://img.shields.io/badge/FastAPI-1.0.0-009688?style=flat-square&logo=fastapi)](main.py)
[![ChromaDB](https://img.shields.io/badge/Vector%20DB-ChromaDB-orange?style=flat-square)](routes/chroma_routes.py)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)](setup/mongo.py)
[![Topmate](https://img.shields.io/badge/Book%201%3A1-Topmate-FF5E5B?style=flat-square)](https://topmate.io/prabin_sharma10)

A **FastAPI backend combining MongoDB, LangChain, and ChromaDB** for RAG knowledge-base ingestion, vector storage, and retrieval.

## Architecture

```text
├── main.py                      # FastAPI app, lifespan (MongoDB), CORS, static /images
├── routes/chroma_routes.py      # /api/v1/upload-data router
├── controllers/chroma_controller.py
├── ai/                          # Query & LLM configuration (query_data.py, save_config.py)
├── models/schemas.py            # Pydantic request/response schemas
├── setup/                       # MongoDB & ChromaDB initializers
└── utils/                       # Chroma, MongoDB & image saving utilities
```

## API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Welcome message & links to `/docs` and `/health` |
| `GET` | `/health` | API & MongoDB connection health check |
| `POST` | `/api/v1/upload-data` | Ingest records into ChromaDB (`controllers/chroma_controller.py`) |
| `GET` | `/docs` | Interactive Swagger UI |

## Quickstart

1. Install dependencies (Python 3.10+):
   ```bash
   uv sync
   # or
   pip install -r requirements.txt
   ```
2. Configure your MongoDB / LLM environment variables in a local `.env` file (do not commit it).
3. Start the server:
   ```bash
   uvicorn main:app --reload
   ```
4. Open [http://localhost:8000/docs](http://localhost:8000/docs) to inspect and test endpoints.

## Need help building production RAG pipelines or passing Claude Certified Architect?

- **Claude Certified Architect Exam Prep (1:1 & Notes):** [Book on Topmate](https://topmate.io/prabin_sharma10/2481091)
- **Architecture Reviews & Custom AI Agents:** [Book a 1:1 call](https://topmate.io/prabin_sharma10)
- **Portfolio & Case Studies:** [prabin-sharma-portfolio.vercel.app](https://prabin-sharma-portfolio.vercel.app/)

## License

[MIT](LICENSE) © 2026 Prabin Sharma
