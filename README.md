ApplyWise – AI Resume Analyzer and Job Matcher
ApplyWise is an AI-powered career assistance platform that helps job seekers analyze their resumes, identify skill gaps, discover relevant job opportunities, and receive personalized career guidance.

Built using React, FastAPI, PostgreSQL, pgvector, and GPT-OSS-120B via the Groq API, ApplyWise combines large language models with semantic search to deliver personalized recommendations.
Features
- ATS Readiness Analysis: Evaluates resume readiness, identifies skill gaps against a job description, and provides section-level feedback.
- AI Resume Coach: Provides personalized resume and career guidance grounded in the user's resume and optional job description using GPT-OSS-120B.
- Semantic Job Matching: Retrieves relevant jobs using MiniLM embeddings, cosine similarity, and pgvector with HNSW indexing.
- Resume Match: Analyzes a resume with an optional job description.
- Perfect Fit: Recommends relevant job opportunities based on the user's resume.
- Job Aggregation: Collects jobs from four APIs, deduplicates listings, and refreshes the job cache on a schedule.
- Analysis History: Allows users to revisit previous resume analyses.
- Secure Authentication: Uses JWT-based authentication and bcrypt password hashing.
- Testing: Includes mocked unit tests for core application logic.
Technology Stack
Layer	Technologies
Frontend	React, Vite, React Router
Backend	Python, FastAPI, SQLAlchemy
Database	PostgreSQL
Vector Search	pgvector, HNSW, cosine similarity
Embeddings	MiniLM
Generative AI	Groq API, GPT-OSS-120B
Authentication	JWT, bcrypt


System Architecture
```mermaid
flowchart TD
    A[React Frontend] --> B[FastAPI Backend]
    B --> C[Authentication and Resume Analysis]
    B --> D[AI Resume Coach]
    D --> E[Groq API - GPT-OSS-120B]
    B --> F[Semantic Job Matching]
    F --> G[MiniLM Embeddings]
    G --> H[PostgreSQL and pgvector]
    C --> H
    I[Four Job APIs] --> J[Deduplication and Scheduled Cache Refresh]
    J --> H
```
How It Works
1. The user registers or signs in and uploads a resume.
2. ApplyWise analyzes the resume and provides ATS-readiness feedback and skill-gap insights when a job description is supplied.
3. The resume coach uses resume context and an optional job description to generate personalized guidance through Groq.
4. MiniLM converts relevant text into vector embeddings.
5. pgvector retrieves semantically similar job listings using cosine similarity and HNSW indexing.
6. The application displays recommendations and allows users to revisit previous analyses.
Getting Started
Prerequisites
- Python 3.11
- Node.js and npm
- PostgreSQL with pgvector installed
- Groq API key
- Credentials for the configured job APIs
Backend Setup (Windows PowerShell)
From the project root:
cd backend
python -m venv .venv311
.\.venv311\Scripts\Activate.ps1
pip install -r requirements.txt
Configure the backend environment variables using the project's existing configuration. Supply the database connection details, JWT secret, Groq API key, and job API credentials. Never commit secrets to GitHub.

Enable the vector extension in the application database:
CREATE EXTENSION IF NOT EXISTS vector;
Initialize the database using the project's existing schema setup or migrations, then start the backend:
uvicorn main:app --reload
API documentation: http://127.0.0.1:8000/docs
Frontend Setup
In a separate terminal, from the project root:
cd frontend
npm install
npm run dev
Open the local URL displayed by Vite.
AI Model Configuration
The resume coach uses GPT-OSS-120B through the Groq API. The model is configured in backend/core/ai_chat.py:
MODEL = "openai/gpt-oss-120b"
The previous Llama 3.3 model was replaced after the API returned a model_not_found error. Model availability depends on Groq account access. See the Groq supported models documentation.

The generative model is separate from the MiniLM embedding model used for semantic job retrieval.
Key Technical Concepts
- Large language model integration and context-grounded generation
- Semantic search and vector embeddings
- HNSW approximate nearest-neighbor indexing
- REST API development
- JWT authentication and password hashing
- Job aggregation, deduplication, and scheduled caching
- Mock-based unit testing
Author
Hasmi Roohy

LinkedIn