# Netflix Movies and TV Shows Data Analysis

A comprehensive data analysis portfolio project analyzing Netflix's content library using Python, Pandas, and data visualization libraries.

## 📊 Project Overview

This project performs exploratory data analysis (EDA) on Netflix's movies and TV shows dataset to uncover insights about content distribution, geographic trends, genre preferences, and growth patterns.

## 📁 Dataset Description

The dataset contains information about Netflix titles with the following columns:
- **show_id**: Unique identifier
- **type**: Movie or TV Show
- **title**: Title of the content
- **director**: Director name
- **cast**: Main cast members
- **country**: Country of production
- **date_added**: Date added to Netflix
- **release_year**: Original release year
- **rating**: Content rating (PG, R, TV-MA, etc.)
- **duration**: Duration in minutes (movies) or seasons (TV shows)
- **listed_in**: Genres/categories
- **description**: Brief description

## 🛠️ Tools Used

- **Python 3.11+**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **Jupyter Notebook** - Interactive development environment

## 📈 Analysis Performed

### 1. Data Loading
- Loaded dataset using Pandas
- Displayed dataset shape and structure
- Examined column information

### 2. Data Cleaning
- Handled missing values in director, cast, and country columns
- Removed duplicate entries
- Converted date_added to datetime format
- Created year_added column for temporal analysis

### 3. Exploratory Data Analysis
- Analyzed Movies vs TV Shows distribution
- Identified top 10 content-producing countries
- Discovered most popular genres
- Tracked content additions over years
- Calculated average movie duration

### 4. Data Visualization
- **Pie Chart**: Movies vs TV Shows distribution
- **Bar Chart**: Top 10 countries producing content
- **Line Chart**: Netflix content growth over time
- **Bar Chart**: Most popular genres

## 🚀 How to Run

### Prerequisites
```bash
Python 3.11 or higher
pip (Python package manager)
```

### Installation Steps

1. **Clone or download the project**
```bash
cd Netflix-Analysis
```

2. **Install required packages**
```bash
pip install -r requirements.txt
```

3. **Launch Jupyter Notebook**
```bash
jupyter notebook
```

4. **Open the notebook**
- Navigate to `Netflix_Analysis.ipynb`
- Run all cells (Cell → Run All)

## 📊 Key Insights

### Content Distribution
- Movies constitute approximately **66%** of Netflix's content
- TV Shows make up **34%** of the library

### Geographic Trends
- **United States** leads in content production
- Strong presence from **India, United Kingdom, and South Korea**
- Content from **100+ countries** available

### Content Growth
- Exponential growth from **2015 to 2020**
- Peak content additions around **2019-2020**
- Recent stabilization in growth rate

### Genre Analysis
- **International Movies** and **Dramas** dominate
- Strong presence of **Documentaries** and **Stand-Up Comedy**
- Diverse genre mix catering to global audiences

### Movie Duration
- Average movie duration: **~105 minutes**
- Aligns with standard feature film length

## 💼 Resume Points

✅ **Conducted comprehensive exploratory data analysis** on Netflix dataset containing 8,000+ titles using Python and Pandas, identifying key trends in content distribution, geographic production, and genre preferences

✅ **Performed data cleaning and preprocessing** including handling missing values, removing duplicates, and feature engineering (datetime conversion, year extraction), ensuring 100% data quality for analysis

✅ **Created 4+ professional visualizations** using Matplotlib and Seaborn (pie charts, bar charts, line graphs) to communicate insights on Movies vs TV Shows distribution, top content-producing countries, and Netflix growth trends

✅ **Delivered actionable insights** revealing that Movies constitute 66% of Netflix content, United States leads in production, and content additions peaked in 2019-2020, demonstrating strong analytical and storytelling skills

## 📂 Project Structure

```
Netflix-Analysis/
│
├── data/
│   └── netflix_titles.csv          # Dataset
│
├── Netflix_Analysis.ipynb           # Main Jupyter Notebook
├── requirements.txt                 # Python dependencies
└── README.md                        # Project documentation
```

## 📧 Contact

**Author**: [Your Name]  
**Email**: [Your Email]  
**LinkedIn**: [Your LinkedIn]  
**GitHub**: [Your GitHub]

## 📝 License

This project is for educational and portfolio purposes.

---

**Note**: For the complete Netflix dataset (8000+ titles), download from [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
