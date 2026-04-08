# Group 21 Final Project: Steam Game Recommendation System

## Overview
This project implements and evaluates various game recommendation systems using the Steam games dataset. The goal is to provide personalized game suggestions to users based on content-based and collaborative filtering approaches.

## Project Members
* Xiner Shen
* Yifei Zhao
* Yunsong Zhang

## Data Sources
* **`games_metadata.json`**: Contains detailed descriptions and tags for games.
* **`users.csv`**: Information about Steam users.
* **`recommendations.csv`**: User-game interaction data, including hours played and recommendation status.
* **`games.csv`**: General game information like title, release date, ratings, and price.

## Methodology

### Data Preprocessing
1.  **Cleaning Game Dataset**: Filtering games based on platform (Windows), price range (excluding free, very cheap, and very expensive), and ratings (excluding overwhelmingly negative reviews).
2.  **Merging Data**: Combining `games.csv` and `games_metadata.json` on `app_id`.
3.  **Filtering**: Removing entries with empty descriptions or tags, and games with low user reviews or positive ratios.
4.  **Natural Language Processing (NLP)**: 
    *   Cleaning game descriptions (lowercase, remove special characters).
    *   Removing stop words.
    *   Lemmatization to reduce words to their base form.

### Feature Engineering
1.  **TF-IDF**: Transforming cleaned game descriptions into numerical TF-IDF vectors.
2.  **Multi-Label Binarizer**: Converting game tags into a binary matrix.
3.  **Matrix Stacking**: Combining TF-IDF features and tag features.
4.  **Numeric Feature Integration**: Scaling numeric features like `positive_ratio`, `price_final`, `user_reviews`, platform support (`win`, `mac`, `linux`), and a mapped `rating_numeric`.

### Clustering
*   **Elbow Method**: Used to determine the optimal number of clusters (`k=3`).
*   **Clustering Models**: 
    *   K-Means Clustering
    *   Agglomerative (Hierarchical) Clustering
    *   Expectation-Maximisation (EM) Clustering

### Recommendation Systems
1.  **Content-Based (CB) Recommendation**: 
    *   **Cosine Similarity**: Based on combined TF-IDF and tags.
    *   **SVD + Cosine Similarity**: Dimensionality reduction using SVD followed by cosine similarity.
    *   **KNN**: K-Nearest Neighbors on the combined feature matrix.
    *   **TF-IDF with Weighted Features**: Applying different weights to TF-IDF and tag features before calculating cosine similarity.
2.  **Collaborative Filtering (CF)**: User-based filtering using K-Nearest Neighbors on user-game interaction data (hours played).

## Evaluation

### Clustering Evaluation
*   **Metrics**: Silhouette Score, Davies-Bouldin Score, Calinski-Harabasz Index.
*   **Visualization**: PCA 2D projections of clusters and Silhouette Score distribution histograms.

### Recommendation System Evaluation
*   **Metrics**: Precision@K, Recall@K, F1@K (for content-based models), and Precision for collaborative filtering.
*   **Error Analysis**: 
    *   **Clustering**: Identifying misassigned games based on negative silhouette scores.
    *   **Recommendation Engine**: Analyzing 'Genre Drift' and 'Score Drop-off' for various algorithms using test games.

## Usage
To run this project:
1.  Ensure all necessary Python libraries are installed (e.g., pandas, numpy, scikit-learn, seaborn, matplotlib, nltk, kagglehub).
2.  Execute the cells sequentially in the provided Jupyter notebook.
3.  Modify the `ORIGINAL_GAME` variable to get recommendations for a different game.

# Steam Game Chatbot

`Steam_Chatbot_Colab.ipynb` sets up a chatbot for recommending Steam games. It leverages a dataset of Steam games, processes game descriptions and tags using natural language processing (NLP) techniques developed from `Final Project.ipynb`, and then deploys a Flask application with ngrok to expose the chatbot as a webhook.

## Features

*   **Game Recommendation Engine**: Recommends games similar to a given title based on content-based filtering (description and tags similarity).
*   **Genre-based Browsing**: Allows users to find top games within specific genres.
*   **Dialogflow Integration**: Designed to be integrated with Dialogflow as a fulfillment webhook.

## Setup and Usage

### 1. Install Dependencies

Ensure all necessary Python libraries are installed. The `!pip install` cell handles this.

### 2. Set ngrok Auth Token

An ngrok auth token is required to expose the Flask application to the internet. Replace the placeholder with your actual ngrok token in the `NGROK_TOKEN` variable.

### 3. Set up Kaggle Credentials

Kaggle credentials are used to download the Steam game dataset. Provide your `KAGGLE_TOKEN` and `KAGGLE_USERNAME` in the designated cell.

### 4. Load and Preprocess Data

The notebook automatically downloads the Steam game dataset from Kaggle, cleans it, and preprocesses game descriptions using TF-IDF and tags using `MultiLabelBinarizer`. A weighted cosine similarity matrix is then built for recommendations.

### 5. Define Recommendation Functions

The `get_game_recommendations` function provides game suggestions based on similarity, while `get_recommendations_by_genre` filters games by genre.

### 6. Start Flask + ngrok

This section initializes a Flask web application and exposes it via ngrok. The webhook URL generated by ngrok (`https://[your-ngrok-id].ngrok-free.dev/webhook`) should be pasted into your Dialogflow fulfillment settings.

### 7. Interact with the Chatbot

You can interact with the chatbot through Dialogflow once the webhook is configured. Example queries include:

*   "Show me horror games"
*   "I want to play RPG"
*   "Recommend games like Resident Evil 6"
*   "I like Octopath Traveler"


## Project Structure

*   `Final Project.py`: (Mentioned as the source of the recommendation engine setup, but not included in this notebook's content.)
*   `app.py`: (Conceptually, the Flask application logic is defined within the notebook's cells for the chatbot.)

## Troubleshooting

*   If ngrok connection fails, ensure your `NGROK_TOKEN` is correct and you have an active ngrok account.
*   If game recommendations are not found, check the game name for typos or try a more common title.
*   For Dialogflow issues, verify the webhook URL is correctly configured, and the intent names match those expected by the Flask app (`Default Welcome Intent`, `RecommendGames`).
*   If Dialogflow does not show the chat, please run the `Steam_Chatbot_Colab.ipynb` again to reconnect.


## References
*   Kozyriev, A. (2023). Game recommendations on Steam [Dataset]. Kaggle. https://www.kaggle.com/datasets/antonkozyriev/game-recommendations-on-steam
*   Karkin. (n.d.). Game recommendation system [Notebook]. Kaggle. https://www.kaggle.com/code/karkin/game-recommendation-system/notebook
*   Thakur, S. (n.d.). Steam game recommendation engine [Notebook]. Kaggle. https://www.kaggle.com/code/thakursankalp/steam-game-recommendation-engine
