# Phone Use and GPA Dashboard

An interactive dashboard that explores the relationship between daily phone use, weekly study hours, and GPA.

Live demo: https://imatejada1989-pixel.github.io/phone-use-gpa-dashboard/

## Data

The dashboard uses fictional sample data generated for demonstration (`data/sample.csv`, 120 records). It does not describe real students, and the patterns shown are not findings about real behavior.

| Column | Description |
| --- | --- |
| student_id | Anonymous sample identifier (S001 to S120) |
| year | Class year: Freshman, Sophomore, Junior, or Senior |
| daily_phone_hours | Hours of phone use per day |
| weekly_study_hours | Hours of study per week |
| gpa | Grade point average on a 4.0 scale |

## Features

- Summary figures: number of students, average GPA, average daily phone hours, and the correlation between phone hours and GPA
- Scatter plot of GPA against daily phone hours or weekly study hours, with a least-squares trend line
- Bar chart of average GPA by daily phone use group
- Filter by class year
- Sortable records table

## How to run

The page is static and needs no build step.

1. Clone this repository.
2. From the repository folder, start a local server:

   ```
   python3 -m http.server 8000
   ```

3. Open http://localhost:8000 in a browser.

Opening `index.html` directly from disk also works; the page then uses the copy of the sample data embedded in the file.

## Technology

- HTML, CSS, and vanilla JavaScript
- Charts drawn with SVG, no external libraries
- Data loaded from a CSV file
- Hosted on GitHub Pages

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Dashboard page, styles, and logic |
| `data/sample.csv` | Fictional sample dataset |
| `README.md` | This file |
