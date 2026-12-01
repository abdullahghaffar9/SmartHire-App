# SmartHire

AI-assisted resume screening. Upload a candidate's PDF resume and paste a job description; SmartHire returns a match score, the candidate's key strengths, missing skills, a short assessment and a draft email to the candidate.

**Live demo:** https://smarthire-abdullah.vercel.app

## How it works

```mermaid
flowchart LR
    A[PDF resume + job description] --> B[Text extraction<br/>PyMuPDF]
    B --> C{Tier 1<br/>Groq llama-3.3-70b-versatile}
    C -- fails or no key --> D{Tier 2<br/>Google Gemini}
    D -- fails or no key --> E[Tier 3<br/>rule-based keyword scorer]
    C --> F[Structured JSON result]
    D --> F
    E --> F
```

1. **Extraction.** The PDF is validated and its text is extracted with PyMuPDF.
2. **Analysis with fallback.** The resume and job description go to Groq (`llama-3.3-70b-versatile`) with a prompt that asks for a fixed JSON structure. If Groq is unavailable, the backend tries Google Gemini. If neither AI provider is available, a rule-based scorer produces the same structure, so the API always returns a usable result.
3. **Response.** Every tier returns the same fields: `match_score` (0 to 100), `key_strengths`, `missing_skills`, `summary` and `email_draft`. The email is an interview invitation, a conditional reply or a polite rejection depending on the score.

### The rule-based fallback scorer

Used when no AI provider responds. The score is a weighted sum of:

| Component | Share of score |
|---|---|
| Skill matching across weighted skill categories (for example programming and ML 1.5, backend and cloud 1.4, frontend and databases 1.3) | 60% |
| Years of experience detected in the resume | 15% |
| Seniority alignment between resume and role | 10% |
| Education level | 10% |
| Certifications | 5% |

The final score is clamped to the range 25 to 95. The weights are hand-chosen heuristics and have not been evaluated against human recruiter judgements.

### Example (fallback tier)

A synthetic resume (senior engineer, 6 years, Python, FastAPI, Docker, PostgreSQL, AWS, scikit-learn) against a job asking for Python, FastAPI, React, Kubernetes, PostgreSQL and AWS, with no AI keys configured:

```json
{
  "match_score": 72,
  "key_strengths": ["Python", "R", "Fastapi", "Aws", "Postgresql", "Sql"],
  "missing_skills": ["React", "Kubernetes"],
  "summary": "Candidate demonstrates good alignment with the position requirements (72% overall match). ... Development opportunities exist in React, Kubernetes. ..."
}
```

The missing skills are correct, but "R" is a false positive: the resume does not mention R. See [Limitations](#limitations).

## API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Service status |
| `POST` | `/analyze-resume` | Form fields `file` (PDF) and `job_description` (text). Returns extracted text plus the analysis |
| `POST` | `/analyze-resume/basic` | Same input, returns only the extracted text (no analysis) |

Interactive documentation: `http://localhost:8000/docs`.

## Limitations

- **The response does not say which tier produced it.** A score from the keyword fallback looks the same as one from an LLM. Adding a `source` field would make this transparent to the recruiter.
- **Keyword matching is shallow.** Matching on short skill names produces false positives (the example above detects "R") and misses synonyms the list does not contain.
- **Not evaluated.** Neither the LLM tiers nor the fallback scorer have been compared with human screening decisions. Automated scoring of candidates can also carry bias, so results should support a recruiter, not replace one.
- **Gemini model name.** The Gemini tier uses the `gemini-pro` model name, which may need updating to a current model.
- **Single-file backend.** All backend logic lives in `backend/main.py`: about 700 lines of code inside roughly 3,600 lines, most of the rest being comments and docstrings. Splitting it into modules is a planned refactor.

## Technology

| Layer | Tools |
|---|---|
| Frontend | React, Vite, Tailwind CSS, Axios, Framer Motion |
| Backend | Python, FastAPI, Uvicorn, Pydantic, PyMuPDF |
| AI providers | Groq SDK, Google Generative AI |

## Repository structure

```text
backend/
  main.py              FastAPI app, AI tiers and fallback scorer
  requirements.txt
  .env.example         configuration template
frontend/
  src/App.jsx          React interface
  public/
```

## Running locally

Requirements: Python 3.9 or newer, Node.js 18 or newer. A Groq API key is recommended; without any key the app still works using the fallback scorer.

**Backend**

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # add GROQ_API_KEY and optionally GEMINI_API_KEY
python main.py
```

The API runs at `http://localhost:8000`.

**Frontend** (in a second terminal)

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The frontend reads the backend address from `VITE_API_URL` (default `http://127.0.0.1:8000`).

Never commit `.env` files or API keys.
