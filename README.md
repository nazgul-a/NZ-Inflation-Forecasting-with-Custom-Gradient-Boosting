# 📈 NZ Inflation Forecasting with Custom Gradient Boosting

## 🌟 Project Overview  
This project focuses on **implementing Gradient Boosting from scratch** and applying it to the task of **forecasting CPI inflation in New Zealand**.  
The work highlights not only forecasting performance but also a **deep dive into how ensemble methods work step by step**, including loss functions, weak learners, learning rate schedules, and early stopping.

I then compared my custom boosting implementation against **XGBoost, LightGBM, and CatBoost**, using hyperparameter tuning to evaluate how close the manual implementation can get to state-of-the-art methods.

---

## 🔑 Key Skills Demonstrated
- **Manual implementation** of Gradient Boosting  
- Experimentation with **loss functions** (MSE, MAE, Huber)  
- Exploration of **weak learners** (decision stumps, linear regression, KNN)  
- Design of **learning rate schedules** and **early stopping**  
- **Feature engineering** with lagged variables & SHAP-based selection  
- Benchmarking against **XGBoost, LightGBM, CatBoost, and sklearn GB**  
- Hands-on **hyperparameter tuning** for boosting algorithms  

---

## 📊 Results in Brief
- Custom Gradient Boosting achieved its **best test MSE ≈ 1.02** with a tuned setup.  
- Feature engineering (lagged CPI + exogenous features) was essential for performance.  
- Custom weak learners and loss variations had limited impact compared to model design.  
- State-of-the-art libraries (XGBoost, LGBM, CatBoost) were **faster and more stable**, but the custom implementation proved highly educational and competitive in some settings.  

---

## 📄 Full Analysis  
See the complete report with code and plots here: **[analysis.md](NZ-Inflation-Forecasting-with-Custom-Gradient-Boosting/NZ-Inflation-Forecasting-with-Custom-Gradient-Boosting.md)**  

---

