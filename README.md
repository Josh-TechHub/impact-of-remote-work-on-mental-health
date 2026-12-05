@'
# Impact of Remote Work on Mental Health

## Project Overview

An end-to-end data analysis project completed during my internship at **Amdor Analytics**.

The project investigates whether work arrangements (remote, hybrid and onsite) are associated with differences in employees' mental health, stress, work-life balance, social isolation, productivity and job satisfaction.

## Dataset Overview

The cleaned analytical dataset contains **5,000 employee records**.

### Work Location Distribution

| Work Location | Employees | Percentage |
|---|---:|---:|
| Remote | 1,714 | 34.28% |
| Hybrid | 1,649 | 32.98% |
| Onsite | 1,637 | 32.74% |

The three work-location groups are relatively evenly distributed.

Mental health categories were also broadly represented:
- Anxiety: 25.56%
- Burnout: 25.60%
- Depression: 24.92%
- Unknown: 23.92%

Unknown was retained as a separate category to avoid treating unrecorded information as the absence of a mental health condition.

## Data Cleaning and Preparation

Using Python and Pandas, the preparation process involved:

- Inspecting dataset structure, data types and variable distributions.
- Reviewing missing values and data quality.
- Excluding the Age variable due to data-quality concerns.
- Retaining Unknown mental health records as a distinct category.
- Preparing analytical subsets for overall work-location comparisons and remote-worker analysis.

## Analysis Approach

The analysis followed two major stages.

### 1. Overall Work-Location Analysis

Investigated relationships between work location and:
- Mental health conditions.
- Stress levels.
- Work-life balance.
- Social isolation.
- Productivity changes.
- Access to mental health resources.

### 2. Remote-Worker Analysis

Conducted a deeper investigation into:
- Stress, social isolation and sleep quality against mental health conditions.
- Productivity changes and work-life balance.
- Remote-work satisfaction.
- Access to mental health resources.
- Company support for remote work.

## Statistical Methods

- Chi-square tests of independence.
- One-way ANOVA for group comparisons.
- Cramér's V for measuring association strength.
- Expected-frequency checks for chi-square assumptions.

A significance level of 0.05 was used when interpreting statistical tests.

## Key Findings

The analysis did not establish statistically significant associations between work location and the main mental health and workplace outcomes examined.

Among remote workers, the tests also did not establish significant associations between mental health conditions and stress, sleep quality, productivity, resource access or company support.

For example:

| Statistical Test | P-value |
|---|---:|
| Stress vs. Work Location | 0.7500 |
| Productivity vs. Work Location | 0.7081 |
| Stress vs. Mental Health (Remote) | 0.7186 |
| Sleep Quality vs. Mental Health | 0.9784 |
| Resource Access vs. Mental Health | 0.0734 |
| Company Support vs. Mental Health | 0.4879 |

These results should not be interpreted as proof that relationships do not exist. They indicate that the analysis did not find sufficient statistical evidence of significant associations.

## Business Recommendations

1. Implement inclusive employee wellbeing strategies across remote, hybrid and onsite arrangements.
2. Improve employee data collection to reduce unrecorded mental health information.
3. Ensure mental health resources are accessible to all employees.
4. Tailor workplace interventions to individual employee needs.
5. Monitor employee wellbeing over time and conduct longitudinal studies to identify emerging patterns.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Power BI

## Deliverables

- Python analysis notebooks.
- Analytical findings documentation.
- Power BI dashboard reports.
- Dashboard visualization.

## Project Structure

```text
Remote_Work/
│
├── Notebook/
│   ├── 4_productivity.ipynb
│   ├── Remote_analysis.ipynb
│   └── findings.md
│
├── Report/
│   ├── Power BI reports
│   └── Dashboard image
│
└── README.md