# Movie Recommendation System

A **content-based Movie Recommendation System** built using NLP and cosine similarity on the TMDB dataset.

## 🎯 Project Overview

This system recommends movies similar to a user-selected movie by analyzing movie metadata (genres, cast, crew, keywords, and overview) and computing similarity scores using cosine similarity on TF-IDF vectors.

## 🛠️ Tech Stack

- **Python** — core language
- **pandas, NumPy** — data processing
- **scikit-learn** — TF-IDF vectorizer, cosine similarity
- **TMDB Dataset** — 5000 movies metadata
- **Streamlit** (app.py) — interactive web interface

## 🚀 How It Works

1. Load and preprocess TMDB movie dataset
2. Combine features: genres, cast, director, keywords, overview
3. Apply TF-IDF vectorization on the combined text
4. Compute cosine similarity matrix between all movies
5. For a selected movie, return top-N most similar movies

## 📁 Project Structure

```
Movie-Recommendation/
├── notebook.ipynb          # Data exploration and model building
├── app.py                  # Streamlit web app
└── README.md
```

## ▶️ How to Run

```bash
pip install streamlit pandas scikit-learn
streamlit run app.py
```

## 📊 Results

- Recommends top 5 similar movies based on content features
- Combines multiple metadata features for richer similarity
