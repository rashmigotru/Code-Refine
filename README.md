# CodeRefine

**AI-Powered Code Review, Optimization & Conversion Engine** built with **FastAPI**, **Groq AI**, **SQLite**, **ChromaDB**, and **React + Tailwind CSS**.


**Live Demo:** [https://coderefine-frontend.onrender.com](https://coderefine-frontend.onrender.com)
---

## Project Overview

**CodeRefine** is an AI-powered web application that helps developers analyze source code, detect bugs and errors, improve code quality, and generate optimized code with clear explanations.

It combines a **React** frontend with a **FastAPI** backend and uses the **Groq API** for generative AI. A **Retrieval-Augmented Generation (RAG)** pipeline, built on **ChromaDB** and Hugging Face sentence embeddings, supplies relevant context to the model so that reviews are more grounded and useful.

----
## Problem Statement & Proposed Solution
**Problem Statement**
Manual code reviews are time-consuming and depend heavily on the reviewer's experience.
Beginners often struggle to understand why their code has bugs or performs poorly.
Many tools report errors without explaining the fix or showing an improved version.
Developers who switch languages need to rewrite logic manually.
**Proposed Solution**

CodeRefine provides a single platform where a developer can submit code and receive:

- Detected bugs and errors
- Quality and complexity feedback
- An optimized version of the code
- Plain-language explanations of every change
- A side-by-side before-and-after comparison
- Code conversion to another programming language
---
## Features

- **Authentication & Live Users Online**: Sign in, create an account, or reset your password, with a real-time **Live Users Online** indicator powered by FastAPI WebSockets and heartbeat tracking.
- **AI Code Review**: Detect syntax/logical errors, security vulnerabilities, duplicate code, and quality issues with a Code Quality Score and Time/Space Complexity Analysis.
- **AI Code Optimization**: Automatically refactor and optimize source code with side-by-side comparison and complexity explanations.
- **Code Converter**: Translate code between supported languages (Python, C, C++, Java, JavaScript) while preserving logic and structure.
- **Review History**: Browse, filter, reopen, or delete past code reviews and optimizations stored in SQLite.
- **Settings & Profile**: Manage account details, notifications, and privacy/security controls.

---
---

## Working Process

1. **User Authentication:** The user signs up or logs in through the React frontend.

2. **Code Submission:** The user submits source code for review, optimization, or conversion.

3. **Request Handling:** The frontend sends the request to the FastAPI backend.

4. **Retrieval (RAG):** The backend converts the input into embeddings using all-MiniLM-L6-v2 and retrieves relevant context from ChromaDB.

5. **Generation:** The backend builds a prompt from the code and the retrieved context and sends it to the Groq API.

6. **Response:** The AI output (bugs, quality review, complexity, optimized code, explanations) is returned to the frontend.

7. **Display & Storage:** Results are shown with a before-and-after comparison, and the review is saved to SQLite3 for the user's history.

---

## Screenshots

### Login & Live Users Online
![CodeRefine Login Page](docs/screenshots/login.jpg)

### Dashboard
![CodeRefine Dashboard](docs/screenshots/dashboard.jpg)

### Code Editor
![CodeRefine Code Editor](docs/screenshots/code-editor.jpg)

### Code Review Results
![CodeRefine Code Review Results](docs/screenshots/code-review.jpg)

### Code Optimization
![CodeRefine Code Optimization](docs/screenshots/code-optimization.jpg)

### Code Converter
![CodeRefine Code Converter](docs/screenshots/code-converter.jpg)

### Review History
![CodeRefine Review History](docs/screenshots/review-history.jpg)

### Settings
![CodeRefine Settings](docs/screenshots/settings.jpg)

---

## Tech Stack

- **Frontend**: React, Vite, Tailwind CSS, Lucide Icons
- **Backend**: FastAPI, Uvicorn, WebSockets, SQLAlchemy (SQLite), Pydantic
- **AI & RAG**: Groq AI, ChromaDB, Sentence Transformers

---

## Getting Started

### 1. Backend Setup

```bash
cd backend
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Configure `backend/.env` with your `GROQ_API_KEY` (see `backend/.env.example`).

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.
