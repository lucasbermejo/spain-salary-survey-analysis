# Salaries in Spain, 1995-2022: INE Wage Structure Survey analysis

Data analysis of about 1.5 million salary records from the Spanish National Statistics Institute (INE) *Wage Structure Survey* (EES, 1995-2022), combined with census and poverty-risk data.

Group project for the course *Programación para Big Data (PBDA)*, BSc in Data Engineering and Systems, Universidad Politécnica de Madrid (2025-26). The assignment statement was provided by the course. All the code and analysis are ours.

> The notebook is written in Spanish, with the course statement in English.

## What we did

- **Loading and cleaning:** 7 survey waves with different schemas (salary column missing in some years and rebuilt from its components; 1995 salaries converted from pesetas to euros), plus a census table scraped from an INE HTML page.
- **Reshaping and merging:** MultiIndex columns (region × age × sex), stacking/unstacking, time-indexed series and resampling by year.
- **Analysis:** respondent sex balance over time, share of part-time jobs, population change by region over the last 10 years.
- **Further analysis (our own questions):**
  - salary by education level and by public vs. private sector;
  - salary over the working life by sex and type of contract;
  - a second INE dataset (at-risk-of-poverty rate) merged by region to relate average salary and poverty risk;
  - a linear regression model to predict annual salary.

## Some findings

- Part-time jobs went from **3.7% of respondents in 1995 to about 18% in 2018-2022**.
- University graduates earn the highest average salary, **about €36k vs. about €14k** for people without primary education.
- Salaries peak at **50-59 years**, and men earn more than women in every age group.
- Over the last 10 years of census data, **Madrid** had the largest population increase and **Castilla y León** the largest decrease.

![Salary over the working life](figures/sal_evol.png)

## Repository

| File | Contents |
|---|---|
| `salary_survey_analysis.ipynb` | Full analysis notebook |
| `figures/` | Exported charts |
| `datos/` | Where the INE files go (not included, see `datos/README.md`) |

## How to run

```bash
pip install -r requirements.txt
```

Download the INE files into `datos/` (and the census table as `ResultadosINE2025.html` next to the notebook), then run the notebook. The date parsing uses the Spanish locale (`es_ES.UTF-8`).

## Team

Lucas Bermejo Martín, David Astolfi and Álvaro Ramón.
