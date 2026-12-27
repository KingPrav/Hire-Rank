# HireRank

**Check how well a resume fits a job, and why.**

Upload a PDF resume and paste a job description. HireRank returns a match score, the required skills you have and are missing, a short assessment, and any skills it could not back up with evidence from your resume, with advice on how to fix that.

## How it works

The resume goes through a four step agent pipeline (Node.js, LangChain, `gpt-4o-mini` with structured output):

| Step | What it does |
|---|---|
| Section parser | Splits the PDF text into experience, projects, skills and education |
| Bullet analyzer | Infers skills from experience and project bullets only, each with a confidence score and a reason |
| Skills reconciler | Merges inferred and listed skills and records where each came from |
| Validator | Checks every skill against the raw resume text and flags the ones without support |

The job description is parsed into weighted required and nice to have skills, then a scoring engine compares the two.

The uploaded PDF is deleted after analysis. Its text is sent to the OpenAI API.

## Run it

You need Node.js 18 or newer, MongoDB, and an OpenAI API key. Redis is optional.

```bash
docker compose up -d                 # MongoDB and Redis
cp server/.env.example server/.env   # add OPENAI_API_KEY and MONGODB_URI
npm install
(cd server && npm install)
(cd client && npm install)
npm run dev
```

The app runs at http://localhost:3000 and the API at http://localhost:5001.

For local Docker, use `MONGODB_URI=mongodb://localhost:27017/hirerank`.

## API

| Route | Purpose |
|---|---|
| `POST /api/match` | Multipart form with `resume` (PDF, 5 MB max) and `jobDescription` |
| `GET /api/match/stats` | Number of analyses and average rating |
| `POST /api/match/rate` | Rate a result from 1 to 5 |

The server also keeps the earlier recruiter API (accounts, jobs, candidate ranking with Redis caching). The current UI does not use it.

## Stack

React, Node.js, Express, MongoDB, Redis, LangChain, OpenAI
