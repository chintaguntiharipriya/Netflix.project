# 🎬 Netflix Data Analysis Project

*A Data Analytics Project using Python, Pandas, and Data Visualization*

---

## 📌 Project Description

This repository contains an end-to-end analysis of the **Netflix content catalog**, exploring titles added up to 2021. The project utilizes **Python** and **Pandas** for data wrangling and **Matplotlib/Seaborn** for visual analysis.

The main objective is to understand Netflix's content strategy by uncovering content type trends, geographical contributions, release patterns, and providing actionable business insights.

The project includes:
- Dataset Cleaning & Exploration
- Univariate and Bivariate Analysis
- KPI extraction (e.g., content distribution)
- Visualizations of key trends
- Insights & business recommendations

---

## ⭐ Key Features

- ✔ In-depth analysis of **8,800+ titles** (Movies & TV Shows)
- ✔ Analysis of content type distribution (Movies vs. TV Shows)
- ✔ Geographic performance analysis (Top contributing countries)
- ✔ Time-series analysis of content release and addition trends
- ✔ Correlation analysis between release year and movie duration
- ✔ Identification of peak content addition months (seasonal trends)
- ✔ Visualizations of top ratings, directors, and genres
- ✔ Actionable insights supported by data visualizations

---

## 🧰 Tech Stack / Tools Used

| Tool | Purpose |
|------|---------|
| **Python (Pandas)** | Data cleaning, manipulation, and analysis |
| **Matplotlib / Seaborn** | Data visualization and plotting |
| **Jupyter/Colab** | Interactive coding environment |
| **CSV** | Primary data format |
| **PowerPoint / PDF** | Presentation and documentation of results |

---

## 📁 Folder Structure

📦 netflix-analysis
│
├── data/
│ └── netflix_titles.csv
│
├── notebooks/
│ └── Netflix.CS - Colab.ipynb
│
├── visualizations/
│ ├── content_type_distribution.png
│ ├── top_10_countries.png
│ └── monthly_additions_trend.png
│
├── presentation/
│ └── netflix.project.pptx
│
└── README.md

---

## ▶️ How to Run the Project

### **1. Clone the repository**
```bash
git clone [https://github.com/your-username/netflix-analysis.git](https://github.com/your-username/netflix-analysis.git)
cd netflix-analysis
2. Open the Analysis NotebookThe core analysis is performed in the Colab/Jupyter notebook.Open the file notebooks/Netflix.CS - Colab.ipynb to view or rerun the analysis.3. Run Python AnalysisExecute the cells in the notebook sequentially. The code will perform:Data Loading and Cleaning.Exploratory Data Analysis (EDA).Univariate and Bivariate Analysis.Visualization and Insight Extraction.4. View InsightsThe key findings are presented in the final sections of the notebook, and summarized in the Output Description section below.📄 Input Data FormatThe analysis is based on a standard Netflix titles dataset. Key columns used include:Column NameDescriptiontypeType of content (Movie or TV Show)titleName of the titlecountryCountry that produced the contentrelease_yearOriginal release year of the contentratingContent maturity rating (TV-MA, R, etc.)durationLength of the content (e.g., 90 min, 1 Season)date_addedDate the title was added to Netflix📤 Output DescriptionKPI ResultsMetricResultDominant Content TypeMovies (More than TV Shows)Peak Release Years2018–2019Most Popular RatingsTV-MA and TV-14Top Contributing CountryUnited StatesInsightsContent Strategy: Movies significantly outnumber TV shows in the current catalog.Geographical Focus: The United States and India are the primary contributors to Netflix's content, though India has a noticeably low TV show to movie ratio.Release Trend: Newer movies tend to have a shorter duration, evidenced by a negative correlation of $-0.20$ between release year and duration.Seasonal Trend: December is the peak month for adding new TV shows, likely targeting holiday viewership.🔁 Code Workflow ExplanationPythonRaw Data (netflix_titles.csv)

   ↓
Data Cleaning & Missing Value Imputation
   ↓
Univariate Analysis (Ratings, Release Year, Type)
   ↓
Bivariate Analysis (Country vs. Type, Year vs. Duration)
   ↓
Visualization of Trends
   ↓

Final Insights & Recommendations
Analysis Stages1️⃣ Data PreprocessingFilling missing director values with 'Unknown'.Converting date_added to datetime objects.2️⃣ Univariate AnalysisContent type distribution.Top content ratings.Timeline of content releases.3️⃣ Bivariate AnalysisCountry-wise content production.Monthly trends for adding content.Correlation analysis for movie duration.🧪 Example CommandsPython# Check content type distribution
df['type'].value_counts()

# Top 5 countries for content production
df['country'].value_counts().head(5)

# Calculate correlation between release year and movie duration (after extraction)
df[df['type'] == 'Movie'][['release_year', 'duration_minutes']].corr()
🖼 Screenshots (Placeholders)Add your visualizations under /visualizations and list them here.Content Type Distribution Bar ChartTop 10 Content Producing Countries Map/ChartMonthly Content Additions Trend Line Plot🚀 Future ImprovementsImplement NLP on the description column to extract genre themes and sentiment.Develop a basic Content-Based Recommendation System.Build an interactive dashboard using Streamlit or Tableau Public for wider accessibility.Conduct time-series forecasting on new content additions.📜 LicenseThis project is licensed under the MIT License.🙌 AcknowledgmentsSpecial thanks to the creators of the Netflix dataset.Feel free to contribute or raise issues in the repository!
