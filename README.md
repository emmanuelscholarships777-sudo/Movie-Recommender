# 🎬 Movie Recommendation System

A content-based movie recommendation system built with Python and Scikit-learn.
Given a movie title, it returns the 10 most similar movies based on genres,
keywords, tagline, cast, and director.

## How It Works

Each movie's features are combined into a single string, converted to numerical
vectors using TF-IDF, then ranked by cosine similarity against the input movie.
Fuzzy title matching handles slight spelling differences in user input.

## Tech Stack

- Python
- Pandas / NumPy
- Scikit-learn (TF-IDF + Cosine Similarity)
- Difflib (fuzzy matching)
- Streamlit

## Run Locally

```bash
git clone https://github.com/your-username/movie-recommendation-system.git
cd movie-recommendation-system
pip install -r requirements.txt
streamlit run movie_recommender.py
```

## Dataset

TMDB 5000 Movies Dataset — 4,803 movies with metadata including genres,
keywords, tagline, cast, and director.

## Example

Input: `Iron Man`

Output:
1. Iron Man
2. Iron Man 2
3. Iron Man 3
4. The Avengers
5. Avengers: Age of Ultron
6. Ant-Man
7. Captain America: Civil War
8. Captain America: The Winter Soldier
9. X-Men
10. Made

## Project Files

| File | Description |
|------|-------------|
| `movie_recommender.py` | Streamlit app |
| `trained_movie_model.sav` | Saved vectorizer + dataset |
| `movies.csv` | Raw movie metadata |
| `Movie_Recommendation_System_Using_Machine_Learning_With_Python.ipynb` | Training notebook |
| `requirements.txt` | Dependencies |

## Author

**Ogunkoya Emmanuel**