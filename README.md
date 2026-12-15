# Mega Supermart Store Performance Analysis — Group 1

## Project Overview

This project is a collaborative Group 1 business analysis of Mega Supermart's store performance, focusing on ST03 Red Deer and ST04 Vancouver across 2024 and 2025.

The project examines net sales, customer footfall, purchase conversion, monthly sales trends, and the relationship between daily customer traffic and sales.

The objective is to use data analysis to compare store performance and develop evidence-based recommendations for management.

## Business Questions

### Question 1: How did store performance change between 2024 and 2025?

- Compare annual net sales across ST03 and ST04.
- Examine observed customer footfall and data coverage.
- Calculate matched purchase conversion.
- Compare monthly net sales trends.
- Evaluate changes between 2024 and 2025.

### Question 2: What relationship exists between daily footfall and net sales?

- Examine daily visitor counts against daily net sales.
- Calculate Pearson and Spearman correlations by store and year.
- Review unusual daily observations.
- Interpret the relationship without assuming causation.

## Project Scope

| Item | Description |
|---|---|
| Group | Group 1 |
| Store 1 | ST03 — Red Deer |
| Store 2 | ST04 — Vancouver |
| Comparison period | 2024 and 2025 |
| Main analysis | Sales, footfall, conversion and correlation |

## Tools and Technologies

- PostgreSQL / SQL — data preparation, validation, aggregation and analysis.
- Python — group analytical workflow and supporting data analysis.
- Power BI — dashboard development and business reporting.

## Methodology

1. Used the previously cleaned sales transactions, sales line items and store footfall tables.
2. Created reusable SQL views for the two allocated stores and comparison years.
3. Calculated daily and annual net sales.
4. Examined observed footfall and coverage.
5. Calculated purchase conversion using matched purchases and visitors from complete 12-hour days.
6. Compared monthly sales performance.
7. Prepared daily observations for scatter plots.
8. Calculated Pearson and Spearman correlations.
9. Reviewed potential outliers using the 1.5 × IQR rule.
10. Developed management priorities and recommended actions.

## Selected Findings and Management Priorities

The group's management-priorities analysis identified the following:

- ST03 recorded lower reported growth than ST04 across net sales, observed footfall and purchase conversion.
- Reported 2025 purchase conversion was approximately 32.6% for ST03 and 38.2% for ST04.
- Net sales increased in every compared store-month, although September showed a dip in both years.
- The analysis reported positive daily footfall-sales correlations across both stores and years, ranging from 0.854 to 0.967.
- Nine unusual daily observations were identified for review; all were weekend observations, with six occurring in December.

These findings support further investigation and operational planning. They do not establish why the stores performed differently or prove that increased footfall causes increased sales.

## Management Recommendations

1. Review customer service and conversion opportunities during busy hours at ST03.
2. Plan staffing and stock availability ahead of peak weekends and December.
3. Monitor monthly sales performance and investigate recurring low-performing periods.
4. Track conversion and footfall coverage consistently.
5. Review store-size differences and other operating conditions before comparing performance directly.

## Important Analytical Considerations

- Missing visitor counts must not be converted to zero.
- Annual footfall represents observed footfall, and coverage should be reported.
- Purchase conversion uses complete 12-hour days and purchases during 08:00–19:59.
- Question 2 uses only complete 12-hour footfall days.
- Correlation indicates association, not causation.
- The SQL analysis depends on existing cleaned tables and is not a standalone data-import script.

## Repository Structure

- `Group1_Task3_Complete_Business_Analysis.sql` — main SQL business analysis.
- `Group1_Task3_SQL_README.txt` — SQL execution instructions.
- `group1_management_priorities.csv` — management priorities, evidence, recommended actions and success measures.
- `docs/contribution.md` — group and individual contribution information.
- `docs/reproduce.md` — reproduction instructions.

## Team Contributions

This was a collaborative Group 1 project. Individual responsibilities and contributions are documented in [docs/contribution.md](docs/contribution.md).

## Author Profile

[Chijioke Justice — GitHub](https://github.com/chijioke24-justice)
