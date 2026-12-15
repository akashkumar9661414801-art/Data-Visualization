# 📊 Data Visualization in Python

A unit-wise record of my **Data Visualization course**, built with **Matplotlib, Seaborn, Plotly and Cufflinks**, and finished with a capstone project: a complete **data analysis of IPL 2022**.

Each notebook is one unit. They move from simple line plots to interactive dashboards, and the final project applies everything to real cricket data.

---

## 🗺️ Course Roadmap

```mermaid
flowchart LR
    A[Unit 1<br/>Matplotlib] --> B[Unit 2<br/>Distribution Plots]
    B --> C[Unit 3<br/>Categorical Plots]
    C --> D[Unit 4<br/>Matrix Plots]
    D --> E[Unit 5<br/>Regression Plots]
    E --> F[Unit 6<br/>Plotly & Cufflinks]
    F --> G[🏆 Unit 7<br/>IPL 2022 Capstone]
```

| Unit | Notebook | Library | Focus |
|------|----------|---------|-------|
| 1 | `01_Matplotlib.ipynb` | Matplotlib | Basic plotting and customisation |
| 2 | `02_DistributionPlot.ipynb` | Seaborn | Distribution of a variable |
| 3 | `03_CategoricalPlot.ipynb` | Seaborn | Comparing categories |
| 4 | `04_MatrixPlot.ipynb` | Seaborn | Heatmaps and pivot tables |
| 5 | `05_RegressionPlot.ipynb` | Seaborn | Relationships and trend lines |
| 6 | `06_PlotlyCufflinks.ipynb` | Plotly, Cufflinks | Interactive charts |
| 7 | `07_IPL_Capstone_Project.ipynb` | All of the above | End-to-end project |

---

## 📘 Unit 1 – Matplotlib

**Notebook:** `01_Matplotlib.ipynb`

Matplotlib is the foundation that most Python plotting libraries are built on. This unit covers how a figure is built from the ground up.

- Line, scatter, bar and histogram plots
- Figure and axes objects (`plt.figure`, `plt.subplots`)
- Titles, axis labels, legends, grid, colours, markers and line styles
- Multiple plots in one figure (subplots)
- Saving plots as image files (see `Basicplot.png` and `images.jpeg` in this repo)

---

## 📗 Unit 2 – Distribution Plots

**Notebook:** `02_DistributionPlot.ipynb`

Distribution plots show how the values of a variable are spread: where they cluster, how wide they range, and whether there are outliers.

| Plot | Function | What it shows |
|------|----------|---------------|
| Dist plot | `sns.distplot` / `histplot` | Histogram with a KDE curve for one variable |
| Joint plot | `sns.jointplot` | Two variables together with their individual distributions |
| Pair plot | `sns.pairplot` | Every numeric column plotted against every other |
| Rug plot | `sns.rugplot` | Small tick marks for each individual data point |

**Example from the IPL data: distribution of innings scores**

![Score distribution](readme_images/score_distribution.png)

---

## 📙 Unit 3 – Categorical Plots

**Notebook:** `03_CategoricalPlot.ipynb`

Categorical plots compare a numeric value across groups, such as teams, venues or toss decisions.

| Plot | Function | Best for |
|------|----------|----------|
| Box plot | `sns.boxplot` | Median, quartiles and outliers |
| Violin plot | `sns.violinplot` | Box plot plus the full distribution shape |
| Strip plot | `sns.stripplot` | Every data point along a category axis |
| Swarm plot | `sns.swarmplot` | Like a strip plot, with points that don't overlap |
| Bar plot | `sns.barplot` | Average (or other statistic) per category |
| Count plot | `sns.countplot` | Number of records per category |

**Example: box plot and violin plot of first vs second innings**

![Box and violin plot](readme_images/box_violin.png)

---

## 📕 Unit 4 – Matrix Plots

**Notebook:** `04_MatrixPlot.ipynb`

Matrix plots display data as a grid of colours. This unit covers **heatmaps** and how to prepare data for them with **pivot tables**.

- Building a pivot table with `pivot_table()` to get a matrix-shaped dataset
- Drawing heatmaps with `sns.heatmap` (annotations, colour maps, centring)
- Correlation heatmaps to find which variables move together
- Clustered heatmaps with `sns.clustermap`

**Example: correlation heatmap of IPL match statistics**

![Correlation heatmap](readme_images/heatmap.png)

---

## 📓 Unit 5 – Regression Plots

**Notebook:** `05_RegressionPlot.ipynb`

Regression plots draw a scatter plot with a best-fit line, so you can see the trend between two variables.

