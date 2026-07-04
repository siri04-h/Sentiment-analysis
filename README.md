# Sentiment Analysis Using Machine Learning

A Flask-based web application that predicts whether a movie review is **Positive** or **Negative** using a Machine Learning model trained on the IMDB Movie Reviews dataset.

---

## Project Overview

This project uses Natural Language Processing (NLP) and Machine Learning to analyze the sentiment of movie reviews. Users can enter a review through a web interface, and the application predicts whether the review expresses a positive or negative sentiment.

---

## Features

- Predicts movie review sentiment
- Simple and user-friendly web interface
- Built using Flask
- Machine Learning model trained with Scikit-learn
- Text preprocessing using CountVectorizer
- Fast prediction results

---

## Technologies Used

- Python
- Flask
- Scikit-learn
- Pandas
- NumPy
- HTML
- CSS
- Pickle

---

## Project Structure

```
Sentiment-analysis/
│
├── static/
│   └── style.css
│
├── templates/
│   └── index.html
│
├── app.py
├── train.py
├── model.pkl
├── vectorizer.pkl
├── IMDB Dataset.csv
├── README.md
└── requirements.txt
```

## Dataset

This project uses the **IMDB Movie Reviews Dataset**, which contains movie reviews labeled as either:

- Positive
- Negative

The dataset is used to train the sentiment analysis model.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/siri04-h/Sentiment-analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd Sentiment-analysis
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

If you do not have a requirements.txt file, install the required libraries manually:

```bash
pip install flask pandas numpy scikit-learn
```

---

## Running the Application

Start the Flask application by running:

```bash
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000/
```

---

## Model Training

To retrain the model using the dataset, run:

```bash
python train.py
```

This will generate:

- `model.pkl`
- `vectorizer.pkl`

---

## How It Works

1. The user enters a movie review.
2. The review is converted into numerical features using CountVectorizer.
3. The trained machine learning model predicts the sentiment.
4. The application displays the result as either **Positive** or **Negative**.

---
## Author

**Siri Halegouda**

GitHub: https://github.com/siri04-h

---

## License

This project is developed for educational and learning purposes.
