# Movie Recommendation System (Hybrid ML + Streamlit)

A content-based, collaborative, and hybrid movie recommender system built with Python, Scikit-Learn, and Streamlit on the TMDB movies dataset (`data/TMDB_movies.csv`).

---

## Features

- **Content-Based Filtering** (`recommend_content`) — Uses `TfidfVectorizer(stop_words="english", max_features=10000)` over movie `overview` + `genre` with cosine similarity to find plot- and genre-similar movies.
- **Collaborative Filtering** (`recommend_collaborative`) — Uses `MinMaxScaler` + `NearestNeighbors(metric="cosine")` over `vote_average`, `vote_count`, and `popularity`.
- **Hybrid Recommendations** (`hybrid_recommend`) — Combines content-based and collaborative candidates (prioritizing overlapping matches, then filling from the union).
- **Interactive Streamlit UI** (`app.py`) — Lets users pick a movie, choose the recommendation method, adjust `top_n` (1–10), and view results in a clean table.

---

## Project Structure

```text
.
├── app.py                              # Streamlit web application
├── data/TMDB_movies.csv                # TMDB movie metadata dataset
├── notebooks/
│   ├── 01_EDA.ipynb                    # Exploratory data analysis
│   ├── 02_content_based.ipynb          # Content-based prototyping
│   ├── 03_collaborative_filtering.ipynb# Collaborative filtering prototyping
│   └── 04_hybrid.ipynb                 # Hybrid recommender prototyping
├── src/
│   ├── data_loader.py                  # Dataset loading utility
│   ├── recommendation.py               # Content, collaborative, and hybrid recommenders
│   ├── logger.py                       # Logging configuration
│   └── exception.py                    # Custom exception handling
├── requirements.txt
└── setup.py
```

---

## Run Locally

1. Clone the repository and enter the project directory:
   ```bash
   git clone https://github.com/arvind112k/movie-recommendation-system-hybrid-ml.git
   cd movie-recommendation-system-hybrid-ml
   ```
2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Launch the Streamlit app:
   ```bash
   streamlit run app.py
   ```