- `sns.regplot` and `sns.lmplot`
- Linear regression line with a confidence band
- Splitting a regression by category using `hue`, `col` and `row`
- Reading slope, spread and outliers

**Example: does a high first innings score lead to a high second innings score?**

![Regression plot](readme_images/regression.png)

---

## 📒 Unit 6 – Plotly & Cufflinks

**Notebook:** `06_PlotlyCufflinks.ipynb`

Everything so far produces static images. **Plotly** produces **interactive** charts that you can hover over, zoom, pan and filter. **Cufflinks** connects Plotly to Pandas, so a chart takes one line: `df.iplot()`.

- Interactive line, scatter, bar, box, histogram and heatmap charts
- Hover tooltips, zoom, pan and legend filtering
- Customising titles, themes and colours
- Plotting directly from a DataFrame with `df.iplot(kind=...)`

---

## 🏆 Unit 7 – Capstone Project: IPL 2022 Data Analysis

**Notebook:** `07_IPL_Capstone_Project.ipynb`  
**Data:** `IPL.csv` (74 matches × 20 columns)

The final project applies every skill from the course to the **2022 Indian Premier League** season. It covers all 74 matches: 70 group games, 3 playoffs and the final.

### Dataset Columns

| Category | Columns |
|----------|---------|
| **Match info** | `match_id`, `date`, `venue`, `stage` |
| **Teams & toss** | `team1`, `team2`, `toss_winner`, `toss_decision` |
| **Innings** | `first_ings_score`, `first_ings_wkts`, `second_ings_score`, `second_ings_wkts` |
| **Result** | `match_winner`, `won_by`, `margin` |
| **Players** | `player_of_the_match`, `top_scorer`, `highscore`, `best_bowling`, `best_bowling_figure` |

### Questions the Analysis Answers

- Which team won the most matches?
- Do teams prefer to bat or field after winning the toss?
- Does winning the toss actually help win the match?
- How do first and second innings scores compare?
- Which venues were used the most?
- Which players won Player of the Match, top-scored or took the best bowling figures most often?

### 📈 Key Visualisations

**1. Matches won by each team**

![Wins by team](readme_images/wins_by_team.png)

**2. Toss decision: bat or field?**

![Toss decision](readme_images/toss_decision.png)

### 🔍 Highlights from the Data

- 🏆 **Gujarat** won the title, beating Rajasthan by 7 wickets in the final, and had the most wins in the season (12).
- 🧢 Captains chose to **field first in 59 of 74 matches** (about 80%).
- 🪙 The toss winner won the match only **36 times out of 74 (about 49%)**, so the toss gave no real edge.
- ⚖️ Matches were split evenly: **37 won by wickets and 37 won by runs**.
- 🏏 The highest individual score of the season was **140 by Quinton de Kock** (match 66).
- 🌟 **Kuldeep Yadav** won Player of the Match most often (4 times), and **Jos Buttler** was the top scorer in the most matches (7).
- 🎯 **Yuzvendra Chahal** recorded the best bowling figures in the most matches (5).
- 🏟️ Most games were played at four venues in **Mumbai and Pune**, led by Wankhede Stadium (21 matches).

---

## 🗂️ Repository Structure

```
Data-Visualization/
├── 01_Matplotlib.ipynb
├── 02_DistributionPlot.ipynb
├── 03_CategoricalPlot.ipynb
├── 04_MatrixPlot.ipynb
├── 05_RegressionPlot.ipynb
├── 06_PlotlyCufflinks.ipynb
├── 07_IPL_Capstone_Project.ipynb
├── IPL.csv
├── Basicplot.png
├── images.jpeg
├── readme_images/        # charts shown in this README
└── README.md
```

---

## 🛠️ Tech Stack

- **Python 3**
- **Pandas** and **NumPy**
- **Matplotlib**
- **Seaborn**
- **Plotly** and **Cufflinks**
- **Jupyter Notebook**

---

## 🚀 How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```

2. Install the dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn plotly cufflinks jupyter
   ```

3. Launch Jupyter and open any notebook
   ```bash
   jupyter notebook
   ```

> Keep `IPL.csv` in the same folder as the notebooks so the file path works.

---

## 🎯 Learning Outcomes

- Create and customise plots with Matplotlib
- Choose the right Seaborn plot for distributions, categories, matrices and relationships
- Turn raw tables into heatmaps using pivot tables
- Build interactive charts with Plotly and Cufflinks
- Run an end-to-end exploratory analysis and communicate the findings visually

---

## 👤 Author

**Akash Kumar**  
GitHub: [@akashkumar9661414801-art](https://github.com/akashkumar9661414801-art)

⭐ If you found this helpful, consider giving the repo a star!
