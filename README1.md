
# Seafood Cold-Chain Spoilage Prediction 

## Project Overview
This project addresses a critical challenge in the seafood logistics industry: **Product Spoilage**. By leveraging Machine Learning, we predict the `Spoilage Risk Score` based on environmental and operational data, enabling proactive decision-making to reduce food waste.

## Key Features & Innovations
- **Feature Engineering:** Developed custom metrics like `Temp_Abuse_Index` and `Protection_Ratio` to capture cumulative thermal stress.
- **Dimensionality Reduction:** Utilized **PCA** for 2D visualization of complex logistics data.
- **Explainable AI:** Provided feature importance analysis to identify that "Temperature Excursion Hours" is the primary driver of risk.

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-Learn, Seaborn, Matplotlib.

## Model Performance
The **Linear Regression** model outperformed complex ensembles due to the linear nature of the cold-chain constraints, achieving an **R² Score of 0.865**.

## How to Run
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`.
3. Run the Jupyter Notebook: `jupyter notebook notebooks/solution.ipynb`.