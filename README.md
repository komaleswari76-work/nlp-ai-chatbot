# Flask NLP Intent-Based Chatbot

## Project Overview
A web-based chatbot developed using Python, Flask, Natural Language Processing (NLP), and Machine Learning. The chatbot processes user messages, identifies their intent, and generates an appropriate response.

## Technologies Used
- Python
- Flask
- Natural Language Toolkit (NLTK)
- Scikit-learn
- TF-IDF Vectorization
- Logistic Regression
- Matplotlib
- HTML, CSS and JavaScript (frontend, if applicable)

## Key Features
- Web-based chatbot interface using Flask
- Text preprocessing using tokenization, stopword removal and lemmatization
- TF-IDF feature extraction
- Intent classification using Logistic Regression
- Confidence-based response handling
- Model evaluation using accuracy, classification report and confusion matrix
- Saved trained model and vectorizer for chatbot predictions

## Project Structure
- `app.py` – Flask web application
- `chatbot.py` – Chatbot prediction and response logic
- `train.py` – Machine learning model training and evaluation
- `dataset/` – Intent training dataset
- `models/` – Saved machine learning model and TF-IDF vectorizer
- `templates/` – HTML templates

## Installation and Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/flask-nlp-intent-chatbot.git
   ```

2. Navigate to the project directory:
   ```bash
   cd flask-nlp-intent-chatbot
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Train the chatbot model if the saved model files are not included:
   ```bash
   python train.py
   ```

5. Run the Flask application:
   ```bash
   python app.py
   ```

6. Open your browser and visit:
   `http://127.0.0.1:5000/`

## Machine Learning Workflow
1. Load the intent dataset.
2. Preprocess text using NLTK.
3. Convert text into numerical features using TF-IDF.
4. Train a Logistic Regression classifier.
5. Evaluate model performance.
6. Save the trained model and vectorizer.
7. Use the trained model to predict user intents and generate responses.

## Author
Komaleswari Deva
