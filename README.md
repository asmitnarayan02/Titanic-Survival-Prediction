# 🚢 Titanic Survival Prediction

## 📌 Overview
This project applies machine learning techniques to predict passenger survival on the Titanic dataset.  
The dataset is available on [Kaggle Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic).  

The goal is to preprocess the dataset, train multiple models, and evaluate their performance using metrics beyond accuracy.

---

## ⚙️ Tech Stack
- **Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn  

---

## 🚀 Features
- Preprocessing:
  - Drop irrelevant columns
  - Encode categorical variables
  - Handle missing values
  - Scale numerical features
- Models implemented:
  - Decision Tree  
  - Random Forest  
  - Logistic Regression  
- Evaluation using:
  - Accuracy  
  - F1-score  
  - Confusion Matrix (heatmap)  
  - ROC Curve visualization  

---

## 📂 Project Structure
titanic-survival-prediction/
│── titanic_model.py         # Main code
│── requirements.txt         # Dependencies
│── README.md                # Project documentation
│── Titanic-Dataset.csv      # Dataset (download from Kaggle)
│── results/                 # Plots and outputs (confusion matrices, ROC curves)


---

## ▶️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/titanic-survival-prediction.git
   cd titanic-survival-prediction

2. Install dependencies:
   pip install -r requirements.txt

3. Download the dataset from Kaggle and place Titanic-Dataset.csv in the project folder.

4. Run the script:
   python titanic_model.py


📊 Results
Random Forest generally performs best with higher F1-score.

Confusion matrices are saved in results/ as PNG files.

ROC curves provide a visual comparison of model performance.

🔮 Future Improvements
Handle class imbalance with SMOTE or undersampling.

Experiment with advanced models like XGBoost or LightGBM.

Deploy as a web app using Flask or Streamlit.

👨‍💻 Author
Asmit Narayan  
B.Tech CSE, ITER Bhubaneswar