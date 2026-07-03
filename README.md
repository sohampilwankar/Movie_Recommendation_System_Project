# 🎬 Movie Recommendation System

A Movie Recommendation System built using **Python**, **FastAPI**, **Streamlit**, and **TMDB API** that helps users discover movies through intelligent recommendations.

The application combines **TF-IDF (Content-Based Filtering)** with **TMDB API** to recommend similar movies based on the selected movie and its genre. It also provides movie details such as posters, release dates, ratings, genres, and descriptions.

---

## ✨ Features

- 🔍 Search movies by title
- 🎥 View movie details including:
  - Poster
  - Overview
  - Release Date
  - Genres
- 🤖 Content-Based Movie Recommendations using TF-IDF
- 🎭 Genre-Based Recommendations using TMDB API
- 🖼️ Interactive movie posters
- 📱 User-friendly interface built with Streamlit
- ⚡ Fast backend using FastAPI

---

## 🛠️ Technologies Used

- Python
- FastAPI
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- TMDB API
- HTTPX
- Pickle
- Python-dotenv

---

## 📂 Project Structure

```
MovieRecommendationSystem/
│
├── app.py                 # Streamlit Frontend
├── main.py                # FastAPI Backend
├── requirements.txt
├── .env
├── df.pkl
├── tfidf.pkl
├── tfidf_matrix.pkl
├── indices.pkl
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/MovieRecommendationSystem.git
```

### 2. Move into the project folder

```bash
cd MovieRecommendationSystem
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

**Windows**

```bash
.\.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 TMDB API Setup

Create a `.env` file in the project folder and add:

```env
TMDB_API_KEY=YOUR_TMDB_API_KEY
```

You can get your API key from:

https://developer.themoviedb.org/

---

## ▶️ Run the Backend

```bash
uvicorn main:app --reload
```

Backend runs on:

```
http://127.0.0.1:8000
```

Swagger Documentation:

```
http://127.0.0.1:8000/docs
```

---

## ▶️ Run the Frontend

```bash
streamlit run app.py
```

---

## 📖 How It Works

1. User searches for a movie.
2. The application fetches movie information using the TMDB API.
3. A TF-IDF model finds movies with similar content from the local dataset.
4. Genre-based recommendations are fetched from TMDB.
5. The user receives both content-based and genre-based recommendations along with movie details.

---

## 👨‍💻 Author

**Soham Pilwankar**

GitHub: https://github.com/sohampilwankar
