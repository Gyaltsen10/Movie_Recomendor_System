# Movie Recommender System

A content-based movie recommender built as our BIT Final Year Project at KIST College of IT (Purbanchal University), 2024.

**Team:** Pasang Gyaltsen Lama and Prabal Kuinkel

## What it does
You pick a movie and the system suggests 5 similar ones. It uses the TMDB 5000 dataset and combines genres, keywords, cast, crew and overview into one text profile for each movie. These profiles are turned into vectors, and cosine similarity finds the closest movies.

## Tech used
Python, Pandas, NLTK, Scikit-learn (vectorisation and cosine similarity), Streamlit (web app), TMDB API (posters)

## My role (Pasang)
Cleaned and merged the TMDB movies and credits datasets, and built the combined "tags" text (genres, keywords, cast, crew, overview) for each movie.
- Built the TF-IDF and cosine similarity model that returns the top 5 recommendations, and tested its results.

## How to run
1. pip install -r requirements.txt
2. streamlit run app.py

## Snapshot
