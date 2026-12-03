<div align="center">

# Pandas DataFrame & Graph Projects

### Industry-Focused Data Analysis with Pandas and Matplotlib

A portfolio of ten analytics projects in Jupyter Notebooks. Each one answers **30 business scenarios** using a pandas DataFrame analysis and a matching Matplotlib graph.

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)](https://matplotlib.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Projects](#projects)
- [The 30 Business Scenarios](#the-30-business-scenarios)
- [Core Concepts Demonstrated](#core-concepts-demonstrated)
- [Sample Code](#sample-code)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Typical Workflow](#typical-workflow)
- [Roadmap](#roadmap)
- [Related Repositories](#related-repositories)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

**Pandas DataFrame & Graph Projects** is a collection of exploratory data analysis case studies covering ten industries. Each project works with two related CSV datasets and goes through **30 structured business scenarios**, from data quality checks and aggregations to joins, trends, correlations and a final business report.

**Every scenario pairs a pandas computation with a graph**, so each result can be read as a table and seen as a chart.

The repository is intended for:

- **Data analytics learners** who want structured, repeatable practice with pandas
- **Job seekers** preparing for data analyst interviews and building a portfolio
- **Practitioners** looking for a reference set of common pandas analysis patterns

---

## Key Features

| Feature | Description |
|---|---|
| **10 industries** | Agriculture, automotive, cinema, education, energy, healthcare, hospitality, manufacturing, real estate and travel |
| **300 scenarios** | 30 business questions per project, each solved in pandas |
| **Analysis plus graph** | Every scenario produces both a result and a Matplotlib visualization |
| **Multi-table analysis** | Each project joins two related datasets with inner and left joins |
| **Consistent structure** | The same 30-scenario framework in every domain makes the projects easy to compare and review |

---

## Projects

| No. | Project | Domain |
|:---:|---------|--------|
| 01 | [Agriculture Analytics](pandas-project-with-graph-main/Agriculture_Analytics) | Agriculture |
| 02 | [Automotive Analytics](pandas-project-with-graph-main/Automotive_Analytics) | Automotive |
| 03 | [Cinema Analytics](pandas-project-with-graph-main/Cinema_Analytics) | Media & Entertainment |
| 04 | [Education Analytics](pandas-project-with-graph-main/Education_Analytics) | Education |
| 05 | [Energy Analytics](pandas-project-with-graph-main/Energy_Analytics) | Energy & Utilities |
| 06 | [Healthcare Analytics](pandas-project-with-graph-main/Healthcare_Analytics) | Healthcare |
| 07 | [Hospitality Analytics](pandas-project-with-graph-main/Hospitality_Analytics) | Hospitality |
| 08 | [Manufacturing Analytics](pandas-project-with-graph-main/Manufacturing_Analytics) | Manufacturing |
| 09 | [Real Estate Analytics](pandas-project-with-graph-main/Real_Estate_Analytics) | Real Estate |
| 10 | [Travel Analytics](pandas-project-with-graph-main/Travel_Analytics) | Travel & Tourism |

**Example: Agriculture Analytics**

| Item | Details |
|------|---------|
| Input files | `farms.csv`, `harvest_records.csv` |
| Join key | `farm_id` |
| Key measure | `revenue` |
| Analyzed by | `crop_type`, `district`, `farm_id`, `harvest_date` |

---

## The 30 Business Scenarios

Each project follows the same scenario framework, applied to its own domain data.

| Group | No. | Scenario | Graph |
|-------|:---:|----------|-------|
| **Data Profiling** | Q1 | Overview: shape, columns, data types, samples | Bar |
| | Q7 | Missing values per column | Bar |
| | Q8 | Duplicate check: unique vs duplicate rows | Pie |
| | Q9 | Distribution and descriptive statistics | Histogram |
| | Q10 | Outlier detection using the IQR method | Box plot |
| **Category Analysis** | Q2 | Record count by category | Bar |
| | Q3 | Total by category | Bar |
| | Q4 | Average by category | Bar |
| | Q13 | Percentage share of total | Pie |
| | Q15 | Category ranking | Bar |
| | Q25 | Top 5 categories by share | Pie |
| | Q28 | Highest vs lowest category | Bar |
| **Ranking & Segmentation** | Q5 | Top 10 records | Bar |
| | Q6 | Bottom 10 records | Bar |
| | Q16 | Low / Medium / High value segments | Bar |
| | Q18 | Top 15 entities by total | Bar |
| | Q19 | Most frequent entities | Bar |
| | Q29 | Above-average records by category | Bar |
| **Time Series** | Q11 | Monthly trend | Line |
| | Q12 | Yearly trend | Line |
| | Q14 | Cumulative trend over time | Line |
| | Q24 | Monthly trend per category | Multi-line |
| **Multi-Table Analysis** | Q17 | Cross-tab pivot of two dimensions | Grouped bar |
| | Q20 | Inner join and aggregation | Bar |
| | Q21 | Row counts before and after the join | Bar |
| | Q22 | Left join coverage: matched vs unmatched | Pie |
| | Q23 | Average by category after joining | Bar |
| **Statistics & Reporting** | Q26 | Correlation matrix of numeric columns | Heatmap |
| | Q27 | KPI summary: total, average, minimum, maximum | Bar |
| | Q30 | Final business report by category | Bar |

---

## Core Concepts Demonstrated

### Pandas and NumPy

| Category | Operations |
|----------|------------|
| **Loading & Inspection** | `read_csv()`, `shape`, `dtypes`, `head()`, `describe()`, `select_dtypes()` |
| **Data Quality** | `isna()`, `duplicated()`, IQR outlier detection with `quantile()` |
| **Aggregation** | `groupby()`, `size()`, `sum()`, `mean()`, named aggregation with `agg()` |
| **Ranking & Sorting** | `sort_values()`, `nlargest()`, `nsmallest()`, `rank(method='dense')`, `value_counts()` |
| **Date & Time** | `pd.to_datetime()`, `.dt.year`, `.dt.to_period('M')` |
| **Reshaping** | `pivot_table()`, `reset_index()`, `set_index()` |
| **Joins** | `merge()` with inner and left joins, `indicator=True` for join coverage |
| **Derived Columns** | `cumsum()`, percentage share, `np.select()` for conditional segmentation |
| **Statistics** | `corr()` for correlation analysis |

### Matplotlib Graphs

| Chart Type | Used For |
|------------|----------|
| **Bar Chart** | Category totals, averages, rankings, top and bottom N, KPIs |
| **Grouped Bar Chart** | Cross-tab comparison of two dimensions |
| **Line Chart** | Monthly, yearly and cumulative trends |
| **Pie Chart** | Percentage share, duplicates and join coverage |
| **Histogram** | Distribution of the key measure |
| **Box Plot** | Outlier detection |
| **Heatmap** | Correlation matrix |

---

## Sample Code

From **Agriculture Analytics, Q30 (Final Business Report)**:

```python
import pandas as pd
import matplotlib.pyplot as plt

df2 = pd.read_csv('harvest_records.csv')

r = (df2.groupby('crop_type')
        .agg(records=('revenue', 'size'),
             total=('revenue', 'sum'),
             average=('revenue', 'mean'),
             minimum=('revenue', 'min'),
             maximum=('revenue', 'max'))
        .sort_values('total', ascending=False))
print(r)

r['total'].plot(kind='bar', figsize=(11, 5), title='Final Business Report')
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.8+ |
| Data Analysis | pandas, NumPy |
| Visualization | Matplotlib |
| Environment | Jupyter Notebook |

---

## Getting Started

### Prerequisites

- Python 3.8 or later
- `pip` package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/RadhikaDeshpande1010/pandas-project-with-graph-main.git
cd pandas-project-with-graph-main

# Create and activate a virtual environment (recommended)
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# Install dependencies
pip install pandas numpy matplotlib notebook
```

### Run a Project

```bash
jupyter notebook
```

Open any project folder, for example `Agriculture_Analytics`, and open its notebook, such as `Agriculture_Analytics_Pandas_DataFrame_Graph.ipynb`. Then choose **Run All**. Each scenario prints its result and draws its graph.

> **Note:** The notebooks read their CSV files using relative paths, so start Jupyter from the repository and open each notebook from its own folder. The graphs are created when the notebook runs.

---

## Repository Structure

```
pandas-project-with-graph-main/
├── README.md
└── pandas-project-with-graph-main/
    ├── Agriculture_Analytics/
    │   ├── Agriculture_Analytics_Pandas_DataFrame_Graph.ipynb
    │   ├── farms.csv
    │   └── harvest_records.csv
    ├── Automotive_Analytics/
    ├── Cinema_Analytics/
    ├── Education_Analytics/
    ├── Energy_Analytics/
    ├── Healthcare_Analytics/
    ├── Hospitality_Analytics/
    ├── Manufacturing_Analytics/
    ├── Real_Estate_Analytics/
    └── Travel_Analytics/
```

Each project folder contains one analysis notebook and its two input CSV files.

---

## Typical Workflow

```mermaid
flowchart LR
    A[Two CSV Datasets] --> B[Load and Profile]
    B --> C[Check Data Quality]
    C --> D[Aggregate and Rank]
    D --> E[Join and Trend Analysis]
    E --> F[Graph Each Result]
    F --> G[Final Business Report]
```

1. **Load and profile:** read both CSV files, convert date columns and inspect structure.
2. **Check data quality:** missing values, duplicates, distributions and outliers.
3. **Analyze:** category totals, averages, rankings, segments and time trends.
4. **Join:** combine the two datasets and analyze the merged result.
5. **Visualize:** plot every result with the chart type that suits it.
6. **Report:** summarize KPIs and produce a final category-level business report.

---

## Roadmap

- [ ] Save each graph as an image file and show the key charts in this README
- [ ] Add a short written insight below each scenario's graph
- [ ] Add a `requirements.txt` file for one-step setup
- [ ] Add axis labels and consistent styling to every chart
- [ ] Build interactive dashboards using **Plotly** or **Streamlit**

---

## Related Repositories

| Repository | Focus |
|------------|-------|
| [python-main](https://github.com/RadhikaDeshpande1010/python-main) | Core Python fundamentals |
| [pyspark-rdd-project-main](https://github.com/RadhikaDeshpande1010/pyspark-rdd-project-main) | Analytics with the Spark RDD API |
| [pyspark-dataframe-project-main](https://github.com/RadhikaDeshpande1010/pyspark-dataframe-project-main) | Analytics with the Spark DataFrame API |
| [pyspark-dataframe-sql-project-main](https://github.com/RadhikaDeshpande1010/pyspark-dataframe-sql-project-main) | Analytics with DataFrames and Spark SQL |

---

## Contributing

Contributions that improve the quality, accuracy or scope of these projects are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Describe your change"`
4. Push the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request with a clear description of the change.

To report an error or suggest an improvement, please [open an issue](https://github.com/RadhikaDeshpande1010/pandas-project-with-graph-main/issues).

---

## Author

**Radhika Deshpande**

- GitHub: [@RadhikaDeshpande1010](https://github.com/RadhikaDeshpande1010)
- LinkedIn: [linkedin.com/in/YOUR-LINKEDIN-ID](https://www.linkedin.com/in/YOUR-LINKEDIN-ID)

If you find this repository useful, please consider giving it a star to support the project.
