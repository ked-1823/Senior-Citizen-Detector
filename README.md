# Senior Citizen Detection from Video

## Description
This project detects people in video footage and predicts their **age** and **gender**. If a person is **60 years or older**, they are marked as a **senior citizen**, and their details (Age, Gender, Timestamp) are stored in a CSV file. Useful for malls, stores, or public spaces for senior citizen analytics.

The project includes:
- A **Keras model** trained for age and gender prediction.
- An **OpenCV-based detection notebook** for processing videos.
- Code for saving detected senior citizen data into a CSV file.

---

## Repository Structure
├── age_gender_model.keras # Trained Keras model

├── model_training.ipynb # Notebook to train the age-gender model

├── detect_seniors.ipynb # Notebook for OpenCV-based video detection

├── requirements.txt # Python dependencies

└── README.md # Project description
file names may varies


---

## Features
- Detect multiple faces in video frames.
- Predict **age** and **gender** using a trained CNN model.
- Identify **senior citizens (60+)** and log their information.
- Avoid duplicate detection of the same person in consecutive frames using embeddings.
- Save detection results to `senior_citizen_log.csv`.

---

## Setup

1. Clone the repository:
   ```bash
   git clone <your-repo-link>
   cd <repo-folder>
pip install -r requirements.txt

---

## Model Performance

### Gender Classification Metrics
- **Accuracy:** 0.8376
- **Precision:** 0.8319
- **Recall:** 0.8268
- **F1-score:** 0.8293

**Classification Report:**
           precision    recall  f1-score   support

       0       0.84      0.85      0.85      2478
       1       0.83      0.83      0.83      2263

accuracy                           0.84      4741





### Age Regression Metrics
- **MSE:** 92.197
- **MAE:** 6.718




