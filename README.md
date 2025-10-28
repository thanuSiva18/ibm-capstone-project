📊 Analysis of Global Developer Trends
(IBM Data Science Capstone Project)

This repository contains a comprehensive data science project developed for the IBM Data Science Capstone Program, focused on exploring and analyzing the global software developer landscape using data from the Stack Overflow Annual Developer Survey.

The project demonstrates the end-to-end data science lifecycle — from data collection, cleaning, and wrangling to advanced exploratory data analysis (EDA) and visualization, uncovering key insights on developer compensation, experience, education, and demographics.

✨ Key Features & Analysis

End-to-End Data Pipeline:
Complete implementation of the data science process — from raw data to final visualization.

Robust Data Cleaning:
Applied imputation for missing values and removed outliers in sensitive numeric fields (e.g., ConvertedComp, Age) using the Interquartile Range (IQR) method.

Exploratory Data Analysis (EDA):
Conducted detailed statistical summaries, distributions, and correlation analyses between key features.

Key Trend Visualizations:

Distribution of annual converted salaries

Relationship between age, experience, and total compensation

Educational level breakdown by gender

Comparison of average compensation across countries

🛠️ Technology Stack
Category	Tool	Description
Core Language	Python 3	Primary language for all data analysis tasks
Data Manipulation	Pandas	Data loading, cleaning, wrangling, and transformation
Numerical Computing	NumPy	Efficient array operations and statistical computations
Visualization	Matplotlib & Seaborn	Static, publication-quality visualizations
Environment	Jupyter / Google Colab	Interactive environment for analysis and documentation
📁 Project Structure
├── data_collection.ipynb   # Initial data loading and basic inspection
├── data_wrangling.ipynb    # Advanced cleaning, handling missing data, outlier removal (IQR)
├── EDA.ipynb               # Exploratory Data Analysis, statistical summaries, and plots
├── visualisation.ipynb     # Final, publication-ready visualizations
├── Dashboard.ipynb         # (Optional) Interactive dashboard prototype
├── README.md               # Project documentation
└── (Data File)             # Stack Overflow Survey CSV (not included due to size)

🚀 Getting Started
1. Prerequisites

Python 3.x

Jupyter Notebook or Google Colab

2. Install Dependencies

Install all required libraries:

pip install pandas numpy matplotlib seaborn

3. Data Acquisition

Download the Stack Overflow Annual Developer Survey dataset (e.g., 2020 or 2021 version) and place the CSV file in the project root directory.

4. Run the Notebooks

Execute the notebooks in sequence:

data_collection.ipynb

data_wrangling.ipynb

EDA.ipynb

visualisation.ipynb

(Optional) Explore Dashboard.ipynb for an interactive summary.

🙏 Acknowledgements

IBM — for providing the Capstone framework and mentorship.

Stack Overflow — for making the Developer Survey dataset publicly available.
