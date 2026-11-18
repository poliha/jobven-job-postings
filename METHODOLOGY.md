# Methodology

How the Jobven Job Postings Report is built: what is counted, how each table is defined, what is withheld, and what the
numbers can and cannot tell you.

## Source

Jobven reads job postings from employers' own careers sites: their applicant tracking system (ATS) boards and careers
pages. It does not read job boards or aggregators. Staffing agencies are included when they publish on their own
careers site. Each board is checked at least daily (most at least twice a day), and a posting is closed once it has
been missing from its board for 30 days.

This makes the report a picture of **what employers publish on their own careers sites**. It is not a count of
vacancies, and it is not the job-board market: postings that appear only on job boards are absent, which is one reason
pay shares here can differ from job-board-based reports.

## Population

Each edition is a snapshot of every posting that is open on the snapshot date (status `active`, not deleted). A posting
is counted once, with its primary employer. The edition's README gives the snapshot date and, rounded, how many
postings and employers it covers.

**Countries.** A posting counts once in each country it names (`locations[].addressCountry`, ISO 3166-1 alpha-2). About
1% of postings name more than one country, so country tables can add up to slightly more than the overall total. A
posting that names no country is counted under `unknown`. `ALL` is every posting, counted once.

## Tables

All values are **shares in percent, to one decimal place**. No table contains a count, an employer name, a job title, a
description or a link.

| File | One row per | Share of |
|---|---|---|
| `pay_stated_by_country.csv` | country | the country's postings that state pay |
| `work_arrangement_by_country.csv` | country and arrangement | the country's postings with that arrangement |
| `industry_by_country.csv` | country and industry | the country's postings in that industry |
| `top_skills.csv` | skill (top 25) | all postings that ask for the skill |
| `careers_platform.csv` | platform | all postings published on that platform |

### Pay stated

A posting **states pay** when it gives a minimum or a maximum amount for any period (hourly, annual and so on). Pay is
taken from the posting text as written, never estimated. This is the report's headline.

### Work arrangement

`on_site`, `hybrid`, `remote` and `not_clear`. The arrangement is classified from the posting by an AI model.
`not_clear` means the posting does not say clearly; it stays in the totals, so the four shares add up to 100%.

### Industry

One of 15 industries (`technology_software`, `healthcare_medical`, `retail_ecommerce` and so on), `other`, or
`not_classified`. Industry is classified by an AI model from the employer and the role, and a posting can have up to
three, so a country's industry shares add up to more than 100%.

### Skills

The 25 skills asked for by the most postings, from the skills an AI model extracts and normalizes from the posting
(technical and job skills; soft skills such as "communication" are left out). A posting counts once per skill.
**Estimated from a fixed random 10% of postings**: each share is within about 0.1 point of a full count. The
`sample_pct` column says so.

### Careers platform

The platform the posting is published on: an ATS such as `workday` or `greenhouse`, or a careers-site platform such as
`phenom`. `own_site_other` is a site we do not attribute to a named platform. **This describes where Jobven's postings
come from, not the ATS market**: platforms we read more of show larger shares.

## Withholding

A share is published only when the cell behind it, and its country, each have:

- at least **30 postings**,
- at least **5 employers**, and
- **no single employer with more than half** of the postings.

A country that fails is left out of a table. A cell that fails is published with an empty share and the reason in
`withheld`: `fewer_than_30_postings`, `fewer_than_5_employers` or `one_employer_over_half`. In tables whose shares add up
to 100% (work arrangement, careers platform), a single withheld cell would follow from the others, so the next-smallest
share is withheld with it (`complementary`).

## Fields classified by AI

Work arrangement, industry and skills come from AI models, as does a posting's country when the posting names a city or
region but no country. These fields can be wrong on individual postings; the report uses them only in aggregate. Pay and
careers platform are read from the posting and its address, not classified.

## Comparing editions

Jobven adds employers every month, and new employers change the mix: in November 2026 about a third of open postings
came from employers added in the previous 30 days. So:

- Each edition reports **levels**: the shares on its snapshot date.
- A **change between editions** is computed only on employers present in both snapshots, and is labelled as such. Raw
  differences between two editions' tables mix market change with our coverage change; avoid reading them as trends.
- Each edition states the share of its postings that come from employers added since the previous edition.

## Known biases

- **Country mix.** The corpus is weighted to the United States, then India, Canada, the United Kingdom and Germany.
  Small countries are mostly withheld.
- **Large employers.** In some countries one employer holds a large part of the postings. The 50% rule withholds the
  extreme cases only; an employer with a quarter of a country's postings still moves that country's shares.
- **Careers sites only.** Employers that hire mainly through agencies or job boards are under-represented.

## Comparing with job-board reports

Reports built from job boards (Indeed, Adzuna) show more postings stating pay than this one in some countries, most of
all in the United Kingdom. The difference is the source: job boards carry recruiters' and agencies' adverts, which
usually show a salary, while employers' own careers sites often do not. We checked that the gap is not a reading error:
in a sample of UK postings with no pay, the pound amounts in the text were benefits (a monthly allowance, a referral
bonus) or company figures, not salaries. So the two measure different things: this report shows what employers publish
on their own sites.

## Changes

Any change to these definitions is listed in the README's change log with the edition it starts from, and earlier
editions are restated under the new method where possible.
