# AI StudyMate — Document Q&A + Learning Companion

A Python + Streamlit application that lets students upload study PDFs and get **source-backed answers** (exact filename + page citations), explanations, topic summaries, MCQs/short-answer quizzes, flashcards, and tracked learning progress — all strictly grounded in the uploaded documents.

## Status

🚧 **Planning phase** — First Review: **Saturday, Dec 19, 2026** (30-day build timeline begins now).

See [`PLANNING_REPORT.md`](PLANNING_REPORT.md) for the full project plan.

## Modules

| # | Module |
|---|--------|
| 1 | PDF Processing (page numbers + chunking) |
| 2 | Source-Backed Q&A with exact filename + page citations |
| 3 | Explanations & Topic Summaries |
| 4 | MCQs, Short-Answer Quizzes & Flashcards |
| 5 | SQLite Learning Progress & Weak-Area Tracking |
| 6 | Strict Grounding Rule (refuse if not in uploaded PDFs) |

## Tech Stack

Python · Streamlit · LLM API · Embedding Model · ChromaDB (or FAISS) · PyMuPDF · SQLite

## Getting Started (planned)

```bash
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env   # add your LLM API key
streamlit run app.py
```
