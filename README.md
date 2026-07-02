🎬 Movie Recommendation System | Content-Based Filtering with TF-IDF & Cosine Similarity

A machine learning project that recommends movies to users based on genre similarity using Natural Language Processing (NLP) and Content-Based Filtering. Built with Python, Pandas, Scikit-learn, and Matplotlib, this project performs end-to-end data analysis, visualization, and recommendation generation on the MovieLens dataset.


📌 Project Overview

This project analyzes a dataset of 10,000+ movies and 100,000+ user ratings to build a movie recommendation engine. It uses TF-IDF Vectorization on movie genres and computes Cosine Similarity to recommend movies most similar to a given title. The project also includes exploratory data analysis (EDA) with word clouds and bar charts to visualize genre trends and top-rated movies.


🚀 Key Features


Data Cleaning & Preprocessing of movies and ratings datasets using Pandas
Exploratory Data Analysis (EDA) with genre and title word clouds
Data Visualization of top 20 highest-rated and most-rated movies using Matplotlib
Feature Engineering with TF-IDF Vectorization on movie genres
Content-Based Recommendation Engine using Cosine Similarity (Scikit-learn)
User-Item Rating Matrix creation via Pandas pivot tables
Generates Top 20 similar movie recommendations for any given movie title



🛠️ Tech Stack & Tools

CategoryTechnologiesLanguagePythonData AnalysisPandas, NumPyMachine LearningScikit-learn (TF-IDF Vectorizer, Cosine Similarity / Linear Kernel)Data VisualizationMatplotlib, WordCloudEnvironmentJupyter Notebook / Google Colab


📂 Dataset

The project uses the MovieLens dataset, consisting of:


movies.csv - 10,329 movies with movieId, title, and genres
ratings.csv - 105,339 user ratings with userId, movieId, rating, and timestamp



📊 Project Workflow


Data Loading & Inspection - Load and explore movies and ratings datasets
Exploratory Data Analysis -  Generate word clouds for genres and titles; visualize top 20 movies by total rating and rating count
Data Merging -bMerge ratings and movies datasets on movieId
Feature Extraction -  Apply TF-IDF vectorization to the genres column
Similarity Computation - Compute pairwise cosine similarity between movies
Recommendation Function - Return the top 20 most similar movies for a given title



💻 Installation

bashgit clone https://github.com/<your-username>/movie-recommendation-system.git
cd movie-recommendation-system
pip install -r requirements.txt

requirements.txt

pandas
matplotlib
wordcloud
scikit-learn


▶️ Usage

pythonfrom recommendation import recommendations

# Get top 20 movies similar to a given title
recommendations('Minions (2015)')

Sample Output:

0    A Bug's Life (1998)
1    Ice Age (2002)
2    Finding Nemo (2003)
3    Madagascar (2005)
4    Rio (2011)
...


📈 Results


Successfully generated content-based recommendations with high genre relevance
Identified Shawshank Redemption, Pulp Fiction, and Forrest Gump as top-rated movies by cumulative rating
Visualized genre and title trends across the entire dataset using word clouds



🧠 Skills Demonstrated

Python Machine Learning Natural Language Processing (NLP) Data Analysis Data Visualization Feature Engineering TF-IDF Cosine Similarity Recommendation Systems Pandas Scikit-learn Exploratory Data Analysis (EDA) Jupyter Notebook


🔮 Future Improvements


Implement Collaborative Filtering using the user-item rating matrix
Build a Hybrid Recommendation System combining content-based and collaborative filtering
Deploy the model as a web app using Flask/Streamlit
Add evaluation metrics (precision@k, recall@k) to measure recommendation quality