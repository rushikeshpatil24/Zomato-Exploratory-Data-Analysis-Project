# 📊 Zomato Restaurant Data Analysis (EDA) Project

An exploratory data analysis project using **Python, Pandas, Matplotlib and Seaborn**. It studies 148 Zomato restaurant records to understand ratings, customer votes, cost and online ordering.

## 📌 Overview

This project follows a simple analytics workflow: loading and cleaning the data in Python, answering 10 questions with grouped summaries and charts, and documenting the findings in a report and presentation.

The main objective is to turn raw restaurant data into insights that support better business decisions.

## 📂 Dataset

- **Dataset Name:** Zomato Restaurant Data
- **File Format:** CSV (`zomato_data.csv`)
- **Size:** 148 rows and 7 columns
- **Description:** Restaurant records with the name, online ordering and table booking availability, rating, votes, approximate cost for two people and restaurant type.
- **Data issue:** `Rate` is stored as text (such as `4.1/5`). There are no missing values or fully duplicated rows.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python (Pandas) | Data loading, cleaning and analysis |
| NumPy | Numerical computing library |
| Matplotlib + Seaborn | Data visualization |
| Jupyter Notebook | Python development and analysis |

## 🔄 Project Workflow

### 1. Data Loading
- Imported the dataset into Python using Pandas.
- Checked the structure using `head()`, `shape`, `info()` and `describe()`.

### 2. Data Cleaning
- Converted `Rate` to a numeric data type.
- Changed column names to lowercase.
- Renamed `approx_cost(for two people)` to `approx_cost`.
- Checked for missing values and duplicate rows.

### 3. Exploratory Data Analysis
- Answered 10 questions on votes, ratings, restaurant types, cost, table booking and online ordering.
- Used grouping, value counts and pivot tables.

### 4. Report & Presentation
- Documented the process and results in a project report.
- Summarized the project in a PowerPoint presentation.

## 📈 Visualizations

- Pie chart: table booking availability
- Bar charts: top five records by votes and restaurant type counts
- Scatter plot: ratings and votes
- Histogram: rating distribution
- Box plot: ratings by online-ordering availability
- Heatmap: online ordering by restaurant type

## 🎯 Results & Key Insights

- Dining makes up 74.3% of records (110 of 148) and has the most votes (20,363).
- Only 8 records (5.4%) offer table booking.
- Empire Restaurant has the most votes (4,884), followed by Meghana Foods (4,401).
- Restaurants with online ordering have a higher average rating (3.86 vs 3.49).
- Ratings and votes have a moderate positive correlation (r = 0.49).
- Buffet has the highest average cost for two (671.43), and Dining the lowest (357.27).
- The "other" category has the highest average rating (3.91).

**Recommendations:** test online ordering with more restaurants and track ratings, and collect more Buffet and "other" records before comparing restaurant types.

## ▶️ How to Run

**1. Clone the repository**

```bash
git clone https://github.com/rushikeshpatil24/Zomato-Exploratory-Data-Analysis-Project.git
cd Zomato-Exploratory-Data-Analysis-Project
```

**2. Install the Python libraries**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**3. Run the notebook**
- Open `zomato_EDA_project.ipynb` in Jupyter.
- Run all cells.

## 📁 Project Structure

```text
Zomato-Exploratory-Data-Analysis-Project/
│
├── README.md                       # Project overview
├── Zomato_EDA_Presentation.pptx    # Presentation slides
├── Zomato_EDA_Report.pdf           # Project report
├── zomato_EDA_project.ipynb        # Data cleaning and analysis
└── zomato_data.csv                 # Raw dataset (148 rows)
```

## 🚀 Conclusion

This project shows how raw restaurant data can be turned into useful insights with Python, from data cleaning to visualization and recommendations. The results describe this sample of 148 records only, and show associations, not causes.

*Project based on a tutorial by the [WeXllent](https://youtube.com/@c_wexllent) YouTube channel.*

## 👨‍💻 Author

- **GitHub:** [rushikeshpatil24](https://github.com/rushikeshpatil24)
- **LinkedIn:** [rushikesh-patil](https://www.linkedin.com/in/rushikesh-patil-59790b427)
- **Email:** [rushikeshpatil1417@gmail.com](mailto:rushikeshpatil1417@gmail.com)
