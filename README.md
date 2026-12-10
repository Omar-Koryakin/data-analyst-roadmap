# Data Analyst Roadmap 2027: a free, step-by-step learning path

> **New: [SQL Detective](https://omar-koryakin.github.io/tools/sql-detective-game.html)**, a free game in your browser: solve a warehouse heist in 6 chapters by writing SQL (SELECT to JOIN, LEFT JOIN and HAVING).
> Also free: [Excel formula quiz](https://omar-koryakin.github.io/tools/excel-formula-quiz.html), [spot the misleading chart](https://omar-koryakin.github.io/tools/misleading-charts-quiz.html), [guess the correlation](https://omar-koryakin.github.io/tools/guess-the-correlation.html) and a [daily brain quiz](https://omar-koryakin.github.io/tools/daily-quiz.html).

**Short answer:** learn in this order: spreadsheets, SQL, Python with pandas, basic statistics, one BI tool (Power BI), then how to present results. Build three to five small portfolio projects on the way. With about 10 hours a week, a realistic plan is 6 to 12 months. Every tool below is free.

I'm Omar Koryakin, a quality manager and engineer. Analysing data is a large part of my day job, and I've taught almost 40,000 people online since 2021. This is the order I'd follow if I started again, with free practice for every step.

## The path at a glance

| Step | Learn | Free tool | You're ready when you can... | Rough time |
|---|---|---|---|---|
| 1 | Spreadsheets | LibreOffice Calc or Excel | clean a table, use lookups and build a pivot table | 2 to 4 weeks |
| 2 | SQL | PostgreSQL or SQLite + DBeaver | join four tables, group, and use a window function | 6 to 8 weeks |
| 3 | Python and pandas | Python + Jupyter | load a messy CSV, clean it and chart the answer | 6 to 8 weeks |
| 4 | Statistics | Python | explain a confidence interval and judge an A/B test | 3 to 4 weeks |
| 5 | Power BI | Power BI Desktop (free) | build a data model, write basic DAX, publish a clear report | 4 to 6 weeks |
| 6 | Communication | any | turn an analysis into a one-page decision for a manager | ongoing |
| 7 | Portfolio projects | GitHub | show three to five finished projects with a short write-up each | alongside |

## Step 1: Spreadsheets

Why first: every company uses them, and they teach you to think in rows and columns.

- Clean data: trim spaces, split text, fix dates, remove duplicates.
- Lookups (`XLOOKUP` or `INDEX`/`MATCH`), `SUMIFS` and `COUNTIFS`.
- Pivot tables and one simple chart per question.
- Free cheat sheet: [spreadsheet formulas](https://github.com/Omar-Koryakin/free-cheat-sheets/tree/main/data-analysis).

## Step 2: SQL

Why: most company data lives in databases, and SQL is one of the skills data analyst job posts ask for most.

- `SELECT`, `WHERE`, `ORDER BY`, then `GROUP BY` and `HAVING`.
- `JOIN`s: inner and left, and what goes wrong when keys repeat.
- `CASE`, CTEs (`WITH`) and window functions (`ROW_NUMBER`, running totals, month-over-month change).
- The grain of a table: what one row means. Most wrong reports start here.
- Free practice with solutions: [SQL labs 1 to 5](https://github.com/Omar-Koryakin/data-analyst-practice-labs). Free cheat sheet: [SQL](https://github.com/Omar-Koryakin/free-cheat-sheets/tree/main/data-analysis).

## Step 3: Python and pandas

Why: when a spreadsheet gets too big or a job repeats every week, Python does it in seconds and the same way every time.

- Python basics: variables, lists, loops, functions. Free labs: [Python automation labs](https://github.com/Omar-Koryakin/python-automation-labs).
- pandas: read CSV and Excel, filter, group, merge, reshape, handle missing values and dates.
- Charts with Matplotlib or Seaborn that answer one question each.
- Free cheat sheets: [pandas](https://github.com/Omar-Koryakin/free-cheat-sheets/tree/main/data-analysis), [NumPy, Matplotlib, Seaborn](https://github.com/Omar-Koryakin/free-cheat-sheets/tree/main/python-data-science).

## Step 4: Statistics

Why: it tells you whether a difference is real or just noise, before someone spends money on it.

- Mean, median, spread, percentiles, outliers.
- Samples, confidence intervals and hypothesis tests.
- A/B tests: sample size, p-value, and why you don't stop a test early.
- Correlation and simple regression, and why correlation is not cause.
- Free cheat sheets: [statistics](https://github.com/Omar-Koryakin/free-cheat-sheets/tree/main/statistics). Free labs: the statistics and A/B test labs in [data-analyst-practice-labs](https://github.com/Omar-Koryakin/data-analyst-practice-labs).

## Step 5: Power BI

Why: managers read dashboards, not notebooks.

- Power Query to get and shape data.
- A star schema: one fact table, several dimension tables, one-to-many relationships.
- DAX basics: measures vs calculated columns, `CALCULATE`, time intelligence.
- Report design: one question per page, the key number first, no decoration.
- Free cheat sheets: [DAX and Power Query M](https://github.com/Omar-Koryakin/free-cheat-sheets/tree/main/data-analysis).

## Step 6: Communication

Why: an analysis only counts when someone acts on it.

- Start with the decision the person has to make, not with the data.
- Lead with the answer, then the evidence, then the caveats.
- Check your numbers twice: totals match the source, no duplicated rows after a join, the date range is right.

## Step 7: Portfolio projects

Pick real-looking business questions, not toy data sets. Ideas that show the whole job:

1. A monthly sales report: SQL extract, pandas cleaning, Power BI page.
2. An A/B test write-up: was the new checkout better, and by how much?
3. Customer retention: a cohort table and what it tells the business.
4. A quality or operations report: defects by cause (Pareto), on-time delivery, machine downtime.
5. A forecast for next quarter, with an honest range rather than one number.

For each project: a short README (question, data, method, answer, what you'd do next), the code, and one picture of the result.

## Questions people ask

**Do I need a degree to become a data analyst?** No. Many analysts come from other jobs (finance, operations, quality, marketing). A portfolio that shows you can answer real questions with SQL, Python and a BI tool matters a lot in hiring.

**Should I learn Excel or SQL first?** Spreadsheets first, for a few weeks only, then SQL. SQL is the skill you'll use most.

**Python or R?** Python. It's used far more widely in companies and is also the language of automation and AI tools.

**Power BI or Tableau?** Either is fine; the ideas carry over. Power BI Desktop is free on Windows and common in companies that already use Microsoft 365.

**Will AI replace data analysts?** AI tools make analysts faster at writing queries and code. Someone still has to know whether the answer is right, what question matters and how to explain it. Learn the basics well, then use AI as a helper.

**How long does it take?** With about 10 hours a week, 6 to 12 months to be job-ready is realistic for most people. It depends on your start point and how much you practise.

## Want one course that covers the whole path?

My course **[Data Analyst Bootcamp: SQL, Python & Power BI, Real Projects](https://www.udemy.com/course/data-analyst-bootcamp-sql-python-power-bi-real-projects/?referralCode=BF117AEA4BF3EC14A1E9)** follows this roadmap step by step with one company's data: 98 hours of video, 566 lessons and 16 real projects, all with free tools. It's one option; the free material above works on its own too.

More free material: [github.com/Omar-Koryakin](https://github.com/Omar-Koryakin) · [YouTube](https://www.youtube.com/@OmarKoryakin) · [all my courses](https://www.udemy.com/user/omarkoryakin/)

*Last updated: December 2026. Licence: CC BY 4.0. Share it freely with credit to Omar Koryakin and a link here. A star helps other learners find it.*
