# Movie Recommendation System

## Project Overview

This project was developed as Task 4 of the VirtualWorks AI & Machine Learning Internship. It implements a movie recommendation system using three different recommendation techniques to suggest relevant movies based on genre similarity, popularity, and user rating patterns.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab
- Cosine Similarity
- CountVectorizer

## Dataset

This project uses the synthetic practice dataset provided by VirtualWorks as an alternative to the MovieLens dataset.

| Attribute | Details |
|---|---|
| Total Movies | 640 |
| Total Users | 520 |
| Total Ratings | 41,866 |
| Number of Genres | 17 |
| Rating Scale | 0.5–5 stars |

The dataset contains fictional movie titles, users, and ratings in a MovieLens-compatible format.

**Dataset Credit:** VirtualWorks AI & Machine Learning Internship — Task 4 Practice Dataset.

The original MovieLens dataset was not used in this implementation.

## Recommendation Techniques

### 1. Content-Based Filtering

Movie genres were converted into numerical vectors using CountVectorizer. Cosine similarity was calculated between movie vectors to identify movies with similar genres.

The `recommend(title, n=5)` function returns the five most similar movies and handles unknown movie titles with a clear message.

### 2. Popularity-Based Recommendations

Movies were ranked according to their average user ratings, with rating count used as a secondary ranking criterion.

A minimum threshold of 30 ratings was selected to reduce the influence of movies receiving high average ratings from very few users.

### 3. Item-Based Collaborative Filtering

A movie-user ratings matrix containing 640 movies and 520 users was constructed.

Cosine similarity was applied to identify movies with similar user rating patterns, allowing recommendations across different genres.

## Example Outputs

### Content-Based Recommendations

Input: Hidden Harbours (2011)

| Recommended Movie | Similarity Score |
|---|---:|
| Broken Mirrors (1997) | 1.0000 |
| The Velvet Bazaar (2009) | 1.0000 |
| Echo of Old Town (2003) | 1.0000 |
| The Wild Station (1996) | 1.0000 |
| The Burning Echo (2013) | 1.0000 |

All five recommended movies share the Horror and Thriller genres with the input movie.

### Popularity-Based Recommendations

| Movie | Average Rating | Rating Count |
|---|---:|---:|
| The Burning Monsoon (2023) | 4.7500 | 38 |
| Pallavi and the Railway (2014) | 4.7045 | 66 |
| The Burning Station (2025) | 4.6395 | 43 |
| Quiet Bazaars (2007) | 4.6340 | 97 |
| Circus of Blue Hollow (2001) | 4.5645 | 124 |

### Collaborative Filtering Recommendations

Input: Hidden Harbours (2011)

| Recommended Movie | Similarity Score |
|---|---:|
| The Copper Kite (2018) | 0.3987 |
| Radhika and the Signal (2016) | 0.3852 |
| Echo of the Salt Flats (2013) | 0.3852 |
| Island of Mirpur (2023) | 0.3753 |
| Lucky Islands (1993) | 0.3705 |

## Testing and Evaluation

The recommendation system was tested using three different movie titles. The system also handled unknown movie titles successfully.

Content-based filtering produced genre-relevant recommendations, while collaborative filtering provided more diverse suggestions based on user rating patterns.

A similarity score of 1.0 represents identical genre vectors in the content-based approach, rather than guaranteed recommendation accuracy.

## Cold-Start Problem

The cold-start problem occurs when a recommendation system has insufficient information about new users or movies. Collaborative filtering struggles in these situations because it relies on existing user ratings. Content-based filtering and popularity-based recommendations can help address this limitation.

## How to Run

1. Download the `Movie_Recommendation_System.ipynb` notebook.
2. Open the notebook in Google Colab.
3. Obtain `movies.csv` and `ratings.csv` from the original VirtualWorks Task 4 project files.
4. Upload both CSV files to the Colab session.
5. Run all cells sequentially.
6. Enter a movie title to generate recommendations.

The original dataset files are not redistributed in this repository.

## Limitations

- The dataset contains synthetic movies and ratings.
- Content-based filtering relies primarily on movie genres.
- Missing ratings are represented as zeros in the collaborative filtering approach.
- Recommendation quality has not been quantitatively evaluated using held-out user interactions.

## Future Improvements

- Hybrid recommendation systems
- Additional movie features
- Personalized user profiles
- Precision@K and Recall@K evaluation
- Interactive recommendation interface

## Conclusion

This project demonstrates three approaches to movie recommendation: content-based filtering, popularity-based recommendations, and item-based collaborative filtering.

Each approach has distinct strengths and limitations. Combining these techniques could improve recommendation relevance, diversity, and personalization.

## Author

**S. Sanju Shree**

B.E. Computer Science and Engineering (Artificial Intelligence)

Sathyabama Institute of Science and Technology
