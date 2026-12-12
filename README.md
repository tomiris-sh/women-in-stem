# Women in STEM: A Global Comparison with a Focus on Kazakhstan

Exploratory data analysis of the share of women among STEM graduates
(science, technology, engineering and mathematics) across 141 countries.

## Research questions
- In which countries do women make up the largest and smallest share of STEM graduates?
- Where does Kazakhstan stand, and how has it changed over time?

## Data
Female share of graduates from STEM programmes, tertiary (%).
Source: UNESCO Institute for Statistics via World Bank, processed by
[Our World in Data](https://ourworldindata.org/grapher/share-graduates-stem-female) (CC BY 4.0).

## Methods
- Removed regional aggregates and kept only countries
- Used the latest available year for each country (2015 or later)
- Excluded a very small territory with unreliable values
- Visualised rankings, trends over time and the distribution across countries

## Key findings
- In most countries, women make up 25–45% of STEM graduates (median ≈ 35%).
- Several Middle Eastern and North African countries exceed 50%.
- Kazakhstan: 31.1%, ranked 100th of 141, slowly declining since 2016.
- Uzbekistan's share is growing and is now close to Kazakhstan's.

![Kazakhstan compared with neighbours](kazakhstan_comparison.png)
![Where Kazakhstan stands](kazakhstan_rank.png)

## Limitations
- Data are missing for some years and countries
- Small territories show extreme values because of few graduates
- The latest available year differs between countries

## Tools
Python · pandas · matplotlib · Jupyter Notebook

## Author
Tomiris Shakhmarova — MSc Data Science, University of Aberdeen
[Personal website](https://tomiris-sh.github.io)
