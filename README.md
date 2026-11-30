# How the Tech Industry Evolved: AI, Work, Knowledge & Talent (2022–2026) 🧭

This repository analyzes five years of the Stack Overflow Developer Survey to trace how the software industry evolved as AI moved from experiment to infrastructure. Rather than focusing on a single year, the project compares 2022 through 2026 to show how work gets done, where knowledge comes from, and who the workforce is, and what those shifts mean for organizations.

![Stack Overflow Developer Trends](StackOverflowSurveyResults.png)

📝 **Read the blog post:** [[link]([https://www.linkedin.com/?lipi=urn%3Ali%3Apage%3Ad_flagship3_publishing_post_new%3BFqGwsYdpSUK%2Fd%2B%2F4e80IDw%3D%3D](https://www.linkedin.com/pulse/from-code-judgment-how-tech-industry-evolved-20222026-melissa-slawsky-anwfe)](https://www.linkedin.com/pulse/from-code-judgment-how-tech-industry-evolved-20222026-melissa-slawsky-anwfe))]

## Project Motivation 🎯

Analyses built on a single survey year capture a moment, not a trajectory. The developer landscape has changed dramatically since 2022, and outdated data produces outdated conclusions. This project asks four business questions across five survey years:

1. **Adoption and sentiment:** How has AI adoption, and developers' sentiment toward it, changed since 2023?
2. **Work:** How has AI changed the work developers do?
3. **Knowledge:** How have developers' information sources, and their trust in AI, changed?
4. **Workforce:** How has the composition of the developer workforce shifted?

## Dataset at a Glance 📊

| Survey Year | Respondents | Notes |
|---|---|---|
| 2022 | 73,268 | Pre-ChatGPT baseline; no AI section |
| 2023 | 89,184 | First year with an AI section |
| 2024 | 65,437 | First year asking about AI on complex tasks |
| 2025 | 49,191 | Expanded AI and agent questions |
| 2026 | 30,903 | New organizational AI, knowledge and context questions |

**Total:** 300,000+ responses across five years.

**Source:** [Stack Overflow Developer Survey](https://survey.stackoverflow.co/), released under the Open Database License (ODbL).

## Key Findings 🔎

### 1. AI Went from Experiment to Infrastructure ⚙️
- Current AI use rose from **44% (2023) to 83% (2026)**.
- Favorability among AI users fell every year, from **85% to 62%**.

![Adoption vs. Enthusiasm](1_adoption_vs_enthusiasm.png)

### 2. The Work Moved Beyond Code 🔄
- Among AI users, AI use for **testing rose from 25% to 62%**, **code review from 11% to 43%**, and **deployment and operations from 5% to 20%** (2023–2026).
- Writing code was the only task where AI use declined (86% to 75%), though it remains the most common use.

![Tasks Using AI](4_tasks_highlight_table.png)

- In 2026, developers delegated **writing code (75%)**, **tests (68%)** and **debugging (65%)** to AI most often, and **coordinating across teams (12%)** and **deploying software (14%)** least often.

![What Developers Delegate](5_delegation_2026.png)

- The share of AI users saying AI handles complex tasks well held at **36%** in 2024 and 2025, then rose to **55%** in 2026 (two-proportion z-test, p < 0.001).

![AI on Complex Tasks](3_capability_jump.png)

### 3. Information Sourcing Shifted and Trust Became Conditional 📚
- Daily Stack Overflow use fell from **53% (2022) to 25% (2025)**.
- The share spending 30+ minutes a day searching for answers stayed flat at about **63%** (2022–2024).

![Information Sourcing](6_knowledge_system.png)

- Trust in AI accuracy fell from **48% to 39%** (2023–2025), while distrust rose from **24% to 37%**.
- In 2026, the most common trust response was *"I trust it when I can easily verify the output."*

![Trust vs. Distrust](2_trust_erodes.png)

### 4. The Developer Community Grew Older and More Experienced 👥
- Respondents aged 18–24 fell from **24% to 16%**; those 45 and older rose from **11% to 22%** (2022–2026).
- Median professional experience rose from **8 to 12 years**.

![Workforce Composition](7_workforce_age.png)

## Methodology 🔬

### Consistent Definitions
- **AI users:** respondents who *currently* use AI tools (excludes "plan to use"). Favorability, trust, complex-task and task-use measures are calculated among AI users.
- **Trend comparisons:** measures were compared across years only where the question and answer options were consistent, or could be harmonized.

### Missing Values and Categorical Data
- **Missing values:** most survey questions are optional, so missing answers are excluded question by question rather than imputed. Each percentage uses only respondents who answered that question. Imputing opinions such as trust would invent data, and dropping every row with any missing value would discard most of each year's responses.
- **Multi-select answers:** semicolon-separated responses are split so each respondent counts once per option selected.
- **Categories:** no machine learning model is trained, so categories are summarized as proportions rather than encoded.

### Data Harmonization
- **2023 label swap:** the 2023 schema swaps the `AIAcc` and `AIBen` labels; `AIBen` contains the trust responses that year.
- **Task mapping:** task names were mapped across years (for example, "Testing code" in 2023–2025 to "Writing or improving tests" in 2026). The 2025 counts combine "partially" and "mostly" AI.
- **Stack Overflow visits:** grouped into "daily or more" and "monthly or less" to account for new answer options in 2025.
- **Trust in 2026:** reported separately, because the question changed from *how much* developers trust AI to *when* they trust it.

### Statistical Testing
A two-proportion z-test confirmed that the 2025 to 2026 increase in AI users rating AI as handling complex tasks well (36.2% to 55.0%) is statistically significant (z = 36.6, p < 0.001).

### Validation
Recalculated figures were checked against Stack Overflow's published results and matched within one percentage point (e.g., 2025 "using or planning to use AI": 83.8% vs. 84% published).

### Limitations
- Survey respondents are self-selected and do not represent the full developer workforce.
- The survey is promoted on Stack Overflow, so its sample leans toward site users.
- Response counts declined from 2023 to 2026, and question wording changed between years; changes are noted on each chart.
- The analysis shows how measures changed alongside AI adoption; it does not prove AI caused those changes.

## Libraries Used 🧰
- Python 3
- Jupyter Notebook
- pandas
- matplotlib
- Tableau (interactive versions; Tableau Public link coming soon)

## Repository Contents 📁

**Code**
- `ai_industry_evolution_2022_2026.ipynb`: full analysis following CRISP-DM. Gathers, assesses, cleans and analyzes all five survey years, answers the four business questions, generates every chart, and exports the dataset.

**Data**
- `tableau_ai_trends.csv`: processed dataset of yearly metrics produced by the notebook (year, theme, metric, category, percentage, sample size, population and notes).
- Raw survey files are not included because of their size (50–150 MB each). Download them from the [Stack Overflow Developer Survey](https://survey.stackoverflow.co/) site.

**Visualizations**
- `StackOverflowSurveyResults.png`: summary image
- `1_adoption_vs_enthusiasm.png` through `7_workforce_age.png`: charts generated by the notebook

**Documentation**
- `README.md`: project overview, findings, methodology and file descriptions

## How to Run ▶️
1. Download the 2022–2026 survey results from the [Stack Overflow Developer Survey](https://survey.stackoverflow.co/) site.
2. Save them in a `data/` folder next to the notebook with these names: `2022-results.txt`, `2023-results.txt`, `2024-results.txt`, `2025-results.txt`, `2026-survey_results_public.txt`.
3. Open `ai_industry_evolution_2022_2026.ipynb` in Jupyter and run all cells. The notebook regenerates the charts and `tableau_ai_trends.csv`.

## Project Lifecycle 🧠

This project follows the CRISP-DM process:

1. **Business Understanding:** define four questions about how AI has changed the industry's adoption patterns, work, knowledge and workforce.
2. **Data Understanding:** review five years of survey schemas to identify comparable questions and assess missing values.
3. **Data Preparation:** handle missing values and harmonize definitions, labels and answer options across years.
4. **Analysis:** calculate yearly metrics with consistent definitions and test the key change for significance.
5. **Evaluation:** validate results against published figures and interpret trends with their limitations in mind.
6. **Deployment:** communicate the findings through a blog post and visualizations.

## Future Work 🚀
- Extend the analysis to 2017–2021 to establish a longer pre-AI baseline.
- Break down findings by country, organization size and role.
- Model which factors predict trust in AI output.
- Publish interactive dashboards on Tableau Public.

## Contact Information ✉️
For inquiries about this analysis:

- [LinkedIn Profile](https://www.linkedin.com/in/melissaslawsky/)
- [Client Results](https://melissaslawsky.com/portfolio/)
- [Tableau Portfolio](https://public.tableau.com/app/profile/melissa.slawsky1925/vizzes)
- [Email](mailto:melissa@melissaslawsky.com)

## Acknowledgements & Disclaimer 📝
This project was completed as part of the Udacity Data Science Nanodegree program. Data: Stack Overflow Developer Survey, Stack Exchange Inc., released under the Open Database License (ODbL).

© Melissa Slawsky 2026. All Rights Reserved.
