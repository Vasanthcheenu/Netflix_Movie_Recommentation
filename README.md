🎬 Netflix Movie Recommendation System


A content-based recommendation system that suggests similar movies and TV shows using Natural Language Processing (NLP) techniques like TF-IDF and Cosine Similarity.


🚀 Project Overview


This project builds a recommendation engine based on content similarity. It analyzes metadata such as title, genre, and description to recommend similar Netflix titles.


📁 Dataset: netflix_titles.csv (8,807 titles)

🎯 Objective: Recommend top 10 similar titles

🧠 Approach: Content-Based Filtering

📊 Dataset Summary

🎬 Total Titles: 8,807

🍿 Movies: 6,131 (69.6%)

📺 TV Shows: 2,676 (30.4%)

📅 Year Range: 1925 – 2021

🧹 Cleaned dataset (duplicates & nulls removed)

🔍 Key Insights (EDA)

🎥 Movies dominate the platform (≈70%)

🌍 International Movies are the most common genre

📈 Content growth peaked around 2018

🔞 Majority content rated TV-MA / TV-14 (~60%)

🇮🇳 India is the 2nd largest content producer

⚙️ Tech Stack

Language: Python

Platform: Jupitor Notebook

Libraries:

pandas, numpy

seaborn, matplotlib

scikit-learn

🧠 Methodology

1. Data Preprocessing
2. Removed null values and duplicates
Selected important columns:
title, listed_in, description
3. Feature Engineering
Combined features into a single column:
content = title + genre + description
4. Vectorization
Applied TF-IDF (Term Frequency - Inverse Document Frequency)
5. Similarity Calculation
Used Cosine Similarity to compute similarity scores between titles
6. Recommendation Function
Returns Top 10 similar titles based on similarity score


🔁 How It Works

User Input (Movie/Show)

        ↓

Feature Extraction (Text)

        ↓

TF-IDF Vectorization

        ↓

Cosine Similarity Matrix

        ↓

Top 10 Recommendations


🧪 Example

get_recommendations("Narcos")


👉 Returns 10 similar crime/drama shows.



✅ Strengths

✔️ Simple and effective NLP-based system

✔️ No model training required

✔️ Fast and reproducible


✔️ Clean and interpretable pipeline


⚠️ Limitations

❌ No evaluation metrics (Precision@K, etc.)

❌ No collaborative filtering (no user behavior)

❌ Not scalable (O(n²) similarity matrix)

❌ No typo handling (exact title match required)

❌ Cast & director not included


🔮 Future Improvements

🔹 Add evaluation metrics (Precision@K, NDCG)

🔹 Include cast & director for better recommendations

🔹 Use Sentence-BERT embeddings (semantic similarity)

🔹 Implement FAISS for scalable search

🔹 Add fuzzy matching (handle typos)

🔹 Build UI using:

Streamlit / Gradio

🔹 Create hybrid recommender system (content + collaborative)


📁 Project Structure (Example)



🏁 Conclusion

This project demonstrates a solid content-based recommendation system using NLP techniques. It provides meaningful recommendations based on textual similarity and serves as a strong foundation for building more advanced recommender systems.
