# Student Performance Analysis using Python

## Project Overview

This project analyzes student academic performance using Python and data analysis libraries. The objective is to identify patterns, trends, and factors that influence student achievement through data cleaning, exploratory data analysis (EDA), statistical analysis, and data visualization.

The analysis helps educators and stakeholders better understand student performance and make data-driven decisions to improve learning outcomes.

---

## Objectives

* Perform data cleaning and preprocessing
* Analyze student performance data
* Conduct exploratory data analysis (EDA)
* Visualize trends and relationships between variables
* Identify factors affecting academic performance
* Generate meaningful insights through statistical analysis

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Project Structure

```text
Student-Performance-Analysis
│
├── data/
│   ├── student_performance.csv
│   └── processed_students.csv
│
├── notebooks/
│   └── Student_Analysis.ipynb
│
├── images/
│   └── charts_and_visualizations
│
├── src/
│   └── analysis.py
│
├── requirements.txt
└── README.md
```

---

## Dataset

The dataset contains information about students including:

* Gender
* Race/Ethnicity
* Parental Level of Education
* Lunch Type
* Test Preparation Course
* Math Score
* Reading Score
* Writing Score

---

## Data Preprocessing

The following preprocessing steps were performed:

* Loading dataset using Pandas
* Handling missing values
* Removing duplicate records
* Data validation and formatting
* Creating new features such as:

  * Total Score
  * Average Score
  * Grade Classification

---

## Exploratory Data Analysis (EDA)

The following analyses were conducted:

### Student Performance Distribution

* Distribution of Math Scores
* Distribution of Reading Scores
* Distribution of Writing Scores

### Performance Comparison

* Gender-wise Performance Analysis
* Lunch Type vs Academic Performance
* Parental Education vs Student Achievement
* Test Preparation Course Impact

### Correlation Analysis

Correlation matrices were generated to examine relationships among academic subjects.

Example finding:

* Math and Writing scores showed a strong positive correlation.
* Students performing well in one subject generally performed well in others.

---

## Visualizations

Several visualizations were created using Matplotlib and Seaborn:

* Histograms
* Bar Charts
* Boxplots
* Correlation Heatmaps
* Grade Distribution Charts

These visualizations help identify trends and outliers within the dataset.

## 📊 Data Visualization

### Grade Distribution Chart

![Grade Chart](images/grade_chart.png)

---

### Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

---

### Math Score Distribution

![Math Score Distribution](images/math_score_distribution.png)

---

### Average Score Boxplot

![Average Boxplot](images/average_boxplot.png)

---

### Gender Comparison

![Gender Comparison](images/gender_comparison.png)

---

### Average Score Distribution

![Average Score Distribution](images/average_score_distribution.png)
---

## Statistical Analysis

Statistical measures calculated include:

* Mean
* Median
* Standard Deviation
* Correlation Coefficients

These metrics provide insights into student performance patterns and variability.

---

## Key Findings

* Students who completed test preparation courses generally achieved higher scores.
* Reading and writing scores exhibited strong positive correlation.
* Parental education level showed an influence on student academic performance.
* Students with higher average scores tended to perform consistently across all subjects.
* Academic performance patterns varied across demographic groups.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Shahila-Shifani/student-performance-analysis.git
```

Navigate to the project directory:

```bash
cd student-performance-analysis
```

Install required dependencies:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

---

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
notebooks/Student_Analysis.ipynb
```

Run all cells to reproduce the analysis and visualizations.

---

## Future Enhancements

* Predict student performance using Machine Learning
* Build an interactive dashboard using Streamlit
* Integrate real-time educational datasets
* Perform advanced predictive analytics

---

## Author

Shahila-Shifani

Software Engineering Undergraduate

Interested in Data Analytics, Artificial Intelligence, Data Engineering, and Cloud Technologies.

---

## License

This project is intended for educational and learning purposes.
