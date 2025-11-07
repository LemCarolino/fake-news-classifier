
# 🧠 Fake News Classifier (NLP Project)

## 📖 Overview
This project builds a **Fake News Classifier** using Natural Language Processing (NLP) and Machine Learning.  
The model learns to detect whether a news article is **real** or **fake** based on its text content.

Dataset used: [Fake and Real News Dataset (Kaggle)](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset)

---

## 🎯 Goal
Train a machine learning model that can automatically classify news articles as **Fake (1)** or **Real (0)**.

---

## 🧩 Features
- NLP preprocessing (TF-IDF Vectorization)
- Logistic Regression and Naive Bayes Models
- Model evaluation using accuracy, confusion matrix, and classification report
- Custom text prediction (test your own news)
- Extendable: You can add new datasets to improve performance

---

## 🧠 Skills Demonstrated
- Text cleaning and feature extraction with **TF-IDF**
- **Supervised learning** (classification)
- Model evaluation and performance visualization
- Data handling using **pandas** and **scikit-learn**
- Real-world application of NLP

---

## 🗂️ Dataset Information
Dataset: **Fake and Real News Dataset**  
Contains two files:
- `True.csv` → Real news articles
- `Fake.csv` → Fake news articles

Each file includes:
| Column | Description |
|---------|--------------|
| title | Headline of the news |
| text | Full content of the article |
| subject | Topic (e.g., politics, world news) |
| date | Publication date |
| label | Added column (0 for Real, 1 for Fake) |

🕓 Year range: ~2015–2017 (mainly around the 2016 U.S. elections)

---

## 🪜 Steps to Reproduce

1. **Download the dataset**
   - From Kaggle: https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset
   - Extract `Fake.csv` and `True.csv` into a `data/` folder.

2. **Run the Jupyter Notebook**
   ```bash
   fake-news-classifier.ipynb
   ```

3. **Model Training Steps**
   - Load and label data
   - Split into train/test sets
   - Convert text to TF-IDF features
   - Train Logistic Regression model
   - Evaluate model accuracy and visualize results

4. **Test a Custom News Article**
   ```python
   new_news = ["Aliens land in Manila according to official report!"]
   new_tfidf = vectorizer.transform(new_news)
   pred = model.predict(new_tfidf)
   print("FAKE" if pred[0] == 1 else "REAL")
   ```

5. **Save Model for Future Use**
   ```python
   import joblib
   joblib.dump(model, 'fake_news_model.pkl')
   joblib.dump(vectorizer, 'tfidf_vectorizer.pkl')
   ```

---

## 📊 Results
| Metric | Description |
|---------|--------------|
| Accuracy | ~90% (varies depending on train/test split) |
| Confusion Matrix | Visualized with Seaborn |
| Classification Report | Shows precision, recall, F1-score |

---

## 🚀 Future Improvements
- Add more recent datasets (e.g., WELFake, LIAR, COVID-19 Fake News)
- Try advanced NLP models (e.g., BERT, RoBERTa)
- Build a Streamlit or Flask web app for live testing

---

## 💬 Example Resume Line
> Developed an NLP model detecting fake news with 90% accuracy using TF-IDF and Logistic Regression.

---

## 🧾 Requirements
See `requirements.txt` for dependencies:


---

## 👨‍💻 Author
**Lemuel Carolino**  
Computer Engineering Graduate | AI & ML Enthusiast  
