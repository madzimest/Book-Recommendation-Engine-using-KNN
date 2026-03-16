# Book Recommendation Engine using K‑Nearest Neighbors

![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Latest-orange)
![License](https://img.shields.io/badge/license-MIT-green)

<p align="center">
  <img src="The_Queen_of_the_Damned__Vampire_Chronicles__Paperback__.png" alt="Book Recommendations" width="70%"/>
  <br>
  <em>Top 5 similar books for "The Queen of the Damned" with cosine distances</em>
</p>



## Overview

This project implements a **book recommender system** using the **K‑Nearest Neighbors (KNN)** algorithm on the [Book-Crossings dataset](http://www2.informatik.uni-freiburg.de/~cziegler/BX/). The dataset contains 1.1 million ratings (1–10 scale) of 270,000 books by 90,000 users.

The goal is to create a function `get_recommends(book_title)` that returns the **five most similar books** to a given title, along with their cosine distances. The solution is built in a Jupyter Notebook (compatible with Google Colab) and passes the test provided by freeCodeCamp.

## Features

- Filters out **users with fewer than 200 ratings** and **books with fewer than 100 ratings** to ensure statistical significance.
- Constructs a user‑item matrix (books × users) with ratings, filling missing entries with 0.
- Uses `sklearn.neighbors.NearestNeighbors` with **cosine distance** to find similar books.
- Returns recommendations sorted by distance (descending) in the exact format required by the challenge.
- Includes a professional **visualization** of the top 5 recommendations.

## Getting Started

### Prerequisites
- Python 3.7+
- Libraries: `numpy`, `pandas`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`

### Installation & Usage

1. **Clone the repository**  
   ```bash
   git clone https://github.com/your-username/book-recommendation-knn.git
   cd book-recommendation-knn
