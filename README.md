# 🏥 Healthcare Appointment No-Show Analysis & Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn">
  <img src="https://img.shields.io/badge/PowerBI-F2C811?style=for-the-badge&logo=Power%20BI&logoColor=black" alt="Power BI">
</p>

---

## 📑 Table of Contents
- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Dataset Information](#-dataset-information)
- [Project Workflow](#-project-workflow)
- [Data Analysis Process](#-data-analysis-process)
- [Machine Learning Model](#-machine-learning-model)
- [Model Performance](#-model-performance)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)
- [Future Improvements](#-future-improvements)

---

## 📌 Project Overview
Missed medical appointments create critical inefficiencies in healthcare systems, leaving doctors idle, increasing waiting times for others, and wasting vital medical resources. This project analyzes **110,000+ hospital appointment records** to identify the core factors driving patient absenteeism. 

By building a **Decision Tree Classifier**, this project predicts high-risk "no-shows" before they happen. Furthermore, the findings are translated into an **interactive Power BI dashboard**, empowering hospital administrators with data-driven decision-making to optimize scheduling and resource allocation.

---

## 🎯 Objectives
* Analyze historical patterns in patient attendance.
* Identify the key logistical and clinical factors influencing missed appointments.
* Build a Machine Learning model to classify high-risk appointments.
* Create a dynamic Power BI dashboard for real-time healthcare administration support.

---

## 🗂 Dataset Information
The dataset (`KaggleV2-May-2016.csv`) contains historical scheduling logs encompassing 81 unique hospital neighborhoods.

* **Patient Demographics:** Age, Gender.
* **Health Conditions:** Hypertension, Diabetes, Alcoholism, Handicap.
* **Appointment Logistics:** Scheduled Day, Appointment Day, Neighborhood.
* **Interventions:** SMS Reminders sent.
* **Target Variable:** `No-show` (Whether the patient attended or missed the appointment).
* **Total Records Analyzed:** ~110,527 appointments.

---

## 🔄 Project Workflow
1. **Data Cleaning and Preprocessing**
2. **Exploratory Data Analysis (EDA)**
3. **Feature Engineering**
4. **Machine Learning Model Training**
5. **Model Evaluation**
6. **Dashboard Creation in Power BI**
7. **Business Insights Generation**

---

## 🔎 Data Analysis Process

### 1️⃣ Data Cleaning & Engineering
* **Temporal Features:** Converted raw date strings to calculate a critical new feature: `WaitDays` (Lead time between scheduling and the actual appointment).
* **Categorical Encoding:** Applied One-Hot Encoding to 81 Neighborhoods and appointment Weekdays to prepare the data for the machine learning algorithm.
* **Anomaly Removal:** Cleaned logical errors, such as records with negative Age values or negative wait times (scheduled after the appointment).
* **Final Feature Count:** Processed the dataset into 95 distinct columns for modeling.

### 2️⃣ Exploratory Data Analysis (EDA)
Key analyses performed:
* **The "Wait Time" Correlation:** Analyzing how increased lead time affects attendance.
* **The "SMS Paradox":** Evaluating why patients who received an SMS still had high no-show rates (often due to long wait times).
* **Clinical Profiling:** Investigating the attendance behavior of patients with chronic conditions (Hypertension, Diabetes).

---

## 🤖 Machine Learning Model
The project deployed a **Decision Tree Classifier**. This specific algorithm was selected for its high interpretability in healthcare settings, allowing medical staff to easily understand the logic behind why a patient is flagged as high-risk.

* **Training Strategy:** The data was partitioned, and class-weighting was applied to handle the natural dataset imbalance (~80% Show vs ~20% No-Show).
* **Testing:** The model was evaluated against a test set of **22,106 unseen records**.

---

## 📊 Model Performance

| Metric | Score | 
| :--- | :--- | 
| **Overall Accuracy** | 80.17% | 
| **Precision (Predicting No-Shows)** | 58% | 

*Note: The model optimization prioritized catching high-risk appointments to allow for proactive administrative intervention.*

---

## 📊 Power BI Dashboard
The project includes an interactive Power BI dashboard (`projectEle.pbix`) designed as a decision-support tool.

### Key Visual Views:
1. **Appointment Overview:** Displays overall appointment statistics, total no-shows, and the direct impact of waiting time on attendance.
2. **Intervention Analysis:** Explores the effectiveness of SMS reminders against different wait-day buckets.
3. **Patient Behavior Analysis:** Visualizes attendance trends segmented by age groups, specific weekdays, and chronic health conditions.

---

## 📈 Key Insights
* **The Dominance of Wait Time:** Long waiting times between booking and the actual appointment are the single largest driver of no-shows. As wait days increase beyond a week, the probability of absenteeism rises sharply.
* **The SMS Timing Issue:** Simply sending an SMS is not a silver bullet. SMS reminders are often associated with long-wait appointments, which carry an inherently high risk. The *timing* of the reminder is crucial.
* **Clinical Reliability:** Patients with chronic conditions (like Hypertension and Diabetes) display unique attendance patterns, often requiring specialized communication workflows.

---

## 💡 Recommendations
* **Strategic Overbooking:** Utilize the model's prediction scores to safely overbook slots flagged as high-risk for a no-show, minimizing doctor idle time.
* **Optimize SMS Timing:** Adjust the automated reminder system to send SMS notifications closer to the appointment date (e.g., 24-48 hours prior) rather than weeks in advance.
* **Targeted Follow-ups:** Implement manual phone calls for high-risk patients, particularly those with chronic diseases who are crucial to retain for continuous care.

---

## 🛠 Technologies Used
* **Python**
* **Pandas** (Data manipulation and cleaning)
* **Scikit-Learn** (Decision Tree modeling, train-test splitting, metrics calculation)
* **Power BI** (Data visualization and dashboarding)

---

## 📁 Project Structure
```text
Healthcare-NoShow-Prediction/
│
├── README.md
├── KaggleV2-May-2016.csv          # Raw Dataset
├── appointment_predictions.csv    # Final model output file
├── projectEle.pbix                # Power BI Dashboard file
├── Healthcare_NoShow_Report.pdf   # Full project documentation
└── PROJECT_OUTPUT.pdf             # Terminal output and evaluation metrics logs

🚀 Future Improvements

Advanced Ensembles: Implement models like Random Forest or XGBoost to improve precision in minority class prediction.
API Deployment: Package the prediction model as a Flask/FastAPI service for real-time integration with live Electronic Health Record (EHR) systems.
Time-Series Analysis: Incorporate seasonal trends to track how attendance changes during specific times of the year.

👨‍💻 Author
Panchasara Prashant Computer Engineering Student | Interested in Data Analytics, Machine Learning, and Business Intelligence.
