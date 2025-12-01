# Sentiment-analysist-and-modeling-on-HSR-game-review-on-playstore

This repository documents a complete data science project focused on understanding player sentiment from reviews of the game Honkai: Star Rail (HSR). The project goes beyond basic positive/negative classification by addressing common challenges in text data, such as class imbalance, and comparing traditional machine learning models with advanced embedding techniques.

Key Highlights
- Targeted Sentiment Classification: Building a robust model to classify the sentiment of HSR user reviews.

- Tackling Imbalance: Implementation of the SMOTE (Synthetic Minority Over-sampling Technique) method to ensure fair prediction across all sentiment classes.

- Model Comparison: An empirical comparison between classic models (Naive Bayes) and more complex algorithms (SVM) using modern feature extraction (Word2Vec).

- Key Findings: Discovering that the smoothed Naive Bayes model was the top performer after applying SMOTE, which is a valuable and specific insight for the project.

Methodology & Core Techniques
Our approach focuses on a clean pipeline from text data to a reliable classification model.
1.  Data & Preprocessing
    - The raw review text is cleaned using standard NLP techniques, including case folding, stop word removal, and tokenization. 
    - The notebook uses libraries like nltk for this.Word counts and term frequencies are analyzed, and a WordCloud is used for visual data exploration.
2. Feature Engineering & ModelingVectorization: 
    -Reviews are converted into numerical features using techniques like Word2Vec and likely others (e.g., TF-IDF).
    - Class Imbalance: To address the skewed distribution of sentiment classes, the SMOTE technique was applied to the training data.
    - Model Training and Comparison:
        - Multinomial Naive Bayes: The model was tested with varying smoothing parameters (alpha). The version with very low smoothing (alpha = 0.001) performed best after SMOTE.
        - Support Vector Machine (SVM): This model was tested but showed challenges. A key finding was that linear interpolation of Word2Vec vectors during the SMOTE process created synthetic "noise" that "blurred the decision boundary", causing the SVM to over-generalize and its performance to drop on real test data.
3. Evaluation
    - Model performance is primarily assessed using the F1-Score, which is a robust metric when dealing with imbalanced data, ensuring the model performs well across all classes.