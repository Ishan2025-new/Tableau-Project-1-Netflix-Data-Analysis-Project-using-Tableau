# Netflix Data Analysis Using Tableau

A Tableau project for exploring Netflix movies and TV shows by release year, rating, country, category, cast, director, and duration.

## Project files

| File | Description |
| --- | --- |
| `Netflix_Data_Analytics(07-12-2026).twb` | Tableau workbook containing the dashboard and analysis worksheets. |
| `netflix_titles.xlsx` | Excel data source used by the workbook. It contains the title table and separate tables for cast, categories, countries, and directors. |
| `Screenshots/` | Screenshots of the dashboard and each analysis worksheet. |

## Workbook contents

The workbook contains one dashboard (`Dashboard 1`) and these worksheets:

- `Per Year Stats`
- `Shows Per Rating`
- `Duration by Country`
- `Listed In By Country`
- `Show Listing`
- `Shows by Cast`
- `Shows by Category`
- `Shows by Director`

Together, these views support exploration of the catalog over time and comparisons across content type, ratings, geography, genres/categories, people, and duration.

## Screenshots

The `Screenshots` folder contains the dashboard and worksheet views:

### Dashboard

![Netflix analysis dashboard](Screenshots/Dashboard.JPG)

### Worksheets

| View | Screenshot |
| --- | --- |
| Per Year Stats | ![Per Year Stats](Screenshots/Per%20Year%20Stats.JPG) |
| Shows Per Rating | ![Shows Per Rating](Screenshots/Shows%20Per%20Rating.JPG) |
| Duration by Country | ![Duration by Country](Screenshots/Duration%20By%20Country.JPG) |
| Listed In By Country | ![Listed In By Country](Screenshots/Listed%20In%20By%20Country.JPG) |
| Show Listing | ![Show Listing](Screenshots/Show%20Listing.JPG) |
| Shows by Cast | ![Shows by Cast](Screenshots/Shows%20By%20Cast.JPG) |
| Shows by Category | ![Shows by Category](Screenshots/Shows%20By%20Category.JPG) |
| Shows by Director | ![Shows by Director](Screenshots/Shows%20By%20Director.JPG) |

## Data

The primary `netflix_titles` table has 6,233 title records and includes:

- `show_id` — title identifier used to connect related tables
- `type` and `title` — whether the record is a movie or TV show, and its title
- `date_added` and `release_year` — Netflix catalog date and original release year
- `rating` and `description` — maturity classification and synopsis
- `duration_minutes` and `duration_seasons` — duration values for movies and TV shows

The workbook also uses related tables named `netflix_titles_cast`, `netflix_titles_category`, `netflix_titles_countries`, and `netflix_titles_directors`. Each links names or categories to titles through `show_id`. A title can have multiple cast members, categories, countries, or directors, so counts across these tables may represent title-to-attribute associations rather than unique titles.

## Open the project

1. Clone or download this repository.
2. Open `Netflix_Data_Analytics(07-12-2026).twb` in Tableau Desktop.
3. If Tableau reports that the Excel source cannot be found, reconnect it to the included `netflix_titles.xlsx` file in the project folder.
4. Refresh the data source if Tableau requests it, then open `Dashboard 1` or one of the worksheets.

The workbook currently stores a connection to the original author's local file path. Reconnecting the included Excel file may be required on another computer. The `.twb` file stores the workbook definition; the Excel data file is included separately in this repository.

## Notes

- The workbook uses an Excel data source, so keep `netflix_titles.xlsx` available alongside the workbook when moving or cloning the project.
- `date_added` describes when a title was added to the catalog; `release_year` describes when it was released. These fields answer different time-based questions.
- The project is descriptive analysis of the supplied catalog snapshot. It does not by itself establish why Netflix added or removed titles, or represent the current Netflix catalog.
