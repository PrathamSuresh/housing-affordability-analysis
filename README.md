# Housing Affordability Analysis

An interactive three-page Power BI dashboard that asks a simple question of 3,142 US counties: **does a typical family earn enough to cover the cost of living there, and if not, what is driving the gap?**

![Housing Affordability Overview page](screenshots/Screenshot%202026-06-22%20185343.png)

## Key findings

Unless stated otherwise, figures are for a household of two adults and no children, averaged across counties.

- **Most counties are affordable, but not all.** Median family income covers the cost of living 1.37 times over on average. In 206 counties (6.6%) it falls short.
- **Housing is not the biggest expense.** Transportation takes 27% of the average budget and healthcare 22%, ahead of housing at 17%.
- **High cost does not always mean unaffordable.** Hawaii is the most expensive state ($69,252 a year) but scores 1.45, because incomes are high too. Mississippi costs far less ($48,715) yet has the lowest score, 1.07.
- **Children change the picture.** With two adults and two children, average annual cost rises from $49,653 to $78,346, and 83% of counties fall below the break-even point.
- **Poverty falls as income rises.** County income per capita and poverty rate have a correlation of -0.75.

## Dashboard pages

### 1. Housing Affordability Overview

Shown above. Headline affordability, income and cost figures, income by state, a map of the affordability index, and a breakdown of counties by affordability category.

### 2. Cost of Living Drivers

Average food, transportation and healthcare costs, housing as a share of income by state, and a decomposition tree for drilling from total cost into its components.

![Cost of Living Drivers page](screenshots/Screenshot%202026-06-22%20185415.png)

### 3. Economic & Demographic Insights

Poverty, unemployment, income per capita and population, with state rankings and a scatter plot of poverty against income.

![Economic and Demographic Insights page](screenshots/Screenshot%202026-06-22%20185428.png)

## How affordability is measured

| Metric | Definition |
| --- | --- |
| Affordability Index | Median family income ÷ total annual cost. Above 1.0, income covers costs |
| Housing % of Income | Housing cost ÷ median family income × 100 |
| Cost Burdened | Housing takes more than 30% of income |
| Income vs Cost Gap | Average median family income − average total annual cost |

Counties are grouped by their Affordability Index:

| Category | Index | Counties |
| --- | --- | --- |
| Unaffordable | Below 1.0 | 206 |
| Moderate | 1.0 to below 1.5 | 2,012 |
| Affordable | 1.5 and above | 924 |

## Data

| Workbook | Sheet | Rows | Contents |
| --- | --- | --- | --- |
| `housing_cost_of_living_powerbi.xlsx` | `City_Affordability` | 3,142 | Costs, income and affordability per county (two adults, no children) |
| | `State_Summary` | 51 | Averages for the 50 states and DC |
| | `Family_Size_Comparison` | 31,420 | The same costs for 10 family types |
| `county_socioeconomic_powerbi.xlsx` | `County_Demographics` | 3,220 | Population, income, poverty, jobs and commuting, including Puerto Rico |
| | `City_Affordability_Merged` | 3,142 | County affordability data used by the dashboard measures |

**Sources:** [Economic Policy Institute Family Budget Calculator](https://www.epi.org/resources/budget/) for living costs, and the [US Census Bureau American Community Survey](https://www.census.gov/programs-surveys/acs) for county demographics.

## Getting started

You need [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), which is free and runs on Windows.

1. Clone the repository, or use **Code > Download ZIP** on GitHub:

   ```bash
   git clone https://github.com/PrathamSuresh/housing-affordability-analysis.git
   ```

2. Open `DVZ dashboard.pbix`. The data is stored inside the file, so the dashboard works straight away.

To **refresh** the data, first go to **Transform data > Data source settings > Change Source** and point both sources at the Excel files in your copy of the repository. The saved paths belong to the computer the dashboard was built on.

## Repository structure

```text
.
├── DVZ dashboard.pbix                    # Power BI dashboard
├── housing_cost_of_living_powerbi.xlsx   # Living costs and affordability
├── county_socioeconomic_powerbi.xlsx     # County demographics
├── screenshots/                          # Dashboard page images
└── README.md
```

## Limitations

- Averages count every county equally, whatever its population, so they are not national averages per person.
- The index compares each family type against the same county median family income, so results for larger families are indicative.
- On the overview page, the median income card ($73.83K) averages the state averages, while the Income vs Cost Gap uses the county average ($68.32K). The cards therefore do not subtract exactly.
- The demographic columns in `City_Affordability_Merged` are empty. Demographics come from `County_Demographics`, which the model links by county name alone, so counties that share a name across states can be mixed when filtering between the two.
- The workbooks do not record which year the data covers.

## Built with

Power BI Desktop, Power Query, DAX and Microsoft Excel.

## Credits

This was a team project. The original repository is [vaseem2006/Housing-Affordability-Analysis](https://github.com/vaseem2006/Housing-Affordability-Analysis).
