# AI & the Future of Work: Global Workforce Displacement 2020–2026

A Tableau dashboard screenshot and dataset exploring how AI adoption is reshaping labor markets across sectors, regions, and income groups — tracking displacement, job creation, reskilling investment, wage inequality, and gender equity gaps from Q1 2020 to Q2 2026.

---

## Repository structure

```
ai-workforce-displacement-global/
├── data/
│   └── ai_workforce_displacement_global_2020_2026.csv
├── dashboard/
│   └── AI Workforce Displacement Global Dashboard.png
└── README.md
```

---

## Visualization

![AI Workforce Displacement Global Dashboard](dashboard/AI%20Workforce%20Displacement%20Global%20Dashboard.png)

This screenshot contains the core dashboard views: displacement vs. creation by year, top industries by AI-cited layoff announcements, top countries by AI tool adoption, the reskilling support heatmap, and summary KPI cards for gender equity, policy response, AI exposure, and net workforce change.

---

## Dataset overview

**File:** `ai_workforce_displacement_global_2020_2026.csv`  
**Rows:** ~20,800  
**Granularity:** One row per country × industry sector × quarter  
**Coverage:** 2020 Q1 – 2026 Q2

### Fields

| Field | Type | Description |
|---|---|---|
| `record_id` | Integer | Unique row identifier |
| `country` | String | Country name |
| `iso3_code` | String | ISO 3166-1 alpha-3 country code |
| `region` | String | World region (e.g. Africa, North America) |
| `income_group` | String | World Bank income classification |
| `year` | Integer | Calendar year |
| `quarter` | Integer | Quarter number (1–4) |
| `quarter_label` | String | Formatted quarter (e.g. 2020-Q1) |
| `industry_sector` | String | One of 10 industry sectors |
| `sector_automation_risk_score` | Decimal (0–1) | Likelihood of automation in that sector |
| `gdp_per_capita_usd` | Integer | GDP per capita in USD |
| `ai_adoption_index` | Decimal (0–1) | Country-level AI adoption index |
| `pct_sector_workforce_displaced` | Decimal (0–1) | Share of sector workforce displaced by AI |
| `pct_sector_workforce_new_roles_created` | Decimal (0–1) | Share of sector workforce in newly created roles |
| `net_workforce_change_pct` | Decimal | Net change (new roles minus displaced) |
| `ai_cited_layoff_announcements` | Integer | Count of AI-attributed layoff announcements |
| `ai_skill_wage_premium_pct` | Decimal | Wage premium for AI-skilled workers |
| `pct_workforce_female` | Decimal (0–1) | Female share of sector workforce |
| `pct_displaced_roles_female` | Decimal (0–1) | Female share of displaced roles |
| `reskilling_programs_count` | Integer | Number of active reskilling programs |
| `govt_ai_policy_score_1_to_10` | Decimal (1–10) | Government AI policy readiness score |
| `ai_tool_adoption_pct` | Decimal (0–1) | Share of sector workforce using AI tools |
| `data_source_notes` | String | Methodology and source references |

### Industry sectors

Administrative & Clerical · Finance & Banking · Healthcare & Life Sciences · Manufacturing & Industry · Retail & E-Commerce · Technology & Software · Transportation & Logistics · Media & Communications · Education & Research · Energy & Utilities

### Income groups

High Income · Upper Middle Income · Lower Middle Income · Low Income

---

## Data notes

- All percentage fields are stored as decimals between 0 and 1 (e.g. `0.0406` = 4.06%). Format as percentage in Tableau via right-click → Default Properties → Number Format → Percentage.
- All percentage and index fields should use `AVG` aggregation in Tableau, not `SUM`. Set this as the default via right-click → Default Properties → Aggregation → Average.
- `ai_cited_layoff_announcements` and `reskilling_programs_count` are count fields — `SUM` is appropriate for these.
- The `data_source_notes` column is a text annotation field. Hide it in the Tableau data source to prevent accidental aggregation errors.
- Data is research-calibrated synthetic data grounded in: WEF Future of Jobs 2025, Goldman Sachs GenAI Labour Report 2025, McKinsey State of AI 2025, OECD Employment Outlook 2025, BLS O\*NET Automation Scores, Layoffs.fyi 2025, PwC AI Jobs Barometer 2025, IMF WEO 2025.


---

## Key findings

- **Net workforce change is -2.05% globally.** Across all sectors and regions, AI is displacing more roles than it is creating. The recovery ratio sits at 0.39 reskilling programs per layoff announcement, well below what is needed to close the transition gap.
- **Displacement is accelerating.** The share of the workforce displaced by AI grew from 2.73% in 2020 to 9.00% in 2026, while new roles created grew from 1.79% to only 5.63% over the same period. The gap between displacement and creation is widening every year.
- **Administrative & Clerical is the hardest-hit sector** with 450,999 AI-cited layoff announcements nearly double the next sector (Finance & Banking at 273,538). Healthcare & Life Sciences is the most resilient with only 28,885.
- **Singapore leads global AI tool adoption at 48.16%,** followed by the United States (47.83%) and Israel (47.79%). The top 10 are all high-income economies, highlighting the concentration of AI capacity.
- **The AI wage premium gap between income groups is widening over time.** High Income countries are pulling further ahead of Low Income economies on AI skill wage premiums with each passing quarter.
- **High Income countries show higher AI adoption but also more reskilling programs,** suggesting policy response scales with economic capacity and leaving Low Income countries disproportionately exposed with fewer transition resources.
- **The displacement gender gap stands at +3.52 percentage points.** Women are being displaced at a higher rate than their share of the workforce across sectors, most acutely in Administrative & Clerical.
- **North America dominates reskilling program counts** in the heatmap (27,000+ across most sectors), while regions like Central Asia and the Middle East show counts as low as 287–318 a stark geographic inequality in workforce transition support.

---

## Sources

This dataset is research-calibrated synthetic data. Underlying benchmarks drawn from:

- WEF Future of Jobs Report 2025
- Goldman Sachs GenAI Labour Report 2025
- McKinsey State of AI 2025
- OECD Employment Outlook 2025
- BLS O\*NET Automation Scores
- Layoffs.fyi 2025
- PwC AI Jobs Barometer 2025
- IMF World Economic Outlook 2025
