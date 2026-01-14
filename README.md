# Spam Email Detection Project

This project implements a **spam email classifier** using Python and scikit-learn.  
It classifies emails as **spam** or **ham (not spam)**.

## Files
- `spam_email_detection.ipynb` – Jupyter notebook with implementation and evaluation
- `spam.csv` – dataset containing email text and labels

## Model
- Naive Bayes classifier using `CountVectorizer` for text features
- Evaluated with **accuracy, precision, recall, and F1-score**

## How to Run
1. Open `spam_email_detection.ipynb` in Jupyter Notebook
2. Run all cells sequentially
3. Add new emails in the test section to see predictions

## Example Usage
```python
emails = ["Win a free iPhone now!", "Are we meeting tomorrow?"]
emails_vec = vectorizer.transform(emails)
predictions = model.predict(emails_vec)
print(predictions)  # 1=spam, 0=ham