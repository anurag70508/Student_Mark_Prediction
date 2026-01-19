# Student_Mark_Prediction
🎓 Student Success Prediction Model

A Machine Learning project that predicts whether a student will Pass or Fail based on academic and lifestyle factors such as study hours, attendance, past scores, and sleep hours.
This project demonstrates a complete end-to-end ML pipeline including data preprocessing, feature scaling, model training, evaluation, and prediction.


---

📌 Project Overview

Educational institutions often want early insights into student performance.
This project uses Logistic Regression to classify students as Pass or Fail based on multiple factors.

🔍 Key Objectives

Analyze student performance data

Preprocess and encode categorical variables

Apply feature scaling

Train a classification model

Evaluate model performance

Predict results for new student inputs



---

🗂️ Dataset Description

The dataset contains 20 records with the following columns:

Column Name	Description

StudyHours	Number of hours studied per day
Attendance	Attendance percentage
PastScore	Previous academic score
Internet	Internet access (Yes / No)
SleepHours	Average sleep hours
Passed	Target variable (Yes / No)


📌 Target Variable: Passed
📌 Problem Type: Binary Classification


---

⚙️ Technologies Used

Python

Pandas & NumPy – Data handling

Matplotlib & Seaborn – Visualization

Scikit-Learn – Machine Learning

LabelEncoder

StandardScaler

Train-Test Split

Logistic Regression

Classification Metrics




---

🔄 Project Workflow

1. Load Dataset


2. Exploratory Data Analysis (EDA)


3. Data Cleaning


4. Label Encoding


5. Feature Scaling


6. Train-Test Split


7. Model Training


8. Model Evaluation


9. User Input Prediction




---

🧹 Data Preprocessing

✔ Missing Values

No missing values found in the dataset


✔ Encoding

Internet → Yes = 1, No = 0

Passed → Yes = 1, No = 0


✔ Feature Scaling

Standardization applied to:

StudyHours

Attendance

PastScore

SleepHours


Used StandardScaler to normalize features.


---

🤖 Model Used

Logistic Regression

Chosen because:

Suitable for binary classification

Easy to interpret

Works well with small datasets



---

📊 Model Evaluation

Classification Report

Accuracy: 100%

Precision: 1.00

Recall: 1.00

F1-Score: 1.00


⚠️ Note: High accuracy is due to a small dataset. Performance may vary on larger real-world data.

Confusion Matrix

Visualized using a heatmap to show:

True Positives

True Negatives

False Positives

False Negatives



---

🔮 Prediction Feature

The model allows users to input:

Study Hours

Attendance

Past Score

Sleep Hours


and predicts whether the student will Pass or Fail.

Example output:

Prediction Based on Input: Pass


---

📁 Project Structure

Student-Success-Prediction/
│
├── student_success_dataset.csv
├── student_prediction.py
├── README.md
└── requirements.txt


---

🚀 How to Run the Project

1️⃣ Clone the Repository

git clone https://github.com/your-username/student-success-prediction.git

2️⃣ Install Dependencies

pip install -r requirements.txt

3️⃣ Run the Script

python student_prediction.py


---

📌 Future Improvements

Use a larger real-world dataset

Add more features (stress level, assignments, etc.)

Try advanced models (Random Forest, SVM)

Deploy as a web app using Flask or Streamlit

Add cross-validation



---

🧠 Learning Outcomes

Hands-on experience with ML pipeline

Understanding of feature scaling

Logistic Regression implementation

Model evaluation techniques

Real-world prediction workflow



---

🙌 Acknowledgment

This project is built for learning and academic purposes, focusing on practical implementation of Machine Learning concepts.
