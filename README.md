# House_Price_Prediction
# 🏠 House Price Prediction using Machine Learning

A Machine Learning project that predicts house prices based on various features such as location, square footage, number of bedrooms, and bathrooms. The project includes data preprocessing, exploratory data analysis (EDA), feature engineering, model building, and performance evaluation using multiple regression algorithms.

---

## 📌 Project Overview

This project focuses on predicting Bengaluru house prices using Machine Learning techniques.
The workflow includes:

* Data Collection
* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Outlier Detection & Removal
* Model Training
* Performance Evaluation
* Model Serialization using Pickle

The project compares multiple Machine Learning models and identifies the best-performing algorithm based on evaluation metrics.

---

## 🔄 Project Workflow

![Image](https://images.openai.com/static-rsc-4/c5ylBMFCUamB2oP9wpAPvLlN4pDmrNpHKs43aR0tY9Ds0KbvxugmsI3_-2nBQt1dEkE5vdGeUYq4fVuKKYM5N-4-ObrKfGJoWDrQE6pyQbngYexCYYe8YSYXJiSyxrwpAh--IuBQqnrfZAdybeopp1goVCrV_3yTi-fl5B_7dPTua-8LuwZW19vEkd4PzrmJ?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/2Ddbm3vNlPOXvcV_cvz3yNm6BDIigxPBXo9q1WcuIE_6afCOl9uwfUWtbwlU-bsAcN8gw3wnNAWokkUm0QRfhRpQkqwpt4d5xUrq_bpAfLNHkS3NZf8rM6FrMqbmuISQybRN3x8v94ZFHC3BxtkZy9CBIg2XdlV4W0zgOhDI3LdQBSCVR8HgV8daWK65feGI?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/M0zz5qzNFNsg70WMMgjvtl55xyusf1VdxW46rWP0CYTa21mDYCjuoWpUlCp8Gl9UfpeUvoV1PIHfry-hV89Zdv9IN8HuwpnoE0-Ipm6_HUhmXxvlUVLg0dEj2iGstCTxMa-2vCUHW-uBWF6Azj0elZLJFLnDRE_u75ykJYM_CjiBjR-d9OqDwfxhPsB8mK2T?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/BEJ9ok1TFYQfYQXuZio8lNQvSqeYrbCjlqHFOBc6Nt2EBG2Pu3QUAaVAdEF45MSga2G7ZolZNoA_etOPa4jvGPJNgIA6FPT_kv_bVakSxqbnGgMTy_T6rhI50nhhj3CL5kZlhsXf9b4pZenN2K5XPEIerwRSdKjhPfEzBxFE-Ft-gPO4aNoxa9kovtpfFHfG?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/soxiecG9ih35AUDrmGVD_qMuyIU0KaznXsu-aPjQBnVV1VWD0UBuy8scdPZasCHRbtVu0lYs1F2Og12TFAQD-QqUj-y8I7whD5PrTdwl8O95n0pxim2ytMCt18Mw5lStDUvxPj_J0AMk1M-S0WLF4N1S_-GkN123bTFw7igQkuXAVhgsm7LfFyjNk9jITguC?purpose=fullsize)

### Workflow Steps

1. Raw Data Collection
2. Data Cleaning & Structuring
3. Data Preprocessing
4. Exploratory Data Analysis (EDA)
5. Outlier Detection & Feature Engineering
6. Model Training & Testing
7. Prediction & Performance Evaluation

---

## 📊 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Pickle

---

## 🧠 Machine Learning Models Used

* Linear Regression
* Lasso Regression
* Ridge Regression
* Decision Tree Regressor
* Random Forest Regressor
* XGBoost Regressor
* Support Vector Regressor (SVR)

---

## 📂 Dataset Processing

The dataset was cleaned and preprocessed by:

* Removing unnecessary columns
* Handling missing values
* Converting range values into numerical format
* Feature extraction from size column
* Outlier removal based on price per square foot
* Location grouping for rare categories

The preprocessing and model training pipeline is implemented in the project source code. 

---

## 📈 Exploratory Data Analysis (EDA)

![Image](https://images.openai.com/static-rsc-4/jYJV6wzQ6TrhbiXY_oQSonplniZm9ZiefYvZWLvIVr37NDaR0wcvJZANf5HsgJh43VLaDq77pfEF3cjxMHciYfVTXYP_pWry61OPD0DKzyfOw4o9JZ1rcInVmiuzMN5S587RhB6eXwWSQXg5ywnkiG4N0FsuzoVP9dBROTYWF4EpKvZ2f8UjAONdCdW25yNR?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/7twStNGMLb0VmaJ3q-hHSyMsGTNJGownJ16i4kRGOkNSTZbRq5I13WCOasaiE4qNAmuElldvjbG-yOiFbAhxyCOIjRS1iaoNrO48ramF2UZfiJoKHT2rg1l72RPDEqkEh56I-69--hGxGtQ34tDvD2BDNX61vvw8dau2h-dwx9dnZ2h9Pgalws3TnXUeTCtt?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/nZsLypZD-2-eP8Jybm23I8W3YOy54aMaB4ARNyp6_yrRTd_eJltesSq6xp0CloMa6d86ex-Dj75ZK7Ucn8KjXaW3gKGhRp3upH7odZKB73r6j1SaGP5veQD6u4IrHXNQa7Tn4336OX0LDn_QX4kr94VGHBwJW33D8wXMVoyhq9DYQJtUGYS1ppTXIogZ1-9X?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/-rqXwXldfUFOlCHtvG4I302k8VdR4UvlpcA59dJaTPwuIySCVXbR13p_rMDwL7WTzegIWwtpdBHlMLnQqkc5UnCGT2LuzjTFmECsnK5mp9bdk6zb0-pL0CWnsGrwjcsIGAuLV0NKq_VAUgtxRK6ZP4Tb1sIAfBrKSJXTIFA_Gi0lJXtsIachFBpPU6yiY5wZ?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/nEfGQnegyAVt2_O8ULNNBdRS1jiMEMo44Y0Zy6wov0D8a2jPQr0Wcby_2EMPMtuNO-HkPRn2vQe6Hlb4fuHdE3auuYVCp5L7hM4y77TkGrFSX7PGQFkvCsZNa0Ue9mBj5bgFI9caD04Fsu-1sRZnXOYDwl7BqkI1dA1CAfZWLdKgrkJdaXjjaHuunrOLhO4Y?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/oSVfIYkAdPgShOo2ysR45_BoVzjDJ9iWUbszJuAa9E_Warog2jyFfUXfEFe033zF-Jjs3EWAsJZnjh9FIctzHMMHBAxhiqTVpLfYEw1LfTROt6iJkJGFLoO7pGyqSYuGtfZQZhQSk9qSDRa5RcZcOXeOccasxxXVb_wn9BlE8seTq23TxevJi_m6XtaneOqG?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/ptTH6c12cdH6WNeZQQ4BQELxftJad7WNyCJxuGALxEJZ9Tf_Dr1Yn0F9T988jG9u9BrFNN3u6uCO6Fn_mAUdytZKcGW3lNqI-XurT7dhIUsCzCRoOvWzP_1FiqmHBLwdFa02XT-UZmNpnlyQEUlmymfeJTembprqy96zgwqe7-Dyvz4gnieysuf7E22kzCdv?purpose=fullsize)

EDA was performed using:

* Scatter Plots
* Residual Plots
* Actual vs Predicted Graphs
* Model Comparison Metrics

---

## 📊 Model Evaluation Metrics

The models were evaluated using:

* R² Score
* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)

The best-performing model was selected based on the highest R² score. 

---

## 📁 Project Structure

```text
House_Price_Prediction/
│
├── Cleaned_data.csv
├── house_prediction_models.py
├── RidgeModel.pkl
├── README.md
├── Dockerfile
├── Jenkinsfile
│
└── Dataset/
```

---

## 🚀 Features

* Predicts house prices accurately
* Multiple ML model comparison
* Automated preprocessing pipeline
* Outlier handling
* Data visualization support
* Model saving using Pickle
* CI/CD support using Jenkins & Docker

---

## ⚙️ Future Enhancements

* Deploy as a Web Application
* Add Streamlit/Flask UI
* Improve model accuracy using Hyperparameter Tuning
* Integrate Real-time Dataset Updates
* Deploy using Cloud Platforms

---

## 📌 Conclusion

This project demonstrates the complete Machine Learning lifecycle, from raw data preprocessing to model deployment preparation. It highlights the importance of data cleaning, feature engineering, and model evaluation in building accurate predictive systems.

---

## 📎 Repository Information

Project Title: **House Price Prediction using Machine Learning** 

---

## 👨‍💻 Author

Developed as a Machine Learning & Data Analytics project for learning predictive modeling and real-world data analysis.
