# Jobven Job Postings Report

A monthly report on job postings read directly from employers' own careers sites: the share that state pay, work
arrangement, industry, the most requested skills and the careers platforms employers publish on, by country.
**Shares only, no counts.** The report page is [jobven.com/report](https://jobven.com/report).

## Latest edition: December 2026

Data as of December 1, 2026, released December 2, 2026.
**40.5% of postings state pay.**

| Country | Postings that state pay |
|---|---|
| United States | 53.7% |
| India | 1.2% |
| Canada | 60.0% |
| United Kingdom | 26.8% |
| Germany | 16.5% |
| France | 18.5% |
| Australia | 10.2% |
| Mexico | 6.4% |
| Singapore | 2.7% |
| Spain | 13.0% |

40.5% of the 3.3 million postings open on employers' own careers sites on December 1, 2026 state pay. Among the 10 countries with the most postings, Canada has the highest share at 60.0% and India the lowest at 1.2%. 71.0% of postings are on site, 11.3% hybrid and 5.2% remote; 12.4% don't say clearly. The skill asked for most is customer service, in about 21.4% of postings.

## Tables

| File | Table | What it holds |
|---|---|---|
| [`pay_stated_by_country.csv`](data/2026-12/pay_stated_by_country.csv) | Pay stated, by country | Share of each country's postings that state a minimum or maximum pay. |
| [`work_arrangement_by_country.csv`](data/2026-12/work_arrangement_by_country.csv) | Work arrangement, by country | On-site, hybrid, remote, and not clear, as shares of each country's postings. |
| [`industry_by_country.csv`](data/2026-12/industry_by_country.csv) | Industry, by country | Share of each country's postings in each industry (a posting can have up to three). |
| [`top_skills.csv`](data/2026-12/top_skills.csv) | Top 25 skills | Share of all postings asking for each skill, estimated from a fixed 10% sample. |
| [`careers_platform.csv`](data/2026-12/careers_platform.csv) | Careers platform | Share of the postings Jobven holds by the platform they are published on. |

Every edition's rows, in one file per table: [`history/`](history/). Each row carries its `edition`.

## Coverage and method

About 3.3 million open postings from 31,000 employers' careers sites,
counted once each with their primary employer. 35.0% come from employers
added since November 1, 2026, so compare editions only where the tables say a change
was computed on matched employers.

Small cells are withheld: a share needs at least 30 postings, at least 5 employers and no employer with more than half.
Work arrangement, industry and skills are classified by AI models. Read [METHODOLOGY.md](METHODOLOGY.md) before using
the numbers, and [CHANGELOG.md](CHANGELOG.md) for changes to the method.

## Licence and citation

The tables are released under [CC BY 4.0](LICENSE). They are aggregates; the Jobven API's terms still apply to job
records themselves.

Cite as: Jobven Job Postings Report, December 2026 (jobven.com/report/2026-12), CC BY 4.0.
Machine-readable: [CITATION.cff](CITATION.cff).

## Editions

- [December 2026](data/2026-12/)
