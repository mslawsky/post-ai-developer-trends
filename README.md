# How the Tech Industry Evolved: AI, Work, Knowledge & Talent (2022–2026) 🧭

This repository analyzes five years of the Stack Overflow Developer Survey to trace how the software industry evolved as AI moved from experiment to infrastructure. Rather than focusing on a single year, the project compares 2022 through 2026 to show how work gets done, where knowledge comes from, and who the workforce is, and what those shifts mean for organizations.

![Adoption vs. Enthusiasm](1_adoption_vs_enthusiasm.png)

📝 **Read the blog post:** [link]

## Project Motivation 🎯

Analyses built on a single survey year capture a moment, not a trajectory. The developer landscape has changed dramatically since 2022, and outdated data produces outdated conclusions. This project asks three questions across five survey years:

1. **How work gets done:** How has AI changed the tasks developers perform and delegate?
2. **Where knowledge comes from:** How have information sourcing and trust in AI changed?
3. **Who the workforce is:** How has the composition of the developer community shifted?

## Dataset at a Glance 📊

| Survey Year | Respondents | Notes |
|---|---|---|
| 2022 | 70,961–73,268 | Pre-ChatGPT baseline; no AI section |
| 2023 | 89,184 | First year with an AI section |
| 2024 | 65,437 | First year asking about AI on complex tasks |
| 2025 | 49,191 | Expanded AI and agent questions |
| 2026 | 30,903 | New organizational AI, knowledge and context questions |

**Total:** 300,000+ responses across five years.

**Source:** [Stack Overflow Developer Survey](https://survey.stackoverflow.co/), released under the Open Database License (ODbL).

## Key Findings 🔎

### AI Went from Experiment to Infrastructure ⚙️
- Current AI use rose from **44% (2023) to 83% (2026)**.
- Favorability among AI users fell every year, from **85% to 62%**.

### The Work Moved Beyond Code 🔄
- Among AI users, AI use for **testing rose from 25% to 62%**, **code review from 11% to 43%**, and **deployment and operations from 5% to 20%** (2023–2026).
- Writing code was the only task where AI use declined (86% to 75%), though it remains the most common use.
- In 2026, developers delegated **writing code (75%)**, **tests (68%)** and **debugging (65%)** to AI most often, and **coordinating across teams (12%)** and **deploying software (14%)** least often.

### Capability Rose While Trust Became Conditional 🤝
- The share of AI users saying AI handles complex tasks well held at **36%** in 2024 and 2025, then rose to **55%** in 2026.
- Trust in AI accuracy fell from **48% to 39%** (2023–2025), while distrust rose from **24% to 37%**.
- In 2026, the most common trust response was *"I trust it when I can easily verify the output."*

### Information Sourcing Shifted 📚
- Daily Stack Overflow use fell from **53% (2022) to 25% (2025)**.
- The share spending 30+ minutes a day searching for answers stayed flat at about **63%** (2022–2024).

### The Developer Community Grew Older and More Experienced 👥
- Respondents aged 18–24 fell from **24% to 16%**; those 45 and older rose from **11% to 22%** (2022–2026).
- Median professional experience rose from **8 to 12 years**.

## Methodology 🔬

### Consistent Definitions
- **AI users:** respondents who *currently* use AI tools (excludes "plan to use"). Favorability, trust, complex-task and task-use measures are calculated among AI users.
- **Trend comparisons:** measures were compared across years only where the question and answer options were consistent, or could be harmonized.

### Data Harmonization
- **2023 label swap:** the 2023 schema swaps the `AIAcc` and `AIBen` labels; `AIBen` contains the trust responses that year.
- **Task mapping:** task names were mapped across years (for example, "Testing code" in 2023–2025 to "Writing or improving tests" in 2026). The 2025 counts combine "partially" and "mostly" AI.
- **Organization size:** 2024 categories ("2 to 9" and "10 to 19 employees") were combined into "Less than 20 employees."
- **Stack Overflow visits:** grouped into "daily or more" and "monthly or less" to account for new answer options in 2025.
- **Trust in 2026:** reported separately, because the question changed from *how much* developers trust AI to *when* they trust it.

### Validation
Recalculated figures were checked against Stack Overflow's published results and matched within one percentage point (e.g., 2025 "using or planning to use AI": 83.8% vs. 84% published).

### Limitations
- Survey respondents are self-selected and do not represent the full developer workforce.
- The survey is promoted on Stack Overflow, so its sample leans toward site users.
- Response counts declined from 2023 to 2026, and question wording changed between years; changes are noted on each chart.

## Visualizations 📈

| Chart | Question |
|---|---|
| ![](1_adoption_vs_enthusiasm.png) | Adoption vs. enthusiasm |
| ![](2_trust_erodes.png) | Trust vs. distrust |
| ![](3_capability_jump.png) | AI on complex tasks |
| ![](4_tasks_highlight_table.png) | Tasks using AI |
| ![](5_delegation_2026.png) | What developers delegate |
| ![](6_knowledge_system.png) | Information sourcing |
| ![](7_workforce_age.png) | Workforce composition |

## Libraries Used 🧰
- Python 3
- pandas
- matplotlib
- Tableau (interactive versions; Tableau Public link coming soon)

## Repository Contents 📁

**Notebooks**
- `[notebook name].ipynb`: full analysis following CRISP-DM

**Scripts**
- `build_tableau_data.py`: builds the tidy, long-format dataset of yearly metrics
- `make_pngs.py`: generates the static charts

**Data**
- `tableau_ai_trends.csv`: aggregated yearly metrics used for all charts
- Raw survey files are not included because of their size; download them from the [Stack Overflow Developer Survey](https://survey.stackoverflow.co/) site.

**Visualizations**
- `charts/`: PNG versions of all charts

## Project Lifecycle 🧠

This project follows the CRISP-DM process:

1. **Business Understanding:** define how AI has changed the industry's work, knowledge and workforce.
2. **Data Understanding:** review five years of survey schemas to identify comparable questions.
3. **Data Preparation:** harmonize definitions, labels and answer options across years.
4. **Analysis:** calculate yearly metrics with consistent definitions and validate them against published figures.
5. **Evaluation:** interpret trends with their limitations in mind.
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
