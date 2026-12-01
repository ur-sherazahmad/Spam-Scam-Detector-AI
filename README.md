# Spam & Scam Detector AI (English + Roman Urdu)

A bilingual Machine Learning classification web app that detects **Spam, Phishing, and Financial Scams** in both **English** and **Roman Urdu** (including local JazzCash, EasyPaisa, BISP, and parcel delivery scams).

## 🚀 Features
- **Bilingual Detection:** Trained on 5,500+ English SMS messages combined with a custom Roman Urdu scam & everyday conversation dataset.
- **Phrase-Level Intelligence:** Uses `TfidfVectorizer` with `ngram_range=(1, 2)` to catch multi-word scam patterns (e.g., *"benazir income"*, *"otp code"*, *"lucky draw"*).
- **Confidence Scoring:** Displays exact probability percentages alongside **SAFE** or **SPAM / SCAM** alerts.
- **Interactive Web UI:** Built with Gradio for instant message testing.

## 🛠️ Tech Stack
- **Python, Pandas, Scikit-Learn**
- **TF-IDF Vectorizer** (N-gram text feature extraction)
- **Multinomial Naive Bayes** (Text classification)
- **Gradio** (Web interface)

## 📂 Project Files
- `RomanUrduSpamDetect.ipynb` — Complete data preprocessing, model training, unseen testing, and Gradio UI notebook.
- `spam_detector_model.pkl` — Saved trained Multinomial Naive Bayes model.
- `tfidf_vectorizer.pkl` — Saved TF-IDF vectorizer for text transformation.

## ▶️ How to Run Locally
1. Install dependencies:
   ```bash
   pip install scikit-learn pandas joblib gradio
