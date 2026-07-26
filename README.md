# 🎬 Movie Recommendation System

A content-based movie recommendation system that suggests similar movies using **TF-IDF Vectorization and Cosine Similarity**.

The application uses **Machine Learning** to recommend movies and integrates with the **TMDB API** to fetch movie details, posters, genres, and additional information.

The project contains:
- 🎯 Machine Learning recommendation engine
- 🔎 Movie search functionality
- 🎭 Genre-based recommendations
- 🌐 TMDB API integration
- ⚡ FastAPI backend
- 🎨 Streamlit frontend

---

# 🚀 Features

- Search movies by title
- Get similar movie recommendations
- Fetch detailed movie information:
  - Movie title
  - Overview
  - Release date
  - Genres
  - Posters
  - Backdrops

- Recommendation system using:
  - TF-IDF Vectorization
  - Cosine Similarity

- Interactive Streamlit user interface

---

# 🛠️ Installation & Setup

## Prerequisites

- Python 3.9+
- TMDB API Key

---

# Clone Repository

```bash
git clone https://github.com/Samriti167/Movie-Recommendation-System.git

cd Movie-Recommendation-System
```

---

# Create Virtual Environment

### Windows

```bash
python -m venv mrvenv

mrvenv\Scripts\activate
```

### Mac/Linux

```bash
python -m venv mrvenv

source mrvenv/bin/activate
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

This project requires a TMDB API key to fetch movie details, posters, and additional information.

After cloning the repository, create a `.env` file in the project root directory.

Create `.env` file:

```bash
echo "" > .env
notepad .env
```

TMDB_API_KEY=your_tmdb_api_key_here

---

# 🚀 Run Application

## Start Backend

```bash
uvicorn main:app --reload
```

Backend runs at:

```
http://localhost:8000
```

API Documentation:

```
http://localhost:8000/docs
```

---

## Start Frontend

Open another terminal:

```bash
streamlit run app.py
```

Application runs at:

```
http://localhost:8501
```

---

# 💻 Core Tech Stack

- Python
- FastAPI
- Streamlit
- Scikit-learn
- Pandas
- NumPy
- TF-IDF Vectorization
- Cosine Similarity
- TMDB API
- Docker

---

# 🚀 Usage

1. Open the Streamlit dashboard

2. Search for a movie

Example:

```
Interstellar
```

3. The system will:

```
User Input
    ↓
Movie Search
    ↓
TF-IDF Similarity Calculation
    ↓
Recommendation Generation
    ↓
TMDB Details Fetch
    ↓
Display Results
```

4. View:

- Recommended movies
- Posters
- Movie details
- Metadata

---

# Built With ❤️ Using

Python + Scikit-learn + FastAPI + Streamlit + TMDB API