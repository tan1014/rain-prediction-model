# 🌧 Rain Prediction Model

This project focuses on predicting whether it will rain or not using real-world weather data and machine learning techniques.

---

## 📌 Problem Statement
Weather prediction is an important real-world problem. In this project, we aim to build a classification model that can predict the occurrence of rain based on various atmospheric conditions such as temperature, wind speed, and humidity-related features.

---

## ⚙️ Approach
- Collected and processed weather dataset  
- Performed data cleaning and handling of missing values  
- Applied feature engineering (hour, month, day, day of week)  
- Handled class imbalance in the dataset  
- Trained multiple machine learning models  
- Evaluated performance using appropriate metrics  

---

## 🤖 Models Used
- **Random Forest Classifier** (Primary model)
- **Logistic Regression** (for comparison)

---

## 📊 Results
| Model                | Accuracy |
|---------------------|----------|
| Random Forest       | 96%      |
| Logistic Regression | 94%      |

👉 Random Forest performed better as it captured non-linear relationships in the data and handled class imbalance more effectively.

---

## 📈 Key Insights
- Feature engineering significantly improved model performance  
- Random Forest handled minority class (rain) better than Logistic Regression  
- Accuracy alone is not sufficient — evaluation using precision, recall, and ROC-AUC is important  

---

## 🛠 Tech Stack
- Python  
- Pandas & NumPy  
- Scikit-learn  
- Matplotlib  
- Joblib  

---

## 🚀 How to Run
1. Open the Jupyter Notebook (`predict.ipynb`)  
2. Run all cells step-by-step  
3. Use the prediction function to test new inputs  

---

## 💡 Future Improvements
- Deploy the model using Flask / Streamlit  
- Improve performance using advanced models (XGBoost)  
- Add a user-friendly web interface  

---

## 👩‍💻 Author
Tanu Kumari