# 🎬 Movie Recommendation System

> **A Content-Based Movie Recommendation System built with Python and Scikit-learn using TF-IDF Vectorization and Cosine Similarity to recommend similar movies.**

---

## 📖 Project Overview

This project is a **Content-Based Movie Recommendation System** developed using **Python** and **Scikit-learn**. The system recommends movies similar to a user's selected movie by analyzing movie information and measuring similarity using **TF-IDF (Term Frequency–Inverse Document Frequency)** and **Cosine Similarity**.

The project demonstrates the fundamentals of recommendation systems, text feature extraction, and similarity-based machine learning techniques.

---

## ✨ Features

- 📂 Load movie and rating datasets
- 🧹 Preprocess movie data
- 🔍 Extract movie features for comparison
- 📝 Convert text into numerical vectors using TF-IDF
- 📐 Calculate similarity using Cosine Similarity
- 🎯 Recommend the Top 5 similar movies
- 📊 Simple and easy-to-understand implementation

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **Python** | Programming Language |
| **Pandas** | Data Loading & Preprocessing |
| **NumPy** | Numerical Operations |
| **Scikit-learn** | TF-IDF Vectorization & Cosine Similarity |
| **Jupyter Notebook** | Development Environment |
| **CSV** | Dataset Storage |

---

## 📁 Project Structure

```text
Movie-Recommendation-System/
│
├── Movie_rcm.ipynb      # Main Notebook
├── movies.csv           # Movie Dataset
├── ratings.csv          # Ratings Dataset
├── README.md            # Project Documentation
```

---

## 🔄 Workflow

```text
Movies Dataset
      │
      ▼
Load Dataset using Pandas
      │
      ▼
Data Preprocessing
      │
      ▼
Feature Selection
      │
      ▼
TF-IDF Vectorization
      │
      ▼
Cosine Similarity Calculation
      │
      ▼
Top 5 Movie Recommendations
```

---

## ⚙️ How It Works

### Step 1 – Load Data
The **movies.csv** and **ratings.csv** datasets are loaded into Pandas DataFrames.

### Step 2 – Data Preprocessing
Movie information is cleaned and prepared for feature extraction.

### Step 3 – TF-IDF Vectorization
Movie text is transformed into numerical vectors using **TF-IDF**.

### Step 4 – Cosine Similarity
The similarity between movies is calculated using **Cosine Similarity**.

### Step 5 – Recommendation
When a user enters a movie title, the system identifies the most similar movies based on similarity scores and returns the **Top 5 recommendations**.

---

## 📊 Dataset

This project uses the **MovieLens Dataset**.

### Files

### 📄 movies.csv

Contains:

- Movie ID
- Movie Title
- Genres

### 📄 ratings.csv

Contains:

- User ID
- Movie ID
- Rating
- Timestamp

### Dataset Statistics

| Metric | Value |
|--------|-------|
| Movies | ~9,700 |
| Ratings | ~100,000 |
| Users | ~600 |

**Source:** MovieLens Dataset (GroupLens Research)

---

## 📝 Example Output

### 🎯 User Input

```text
Movie Name:
Batman Begins
```

### 🎬 Recommended Movies

```text
1. The Dark Knight
2. Batman
3. Batman Returns
4. Batman Forever
5. Batman v Superman: Dawn of Justice
```

> **Note:** Recommendations may vary depending on the dataset version and preprocessing steps.

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/Movie-Recommendation-System.git
```

### Navigate to the Project Folder

```bash
cd Movie-Recommendation-System
```

### Install Dependencies

```bash
pip install pandas numpy scikit-learn notebook
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open **Movie_rcm.ipynb** and run all cells.

---

## 💡 Challenges & Learnings

### Challenges

- Understanding TF-IDF for text representation
- Selecting relevant movie features
- Excluding the selected movie from recommendations
- Interpreting similarity scores effectively

### Learnings

- Data preprocessing using Pandas
- Text feature extraction with TF-IDF
- Similarity measurement using Cosine Similarity
- Building a Content-Based Recommendation System
- Working with real-world datasets using Python and Scikit-learn

---

## 🚀 Future Improvements

- 🌐 Build a web application using Streamlit or Flask
- 🖼️ Display movie posters using the TMDB API
- 👤 Add user authentication
- 🤝 Develop a Hybrid Recommendation System
- 📈 Improve recommendations using ratings and additional metadata

---

## 👨‍💻 Author

**Nithish Kumar S**

**Aspiring Data Analyst**

### Skills

`Python` • `SQL` • `Machine Learning` • `Power BI` • `Excel`

---

## ⭐ Support

If you found this project helpful, please consider **starring ⭐ the repository**.

Your support helps others discover the project!
