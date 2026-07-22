

---

# 🎬 Movie Recommendation System using Python

> **A Content-Based Movie Recommendation System built using Python and Scikit-learn that recommends similar movies using TF-IDF Vectorization and Cosine Similarity.**

---

# 📖 Project Overview

This project is a **Content-Based Movie Recommendation System** developed using **Python** and the **MovieLens Dataset**. The system recommends movies similar to a user's selected movie by analyzing movie genres and textual metadata using **TF-IDF Vectorization** and **Cosine Similarity**.

The project demonstrates end-to-end skills in **data preprocessing, exploratory data analysis (EDA), feature engineering, recommendation systems, and data visualization**.

---

# ✨ Features

* 📂 Load and merge MovieLens datasets
* 🧹 Data cleaning and preprocessing using Pandas
* 📊 Exploratory Data Analysis (EDA)
* ☁️ Genre visualization using WordCloud
* 📈 Rating trend and movie popularity analysis
* 📝 Feature engineering using TF-IDF Vectorization
* 📐 Similarity calculation using Cosine Similarity
* 🎯 Generate Top-5 similar movie recommendations

---

# 🛠️ Technology Stack

| Technology           | Purpose                                                    |
| -------------------- | ---------------------------------------------------------- |
| **Python**           | Core programming language                                  |
| **Pandas**           | Data loading, cleaning, preprocessing, and dataset merging |
| **NumPy**            | Numerical operations                                       |
| **Scikit-learn**     | TF-IDF Vectorization and Cosine Similarity                 |
| **Matplotlib**       | Data visualization (bar charts)                            |
| **WordCloud**        | Genre visualization                                        |
| **Jupyter Notebook** | Development environment                                    |
| **CSV**              | Dataset storage                                            |

---

# 📁 Project Structure

```text
Movie-Recommendation-System/
│
├── Movie_rcm.ipynb
├── movies.csv
├── ratings.csv
├── README.md
```

---

# 🔄 Project Workflow

```text
MovieLens Dataset
        │
        ▼
Load Dataset using Pandas
        │
        ▼
Data Cleaning & Preprocessing
        │
        ▼
Exploratory Data Analysis (EDA)
        │
        ▼
Feature Engineering (TF-IDF)
        │
        ▼
Cosine Similarity Calculation
        │
        ▼
Generate Top-5 Movie Recommendations
```

---

# ⚙️ How It Works

### Step 1 – Load Data

Load **movies.csv** and **ratings.csv** using Pandas and merge them into a unified movie metadata table.

### Step 2 – Data Cleaning & Preprocessing

Clean missing values, preprocess movie information, and prepare features for analysis.

### Step 3 – Exploratory Data Analysis (EDA)

Analyze movie genres, rating trends, movie popularity, and visualize insights using **Matplotlib** and **WordCloud**.

### Step 4 – Feature Engineering

Convert movie genre information into numerical feature vectors using **TF-IDF Vectorization**.

### Step 5 – Similarity Calculation

Compute movie similarity using **Cosine Similarity**.

### Step 6 – Recommendation

When a user enters a movie title, the system returns the **Top-5 most similar movies** based on content similarity.

---

# 📊 Dataset

This project uses the **MovieLens Dataset** from **GroupLens Research**.

### Files

### 📄 movies.csv

* Movie ID
* Movie Title
* Genres

### 📄 ratings.csv

* User ID
* Movie ID
* Rating
* Timestamp

### Dataset Statistics

| Metric  | Value       |
| ------- | ----------- |
| Movies  | **10,329**  |
| Ratings | **105,339** |
| Users   | **668**     |

---

# 📈 Results

* Successfully generated **Top-5 similar movie recommendations** using content-based filtering.
* Processed **10,329 movies** and **105,339 user ratings** from the MovieLens dataset.
* Visualized genre distribution, movie popularity, and rating trends using **WordCloud** and **Matplotlib**.
* Validated recommendation quality through manual review of genre relevance across sample movie queries.
* Demonstrated practical implementation of **TF-IDF**, **Cosine Similarity**, **EDA**, and **feature engineering** in a real-world recommendation system.

---

# 📝 Example Output

### User Input

```text
Batman Begins
```

### Recommended Movies

```text
1. The Dark Knight
2. Batman
3. Batman Returns
4. Batman Forever
5. Batman v Superman: Dawn of Justice
```

---

# 🚀 Installation

```bash
git clone https://github.com/yourusername/Movie-Recommendation-System.git

cd Movie-Recommendation-System

pip install pandas numpy scikit-learn matplotlib wordcloud notebook

jupyter notebook
```

Open **Movie_rcm.ipynb** and run all cells.

---

# 💡 Challenges & Key Learnings

## Challenges

* Understanding TF-IDF for text feature extraction
* Selecting meaningful movie features
* Excluding the selected movie from recommendations
* Interpreting similarity scores effectively

## Key Learnings

* Data preprocessing using Pandas
* Exploratory Data Analysis (EDA)
* Data visualization with Matplotlib and WordCloud
* Feature engineering using TF-IDF
* Similarity measurement using Cosine Similarity
* Building a Content-Based Recommendation System
* Working with real-world datasets using Python and Scikit-learn

---

# 🚀 Future Improvements

* Build a web application using **Streamlit** or **Flask**
* Integrate the **TMDB API** to display movie posters
* Develop a hybrid recommendation system using ratings and content
* Improve recommendations using additional movie metadata and user preferences

---

# 👨‍💻 Author

**Nithish Kumar S**

**Aspiring Data Analyst**

**Skills:** Python • SQL • Pandas • Scikit-learn • Power BI • Excel • Machine Learning

---


