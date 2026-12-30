# Emotion Classification Using NLP

## Project Overview
This project focuses on classifying human emotions from textual data using Natural Language Processing (NLP) and Machine Learning techniques. The main objective is to preprocess text, convert it into numerical features, and build machine learning models to predict emotions.

## Dataset
The project uses a text dataset named `train.txt`, containing text samples and their corresponding emotion labels.

## Project Approach

1. **Data Loading:** Load the text dataset using Pandas.
2. **Data Cleaning:** Check for missing values and prepare the dataset.
3. **Text Preprocessing:**
   - Convert text into lowercase.
   - Remove punctuation.
   - Remove numbers.
   - Remove emojis and non-ASCII characters.
   - Remove English stopwords.
4. **Train-Test Split:** Divide the dataset into 80% training and 20% testing data.
5. **Feature Extraction:**
   - Bag of Words (BoW)
   - TF-IDF
6. **Model Building:** Train and evaluate different machine learning models.
7. **Model Evaluation:** Compare model accuracy to identify the best-performing approach.

## Machine Learning Models

- Multinomial Naive Bayes with Bag of Words
- Multinomial Naive Bayes with TF-IDF
- Logistic Regression with TF-IDF

## Model Performance

| Model | Accuracy |
|---|---:|
| Naive Bayes + Bag of Words | 76.81% |
| Naive Bayes + TF-IDF | 66.09% |
| Logistic Regression + TF-IDF | 86.28% |

**Best Performing Model:** Logistic Regression with TF-IDF achieved the highest accuracy of 86.28%.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- Jupyter Notebook

## Conclusion

This project demonstrates how NLP techniques can be used to process textual data and classify emotions. Among the tested approaches, Logistic Regression with TF-IDF achieved the best accuracy of 86.28%. This project helped explore text preprocessing, feature extraction, and machine learning for emotion classification.