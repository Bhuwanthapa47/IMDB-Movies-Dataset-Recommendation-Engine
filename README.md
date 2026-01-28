🎬 IMDB Movies Dataset – Recommendation Engine

📌 Project Overview

This project is a content-based movie recommendation system built using the IMDB Movies Dataset.
It recommends movies similar to a given movie based on textual features such as genre and movie overview.

The recommendation engine uses TF-IDF vectorization and Cosine Similarity to find similarities between movies.

🚀 Features

Recommends movies based on similarity

Uses content-based filtering (no user ratings required)

Simple and beginner-friendly machine learning approach

Implemented using Python and Jupyter Notebook

🧠 How It Works

Load and preprocess the IMDB movies dataset

Combine important movie features (like genre and overview)

Convert text data into numerical vectors using TF-IDF

Calculate similarity between movies using Cosine Similarity

Recommend top N similar movies based on the selected movie

📂 Project Structure
IMDB Movies Dataset - Recommendation Engine/
│
├── IMDB Movies Dataset - Recommendation Engine.ipynb
├── dataset.csv
└── README.md

🛠️ Technologies Used

Python

Jupyter Notebook

Pandas

NumPy

Scikit-learn

TF-IDF Vectorizer

Cosine Similarity

▶️ How to Run the Project

Step 1: Clone the Repository
git clone https://github.com/your-username/your-repository-name.git

Step 2: Navigate to the Project Folder
cd IMDB-Movies-Recommendation-Engine

Step 3: Install Required Libraries
pip install pandas numpy scikit-learn

Step 4: Open Jupyter Notebook
jupyter notebook

Step 5: Run the Notebook

Open IMDB Movies Dataset - Recommendation Engine.ipynb and run all cells.

🎯 Example Output

Input:

recommend_movies("Inception")


Output:

Interstellar
The Dark Knight
The Prestige
Shutter Island
Memento

📚 Dataset

IMDB Movies Dataset

Contains movie titles, genres, and overviews

Used for content-based similarity analysis

✅ Use Cases

Learning recommendation systems

Beginner machine learning project

Understanding text vectorization techniques

Portfolio project for ML/Data Science

🔮 Future Improvements

Add collaborative filtering

Build a web app using Flask or Streamlit

Improve recommendations using hybrid models

Add user ratings and personalization

👨‍💻 Author

Bhuwan Thapa
Machine Learning & Data Science Learner

📌 This project is part of my learning journey and personal goals for 2026.