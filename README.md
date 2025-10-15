
# Music Recommendation System

A comprehensive music recommendation system built with Python that implements multiple machine learning approaches to suggest songs based on user preferences and song characteristics.

## 🎵 Project Overview

This project demonstrates three different recommendation algorithms:
1. **Content-Based Filtering**: Recommends songs based on metadata (genre, artist, album)
2. **Audio-Based Filtering**: Uses audio features (danceability, energy, valence, etc.)
3. **Hybrid Approach**: Combines both methods for more accurate recommendations

## 🛠️ Technologies Used

- **Python 3.7+**
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **scikit-learn**: Machine learning algorithms (TF-IDF, cosine similarity)
- **matplotlib & seaborn**: Data visualization
- **StandardScaler**: Feature normalization

## 📁 Project Structure
music-recommendation-project/  
├── music_recommender_system.ipynb  
├── README.md 
└── requirements.txt 


## 📊 Features

### Dataset
- **1000 sample songs** with realistic attributes
- **Audio features**: danceability, energy, valence, acousticness, etc.
- **Metadata**: track names, artists, genres, popularity scores
- **Diverse genres**: pop, rock, jazz, classical, hip-hop, electronic, country, blues

### Algorithms Implemented

#### 1. Content-Based Filtering
- Uses TF-IDF vectorization on song metadata
- Calculates cosine similarity between songs
- Recommends songs with similar genre/artist/album

#### 2. Audio-Based Filtering
- Analyzes audio features using StandardScaler
- Finds songs with similar audio characteristics
- Considers danceability, energy, valence, and other features

#### 3. Hybrid Recommendations
- Combines content-based and audio-based approaches
- Uses weighted scoring (default: 50% content, 50% audio)
- Provides balanced and diverse recommendations
