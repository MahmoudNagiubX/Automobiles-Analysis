<a id="top"></a>

<p align="center">
  <img src="docs/images/banner.webp" alt="Automobiles Analysis: what makes a car expensive? Fourteen questions in SQL" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/database-SQL%20Server-B3261E?style=flat-square" alt="database: SQL Server" />
  <img src="https://img.shields.io/badge/questions-14-B3261E?style=flat-square" alt="questions: 14" />
  <img src="https://img.shields.io/badge/data-205%20cars-B3261E?style=flat-square" alt="data: 205 cars" />
</p>

<p align="center">
  <a href="#overview"><b>Overview</b></a> &nbsp;•&nbsp; <a href="#findings"><b>Findings</b></a> &nbsp;•&nbsp; <a href="#slides"><b>Slides</b></a> &nbsp;•&nbsp; <a href="#getting-started"><b>Getting started</b></a> &nbsp;•&nbsp; <a href="#project-structure"><b>Project structure</b></a>
</p>

## Overview

What makes a car expensive? This project answers fourteen questions about 205 cars with SQL Server queries, from cleaning misspelled brand names to comparing engines, bodies and fuel.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/animated/price-dark.svg" />
    <img src="docs/animated/price-light.svg" alt="205 cars plotted by engine size and price, with a rising trend line and a correlation of 0.87." width="100%" />
  </picture>
</p>

The same data is available as an interactive page in [Automobiles Dashboard](https://github.com/MahmoudNagiubX/Automobiles-Dashboard).

## Findings

| Question | Answer |
| :--- | :--- |
| **Do bigger engines cost more?** | Yes. Price follows engine size (correlation 0.87) and horsepower (0.81) |
| **Which bodies cost most?** | Hardtops average 22,208 and convertibles 21,890. Hatchbacks average 10,376 |
| **Which drive wheels cost most?** | Rear-wheel drive averages 19,910, against 9,239 for front-wheel drive |
| **Is diesel worth it?** | Diesel averages 15,838 and 30 mpg in the city, against 12,999 and 25 mpg for petrol |

> [!NOTE]
> Some groups are small. There are only 8 hardtops, 6 convertibles and 20 diesel cars, so treat those averages with care.

## Slides

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/brands-and-horsepower.webp" alt="Slide with the top five brands by price and price by horsepower range" width="100%" /><br />
      <sub><b>Brands and horsepower</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/drive-and-engine.webp" alt="Slide with price by drive wheel and fuel efficiency by engine size" width="100%" /><br />
      <sub><b>Drive wheels and engine size</b></sub>
    </td>
  </tr>
</table>

[See the full presentation (PDF)](automobiles_presentation.pdf)

## Built with

<p align="center">
  <img src="https://img.shields.io/badge/SQL%20Server-B3261E?style=for-the-badge" alt="SQL Server" />
  <img src="https://img.shields.io/badge/T--SQL-B3261E?style=for-the-badge" alt="T-SQL" />
</p>

## Getting started

The queries use SQL Server syntax, such as `TOP` and `GO`, so they need small changes for MySQL or PostgreSQL.

1. Run `automobiles_schema.sql` to create the `automobiles` database and its table. Make sure the table is created inside that database.
2. Import `automobiles_data.csv` into the `AutoData` table.
3. Run `automobiles_cleaning_analysis.sql`. It fixes misspelled brand names first, such as "toyouta", then answers each question.

## Project structure

<details>
<summary><b>See the files</b></summary>
<br />

| File | What it is |
| :--- | :--- |
| [`automobiles_schema.sql`](automobiles_schema.sql) | Creates the database and table |
| [`automobiles_cleaning_analysis.sql`](automobiles_cleaning_analysis.sql) | Cleaning steps and all 14 queries |
| [`automobiles_data.csv`](automobiles_data.csv) | 205 cars, 25 columns |
| [`automobiles_presentation.pdf`](automobiles_presentation.pdf) | The results as slides |

</details>

## Data

The data comes from the [Kaggle automobile dataset](https://www.kaggle.com/datasets/mrushan3/automobile-dataset).

---

<p align="center">
  Built by <a href="https://github.com/MahmoudNagiubX"><b>Mahmoud Nagiub</b></a>, Software Engineering student at the Egyptian Chinese University
  <br />
  <a href="https://github.com/MahmoudNagiubX">GitHub</a> &nbsp;•&nbsp; <a href="https://www.linkedin.com/in/mahmoudnagiubb/">LinkedIn</a> &nbsp;•&nbsp; <a href="#top">Back to top</a>
</p>
