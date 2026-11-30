# 🛡️ AI-Based Phishing & Pirated Streaming Scam Detector

An end-to-end machine learning and web automation application that detects phishing websites and pirated streaming scams in real time using URL heuristics, domain intelligence, and automated sign-in inspection workflows.

---

## 📋 Overview

Phishing attacks and pirated streaming scams frequently rely on deceptive URLs, newly registered domains, and fake login portals to harvest user credentials. This project combines machine learning classification with domain reputation checks and automated login inspection to evaluate suspicious links and flag potential threats before users interact with them.

---

## ✨ Key Features

- **Automated URL Feature Extraction (`feature_extractor.py`):** Extracts structural, lexical, and heuristic indicators (such as suspicious tokens, subdomain depth, URL length, and encoding patterns) from submitted URLs.
- **Domain Age & Reputation Cross-Verification:** Evaluates domain registration age and cross-checks online domain reputation signals to catch newly spun-up phishing and scam domains.
- **Automated Web Sign-In Inspection:** Simulates and inspects web login/sign-in workflows to detect deceptive credential-harvesting forms and suspicious redirect behavior.
- **Pirated Streaming Scam Detection:** Identifies fraudulent streaming portals and fake media-access pages alongside traditional phishing sites.
- **Dataset Generation Pipeline (`generate_dataset.py`):** Processes and labels raw URL records into structured feature vectors for model training and evaluation.
- **Real-Time ML Inference (`models/`):** Uses trained machine learning models achieving **~88% accuracy** to classify URLs as safe or malicious.
- **Interactive Web Interface (`app.py`, `templates/`, `static/`):** Provides a clean browser interface where users can submit any URL and immediately inspect risk predictions and diagnostic signals.
- **Deployment Ready (`Procfile`, `requirements.txt`):** Pre-configured for quick deployment on cloud hosting platforms.

---

## 🗂️ Project Structure

```text
phishing-detection-system/
├── data/                   # Raw and processed URL datasets
├── models/                 # Trained machine learning model artifacts
├── static/                 # CSS stylesheets, scripts, and frontend assets
├── templates/              # HTML templates for the web interface
├── app.py                  # Main Flask web application and prediction routes
├── feature_extractor.py    # URL heuristics, domain checks, and feature extraction
├── generate_dataset.py     # Dataset generation and feature labeling pipeline
├── requirements.txt        # Python dependencies
├── Procfile                # Process configuration for cloud deployment
└── README.md               # Project documentation
