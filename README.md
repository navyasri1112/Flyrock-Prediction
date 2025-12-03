# Flyrock Prediction: Hybrid LSTM + Decision Tree Model

This project focuses on predicting **blast-induced flyrock** in surface mining using a **hybrid deep learning model** that combines **LSTM (Long Short-Term Memory)** and **Decision Tree** algorithms. The notebook contains full code, outputs, and a detailed workflow for reproducibility.

---

## Project Overview
Flyrock occurs when rock fragments are thrown far beyond the expected zone during blasting, posing **safety hazards, equipment damage, and injuries**.  
Traditional empirical methods fail to accurately predict flyrock due to **complex and nonlinear factors**.  

This project develops a **data-driven hybrid framework** to precisely predict **flyrock distance** and **throw range**, improving **mine safety** and **blast design efficiency**.

---

## Objectives
- Build and compare multiple ML and DL models (Decision Tree, KNN, LSTM) for flyrock prediction.  
- Develop a **hybrid LSTM + Decision Tree model** to capture both temporal sequences and nonlinear relationships.  
- Perform data-driven analysis of critical blasting parameters like burden, spacing, stemming length, charge per delay (CPD), hole depth, and rock characteristics.  
- Evaluate models using statistical metrics: **R², MSE, RMSE, MAE**.

---

## Novelty & Significance
- **Hybrid Model Approach:** Captures sequential patterns (LSTM) and nonlinear rules (Decision Tree) — a new approach for flyrock prediction.  
- **Safety Enhancement:** Helps engineers design safer blasts and reduce accidents.  
- **Efficiency Optimization:** Optimizes explosive usage, minimizes energy waste, and improves blasting performance.  
- **Data-Driven Decisions:** Moves from trial-and-error methods to predictive analytics using real field data.

---

## Dataset
- **Source & Location:** Moher & Moher-Amlohri Extension Coal Blocks, Singrauli District, Madhya Pradesh, India.  
- **Records:** 109 blasting records collected from field observations and operational logs.  
- **Input Features:** Hole Diameter, Number of Holes, Burden, Spacing, Stemming Height, Charge per Delay (CPD), Explosive Parameters, Total Explosive, Column Length.  
- **Target Variables:** Flyrock Distance, Throw Distance.

---

## Methodology
### Data Preprocessing
- Handled missing values.  
- Normalized data using **StandardScaler** / **MinMaxScaler**.  
- Selected the most relevant blasting parameters.  
- Adjusted data format for deep learning models like LSTM.

### Model Development
- **Decision Tree (DT):** Captures nonlinear relationships; interpretable rule-based model.  
- **K-Nearest Neighbors (KNN):** Predicts based on similarity with past data.  
- **Long Short-Term Memory (LSTM):** Captures sequential and temporal dependencies in blasting data.  
- **Hybrid Model (LSTM + DT):** Combines sequence learning and rule-based logic for maximum accuracy (**R² = 0.99**).

### Evaluation Metrics
- R², MSE, RMSE, MAE


## Applications
### Mine Safety Enhancement
- Predicts flyrock and throw distance before blasting.  
- Enables safer blast design, reducing injuries and accidents.

### Blast Design Optimization
- Helps select optimal blasting parameters (burden, spacing, CPD).  
- Improves fragmentation control, energy efficiency, and minimizes flyrock.  
- Shifts from trial-and-error to AI-based prediction.  

### Environmental & Structural Protection
- Prevents damage to nearby structures and equipment.  
- Controls air blast, vibration, and debris spread.  


## Tools & Technologies
- **Programming Language:** Python  
- **Libraries:** NumPy, Pandas, Scikit-learn, TensorFlow, Keras, Matplotlib, Seaborn  
- **Development Environment:** VS Code  
- **Models Implemented:** Decision Tree (DT), KNN, LSTM, Hybrid Model (LSTM + DT)  
- **Data Preprocessing:** Scaling (StandardScaler / MinMaxScaler), feature selection (PCA/GA)  
- **Validation:** 80% Training / 20% Testing split, model comparison via consistent metrics  


## How to Run
1. Clone the repository:
```bash
git clone https://github.com/navyasri1112/Flyrock-Prediction.git
2.Open flyrock.ipynb in Jupyter Notebook or VS Code.

3.Run all cells to see data preprocessing, model training, and predictions.
