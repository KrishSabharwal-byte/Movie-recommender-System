# 🎬 Movie Recommendation System

A Content-Based Movie Recommendation System built using **Machine Learning**, **Python**, and a **Flask** web backend. The system analyzes movie metadata (genres, keywords, cast, crew, and overview) to compute feature similarities and suggest top matching movies based on a user's selection.

---

## 🚀 Features

* 🧠 **Content-Based Filtering:** Recommends movies by calculating structural text similarities among over 4,800 titles.
* 🔍 **Smart Text Processing:** Implements natural language processing (NLP) techniques including stemming and stop-word removal.
* 🧪 **Vectorization & Distance:** Vectorizes text corpora using `CountVectorizer` and computes spatial distance via **Cosine Similarity**.
* 🎨 **Interactive UI:** A responsive, clean web interface powered by **Flask** and **Jinja2 templates** for an optimal user experience.

---

## 🛠️ Tech Stack & Libraries

* **Backend Engine:** Python 🐍 + Flask 🧪
* **Data Processing:** Pandas 🐼 + NumPy 🔢
* **Machine Learning & NLP:** Scikit-Learn (CountVectorizer, cosine_similarity) + NLTK (PorterStemmer)
* **Model Deployment:** Pickle 🥒 (for exporting compressed structural matrices)
* **Frontend UI:** HTML5 + CSS3 + Jinja2 

---

## 📋 Dataset Source

This system is trained using the popular **TMDB 5000 Movie Dataset** from Kaggle, which includes metadata for roughly 5,000 movies, covering detailed budgets, casting, genres, and user ratings.

---

## 🔧 Installation & Setup

### 1. Clone the Repository
```bash
git clone [https://github.com/YOUR_USERNAME/MOVIE_RECOMMENDER_REPO.git](https://github.com/YOUR_USERNAME/MOVIE_RECOMMENDER_REPO.git)
cd MOVIE_RECOMMENDER_REPO
