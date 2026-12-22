# Quality of Life in Canada — Power BI Dashboard

A 6-page Power BI report that tracks how Canadians are doing across the five dimensions of Statistics Canada's **Quality of Life Framework**: Good Governance, Prosperity, Health, Environment and Society.

Built for the Communication & Data Visualization course in Humber Polytechnic's Data Analytics program (December 2026), using public Statistics Canada data.

![Home page](screenshots/01-home.png)

---

## The question

**Where is quality of life in Canada improving, where is it slipping, and where should decision-makers look first?**

## Key findings

- **Economic security is the clearest problem.** The share of Canadians who find it easy or very easy to meet their household's financial needs **halved, from 47.7% (Q3 2021) to 24.1% (Q2 2025)**. Over the same period the poverty rate rose from about **7% (2020) to about 11% (2023–2024)**.
- **Life satisfaction is recovering but uneven.** 46.1% of Canadians report high life satisfaction (Q2 2025), up 5.7 points from the 2024 low of 40.4% but still below the 51–55% of 2021–2022. Provinces differ by almost 20 points, from **57.3% in Quebec to 38.1% in Alberta**.
- **Sense of belonging is rising:** from 71.9% (2022) to 83.1% (2025).
- **Health is stable:** very good or excellent mental health held at 54% from 2024 to 2025.
- **Environment and governance are mixed.** Air quality fluctuated rather than declining steadily. Canada ranks 14th of 163 countries on the Global Peace Index. Confidence in the police is the highest of five institutions, and confidence in Parliament the lowest.

**Recommendation:** prioritize affordability and poverty, with regional targeting for the provinces reporting the lowest life satisfaction (Alberta and Ontario).

## Quality checks: 3 errors caught before release

Each page was reviewed against the source data before publishing. Three issues would have misled readers:

1. **Categories added up to more than 100%.** The life satisfaction table holds several rows per quarter (province, gender, confidence bounds). An unfiltered `MAX` picked the highest row, so high + moderate + low exceeded 100%. Fixed by filtering the measures to national totals and point estimates.
2. **Fake trends from chart sorting.** Power BI sorted the air-quality periods and disaster decades by value, which made fluctuating data look like a steady trend. Fixed by sorting the axes chronologically, then rewriting the findings from the corrected charts.
3. **An indicator read backwards.** "Making ends meet" measures the share who find it *easy*, not the share having *difficulty*. An early draft had it reversed, which flipped the conclusion. Checked against the source definition and corrected.

## Data

| Dimension | Indicators | Source |
|---|---|---|
| Overall | High / average life satisfaction, by province, quarterly 2021–2025 | StatCan Table 13-10-0843-01 |
| Good Governance | Confidence in 5 institutions; discrimination; Global Peace Index | StatCan Table 45-10-0074-01; Canadian Social Survey; Institute for Economics & Peace |
| Prosperity | Making ends meet; poverty rate | Canadian Social Survey; StatCan Table 11-10-0135-01 |
| Health | Perceived physical and mental health | StatCan Table 13-10-0905-01 |
| Environment | Air quality standards; natural disasters by decade | Environment and Climate Change Canada; Canadian Disaster Database |
| Society | Sense of belonging to Canada | StatCan Table 45-10-0077-01 |

Raw files and links to every source are in [`data/`](data/README.md).

Data was downloaded as CSV from Statistics Canada and the Quality of Life Hub, then cleaned and transformed in Power Query. Missing or suppressed values were kept as missing, never as zero. Indicators with different time periods (quarters, years, 3-year periods, decades) each keep their own time axis rather than being forced onto one.

## Data model

- **Dim_Date** and **Dim_Geography** are shared by the three life satisfaction tables.
- Each dimension's indicators sit in their own tables because they use different time periods and geographic levels.
- A **PeriodLookup** table sorts survey quarters chronologically instead of alphabetically.

DAX measures with explanations are in [`dax-measures.md`](dax-measures.md).

## Report pages

| Page | Preview |
|---|---|
| Home / Summary | [01-home.png](screenshots/01-home.png) |
| Good Governance | [02-good-governance.png](screenshots/02-good-governance.png) |
| Prosperity | [03-prosperity.png](screenshots/03-prosperity.png) |
| Health | [04-health.png](screenshots/04-health.png) |
| Environment | [05-environment.png](screenshots/05-environment.png) |
| Society | [06-society.png](screenshots/06-society.png) |

![Prosperity page](screenshots/03-prosperity.png)

## Files

- `Quality_of_Life_Canada.pbix` — the Power BI report (open in Power BI Desktop)
- `dax-measures.md` — DAX measures with explanations
- `data/` — raw source files and links to every source
- `screenshots/` — all 6 report pages

## Tools

Power BI Desktop, Power Query, DAX

---

*Student project. Uses open data from Statistics Canada and other public sources; the colour palette follows the Government of Canada's Federal Identity Program, as the course required. Not affiliated with or endorsed by the Government of Canada.*
