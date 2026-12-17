# Book Recommendation Platform 📚

A full-stack web app that recommends books based on a reader's preferences and history.

**[Live demo](https://book-recomm-platform.vercel.app/)**

## Features
- Sign up and log in
- Book preferences and history
- Recommendations using TF-IDF and cosine similarity
- AI book descriptions using Gemini

## Stack
- **Frontend:** React, Vite, Material UI
- **Backend:** Python, Flask, SQLAlchemy, MySQL
- **ML:** scikit-learn

## Run locally
Backend (copy `.env.example` to `.env` and fill it in first):

    cd backend
    pip install -r requirements.txt
    python main.py

Frontend:

    cd frontend
    npm install
    npm run dev

The frontend currently points to the hosted backend. Change the URLs in `src/components` to use a local one.
