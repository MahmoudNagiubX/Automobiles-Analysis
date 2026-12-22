<div align="center">

<img src="docs/images/banner.webp" alt="Automobiles Analysis: what makes a car expensive? Fourteen questions in SQL" width="100%" />

**Fourteen questions about 205 cars, answered with SQL Server queries.**

<img src="https://img.shields.io/badge/SQL%20Server-B3261E?style=for-the-badge" alt="SQL Server" />
<img src="https://img.shields.io/badge/T--SQL-B3261E?style=for-the-badge" alt="T-SQL" />

[Findings](#findings) · [Slides](#slides) · [Run it](#run-it) · [Files](#files)

</div>

## Findings

- **Bigger, stronger engines cost more.** Price rises with engine size (correlation 0.87) and horsepower (0.81).
- **Open and sporty bodies cost most.** Hardtops average 22,208 and convertibles 21,890. Hatchbacks average 10,376.
- **Rear-wheel drive costs about twice as much** as front-wheel drive: 19,910 against 9,239.
- **Diesel cars cost more to buy but go further.** They average 15,838 and 30 mpg in the city, against 12,999 and 25 mpg for petrol.

Some groups are small. There are only 8 hardtops, 6 convertibles and 20 diesel cars, so treat those averages with care.

## Slides

| Brands and horsepower | Drive wheels and engine size |
|---|---|
| <img src="docs/images/brands-and-horsepower.webp" alt="Slide with the top five brands by price and price by horsepower range" /> | <img src="docs/images/drive-and-engine.webp" alt="Slide with price by drive wheel and fuel efficiency by engine size" /> |

[See the full presentation (PDF)](automobiles_presentation.pdf)

## Run it

The queries use SQL Server syntax, such as `TOP` and `GO`, so they need small changes for MySQL or PostgreSQL.

1. Run `automobiles_schema.sql` to create the `automobiles` database and its table. Make sure the table is created inside that database.
2. Import `automobiles_data.csv` into the `AutoData` table.
3. Run `automobiles_cleaning_analysis.sql`. It fixes misspelled brand names first, such as "toyouta", then answers each question.

## Files

| File | What it is |
|---|---|
| [`automobiles_schema.sql`](automobiles_schema.sql) | Creates the database and table |
| [`automobiles_cleaning_analysis.sql`](automobiles_cleaning_analysis.sql) | Cleaning steps and all 14 queries |
| [`automobiles_data.csv`](automobiles_data.csv) | 205 cars, 25 columns |
| [`automobiles_presentation.pdf`](automobiles_presentation.pdf) | The results as slides |

## Related

The same data as an interactive page: [Automobiles Dashboard](https://github.com/MahmoudNagiubX/Automobiles-Dashboard).

## Data

[Kaggle automobile dataset](https://www.kaggle.com/datasets/mrushan3/automobile-dataset)

## Author

Built by **Mahmoud Nagiub**, Software Engineering student at the Egyptian Chinese University. More projects on [my GitHub profile](https://github.com/MahmoudNagiubX).
