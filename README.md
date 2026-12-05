# 🍽️ Restaurant Customer Analytics

### Business Analytics | Hospitality | Exploratory Data Analysis

An exploratory data analysis project focused on understanding restaurant customer behaviour, spending patterns and tipping habits to support operational and commercial decision-making.

---

## 🎯 Business Objective

The objective of this project is to identify customer consumption patterns and provide data-driven recommendations to:

- Improve restaurant revenue.
- Understand customer spending and tipping behaviour.
- Optimize staff allocation according to customer demand.
- Identify opportunities for commercial promotions.

---

## 📊 Dataset

The analysis uses the Tips dataset, available through the Seaborn library.

- 244 observations.
- 7 original variables.
- Restaurant bills, tips, customer characteristics and dining patterns.

| Variable | Description |
|---|---|
| total_bill | Total bill amount |
| tip | Tip amount |
| sex | Recorded customer gender |
| smoker | Smoking status |
| day | Day of the week |
| time | Lunch or dinner |
| size | Number of diners |
| tip_pct | Calculated tip percentage |

---

## 🛠️ Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## 🔍 Analytical Methodology

1. Dataset loading and initial exploration.
2. Average bill analysis by day of the week.
3. Spending comparison between lunch and dinner.
4. Analysis of average bills by group size.
5. Comparison of tipping behaviour.
6. Calculation of tip percentages.
7. Customer demand analysis by day and dining shift.
8. Business recommendations and identification of limitations.

---

## 📈 Key Findings

### Average Bill by Day

| Day | Average Bill |
|---|---:|
| Thursday | $17.68 |
| Friday | $17.15 |
| Saturday | $20.44 |
| Sunday | $21.41 |

Sunday has the highest average bill, while Friday has the lowest.

### Average Bill by Dining Shift

| Shift | Average Bill |
|---|---:|
| Lunch | $17.17 |
| Dinner | $20.80 |

Dinner generates a higher average bill per table than lunch.

### Spending by Group Size

| Number of Diners | Average Bill |
|---|---:|
| 1 | $7.24 |
| 2 | $16.45 |
| 3 | $23.28 |
| 4 | $28.61 |
| 5 | $30.07 |
| 6 | $34.83 |

Larger groups generate higher average total bills per table.

### Tipping Behaviour

| Recorded Gender | Average Tip | Average Tip Percentage |
|---|---:|---:|
| Male | $3.09 | 15.77% |
| Female | $2.83 | 16.65% |

Male customers have a higher average tip amount, while female customers have a higher average tip percentage relative to the bill in this sample.

### Recorded Customer Demand

| Day | Shift | Number of Diners |
|---|---|---:|
| Thursday | Lunch | 150 |
| Thursday | Dinner | 2 |
| Friday | Lunch | 14 |
| Friday | Dinner | 26 |
| Saturday | Dinner | 219 |
| Sunday | Dinner | 216 |

Saturday dinner, Sunday dinner and Thursday lunch account for the highest recorded customer demand.

---

## 💡 Business Recommendations

### Staff Allocation

Allocate additional staff to shifts with higher customer demand, particularly weekend dinners and Thursday lunches.

### Commercial Strategy

Consider targeted promotions during shifts with lower recorded customer demand.

### Customer Experience

Adjust operational resources according to observed dining patterns to improve service during busy periods.

---

## ⚠️ Limitations

The dataset does not include information about:

- Staff costs.
- Promotional costs.
- Operating expenses.
- Profit margins.
- Complete historical customer attendance.

Therefore, the actual impact of these recommendations on profitability cannot be confirmed without additional financial and operational data.

The findings are descriptive and reflect the available sample rather than the entire restaurant operation.

---

## 🎓 Project Context

Academic case study developed during the Data Analytics Bootcamp at Neoland.

The project demonstrates the application of Python and Pandas to business analysis, combining data interpretation with operational and commercial recommendations.

---

## 👩‍💻 Author

**Isabel Pardo Morales**

Data Analyst | Business Intelligence | Finance & Business Analytics

[GitHub Profile](https://github.com/isabelpardomorales)
