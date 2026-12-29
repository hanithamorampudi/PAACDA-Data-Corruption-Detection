# PAACDA: Data Corruption & Anomaly Detection

Django-based web application for detecting corrupted records and anomalies in tabular datasets using LOF, Isolation Forest, One-Class SVM, and a Hybrid Random Forest pipeline.

## Tech Stack
- Python, Django 3.2, SQLite
- NumPy, Pandas, Scikit-learn, Matplotlib

## Setup & Run
1. Create and activate `.venv`
2. `pip install -r requirements.txt`
3. `cd PAACDA`
4. `python manage.py migrate`
5. `python manage.py runserver 8001`
