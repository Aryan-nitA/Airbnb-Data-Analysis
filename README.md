Airbnb Data Analysis — Python Project
📘 Project Overview

This project performs an exploratory data analysis (EDA) on Airbnb listing data to understand patterns in pricing, availability, host behavior, and customer engagement.
Using Python as the primary tool, the project focuses on transforming raw data into meaningful insights that can guide strategic decisions in the hospitality and tourism sector.

🎯 Objectives

Identify key factors affecting Airbnb pricing.

Analyze host activity and listing distribution across locations.

Visualize review trends, availability, and room type preferences.

Derive actionable insights for optimizing listings and occupancy rates.

🧠 What I Used (Python-Focused)

This project was entirely built using Python for data handling, cleaning, visualization, and reporting.

🐍 Core Python Libraries
Category	Library	Purpose
Data Manipulation	pandas, numpy	For cleaning, transforming, and summarizing datasets
Visualization	matplotlib, seaborn	For generating charts such as bar plots, heatmaps, boxplots, and histograms
Statistical Analysis	scipy, statsmodels	For correlation and descriptive analysis
Jupyter Notebook	notebook, nbconvert	For interactive coding and PDF/HTML report generation
File Handling & Export	os, csv	For managing datasets and exporting results
📊 Data Overview

Dataset Source: Airbnb public dataset (via Kaggle or InsideAirbnb)

Entries: Thousands of property listings

Features Include:

Listing ID, Name, Host Name

Neighborhood, Latitude & Longitude

Room Type

Price, Minimum Nights, Number of Reviews

Availability over the year

🔧 Data Cleaning Steps

Handled missing values and removed duplicate rows.

Converted columns (like price and availability) to numeric types.

Removed outliers using IQR and logical thresholds.

Feature engineering:

price_per_night

reviews_per_month

availability_ratio

📈 Exploratory Data Analysis (EDA)
Key Visualizations:

Distribution of room types and average prices

Price trends by neighborhood

Correlation heatmap between numerical variables

Review patterns over time

Availability vs price scatter plots

Insights:

Entire homes/apartments are the most common listings and have the highest average price.

Neighborhood location strongly influences pricing.

High availability → lower prices (supply-demand pattern).

Listings with consistent reviews tend to perform better.

📂 Project Structure
📁 Airbnb-Data-Analysis
├── data/                     # Raw and cleaned datasets
├── notebooks/                # Jupyter notebooks for data analysis
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   └── 03_visualizations.ipynb
├── visuals/                  # Exported plots and graphs
├── reports/
│   └── airbnb-project.pdf    # Final analysis report
└── README.md                 # Project documentation

⚙️ How to Run the Project

Clone the repository

git clone https://github.com/<your-username>/Airbnb-Data-Analysis.git
cd Airbnb-Data-Analysis


Install dependencies

pip install -r requirements.txt


Example requirements.txt:

pandas
numpy
matplotlib
seaborn
scipy
statsmodels
jupyter
nbconvert


Run the notebooks

jupyter notebook
# or
jupyter lab


Generate the final PDF report

jupyter nbconvert --to webpdf --execute notebooks/02_exploratory_analysis.ipynb

📄 PDF Viewing Note

If GitHub shows an error like

“Error rendering embedded code — Invalid PDF”
you can still view it by downloading the file locally.

Right-click → Save link as…

Open in your default PDF viewer.

If needed, re-export from Jupyter using:

jupyter nbconvert --to pdf --execute notebooks/02_exploratory_analysis.ipynb

🚀 Future Enhancements

Integrate machine learning to predict listing prices.

Create an interactive dashboard with Streamlit or Power BI.

Include geospatial analysis using folium or plotly.
