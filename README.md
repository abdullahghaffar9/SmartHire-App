# SmartHire

SmartHire is a full-stack AI resume-analysis application that compares a candidate's PDF resume with a job description and produces a structured assessment. It extracts resume text, identifies strengths and skill gaps, generates a candidate summary, and drafts a recruiter-facing email.

## Core Features

- Drag-and-drop PDF resume upload
- Job-description text analysis
- Resume text extraction with PyMuPDF
- Candidate scoring and skill-gap identification
- Strengths and improvement summary
- Recruiter email draft generation
- Responsive React interface
- FastAPI backend with Swagger documentation
- Multi-provider AI fallback with local keyword analysis

## Technology Stack

**Frontend**

- React
- Vite
- Tailwind CSS
- Axios
- Framer Motion

**Backend**

- Python
- FastAPI
- Uvicorn
- Pydantic
- PyMuPDF
- Groq SDK
- Google Generative AI

## Repository Structure

```text
frontend/
  src/                 React components and application logic
  public/              Static assets
backend/
  main.py              FastAPI application and AI analysis logic
  requirements.txt     Backend dependencies
  .env.example         Backend environment template
```

## Prerequisites

- Node.js 18 or newer
- Python 3.9 or newer
- npm
- A Groq API key
- An optional Google Gemini API key

## Local Setup

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python main.py
```

The API runs at `http://localhost:8000`, with interactive documentation at `http://localhost:8000/docs`.

### Frontend

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Environment Variables

Configure `backend/.env` with:

```env
GROQ_API_KEY=your_groq_key
GEMINI_API_KEY=your_gemini_key
ENVIRONMENT=development
PORT=8000
```

The Gemini key is optional because the backend can use Groq or its keyword-based fallback.

## API

The main resume-analysis endpoint accepts a PDF file and job description. Application status can be checked through the health endpoint. Full endpoint details are available through FastAPI's Swagger UI.

## Deployment

The repository contains deployment configuration for common Python and frontend hosting services. Deploy the backend and frontend as separate services, configure their environment variables, and set the frontend API URL to the deployed backend URL.
