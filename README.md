# Pihu's Round 3 ML Score Prediction

A personal ML web app that predicts my Round 3 score (regression) and performance category (classification).

- `backend/` FastAPI app. `ml.py` trains 6 regressors and 2 classifiers on startup; `main.py` serves `/api/results`, `/api/predict` and the website.
- `backend/data/` Kaggle "Students Performance in Exams" scores (math, reading, writing as Rounds 1-3) and 12 anonymous classmates (Round 1 and 2 only).
- `frontend/` Next.js site (motion-primitives components). `frontend/out/` is the built site that FastAPI serves.
- `notebook/` the full analysis notebook and its CSV.

## Run locally
    pip install -r requirements.txt
    cd backend && uvicorn main:app --reload
    # open http://localhost:8000

## Change the frontend
    cd frontend && npm install && npm run build   # rebuilds frontend/out
Commit `frontend/out` after rebuilding: the server only runs Python.
