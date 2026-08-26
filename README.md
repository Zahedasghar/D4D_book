# Data Analysis with R: A Practical Introduction Using Pakistani Data

A Quarto book teaching R from installation through to publication, using real
Pakistani datasets throughout — PBS CPI, WFP food prices, district MPI, Alif
Ailaan education rankings, and administrative boundary shapefiles.

Part of the **Data for Development (d4d)** initiative.

📖 **Read online:** <https://zahedasghar.github.io/D4D_book/>

## What's in it

| Part | Chapters |
|---|---|
| I — Getting Started | Why R; installing R, RStudio and Positron; language basics; projects and paths |
| II — Getting Data In | Importing CSV/Excel/Stata/SPSS; cleaning messy spreadsheets |
| III — Wrangling | dplyr verbs; tidy data and reshaping; joining datasets |
| IV — Exploring | EDA; ggplot2; tables with gt and gtsummary |
| V — In Practice | CPI inflation; food prices; district poverty; maps |
| VI — Sharing | Quarto reports; where next |
| Appendices | Dataset documentation; troubleshooting |

## Getting started

```bash
git clone https://github.com/Zahedasghar/D4D_book.git
cd D4D_book
```

Open `D4D_book.Rproj` in RStudio or Positron.

Install the packages used in the book:

```r
install.packages(c(
  "tidyverse", "janitor", "here", "readxl", "haven",
  "gt", "gtsummary", "scales", "survey", "srvyr", "sf"
))
```

Render the book:

```bash
quarto render
```

Output lands in `docs/`.

## Repository layout

```
D4D_book/
├── _quarto.yml              # book configuration
├── D4D_book.Rproj
├── index.qmd                # preface
├── 01-*.qmd … 18-*.qmd      # chapters
├── appendix-*.qmd
├── custom.scss              # navy/gold institutional theme
├── references.bib
├── data/                    # all datasets used in the book
│   ├── shape_file/          # district/province/national boundaries
│   ├── raw/                 # your own downloads (gitignored)
│   └── processed/           # generated (gitignored)
├── output/                  # figures and tables (gitignored)
└── docs/                    # rendered site — served by GitHub Pages
```

## Publishing

This book renders to `docs/` and is served by GitHub Pages from the **main
branch, `/docs` folder**.

To set this up: *Settings → Pages → Source: Deploy from a branch → Branch:
`main`, Folder: `/docs`*.

After rendering, commit `docs/` and push:

```bash
quarto render
git add docs
git commit -m "Rebuild book"
git push
```

> **Note on the previous 404.** An earlier version rendered into a nested
> subfolder while Pages was configured to serve from the repository root, so
> the files existed but not where Pages looked. Setting `output-dir: docs` and
> pointing Pages at `/docs` resolves it. A `.nojekyll` file is included so
> GitHub does not run Jekyll, which would otherwise strip folders beginning
> with an underscore and break the site's CSS.

## Datasets

Appendix A documents every dataset — source, columns, and known quirks. All
files in `data/` are small enough to ship with the repository.

Larger sources used in the workshops (PDHS microdata, HIES, MICS) are **not**
included and must be obtained from the issuing agency. Keep them in `data/raw/`,
which is gitignored.

## Code style

Modern tidyverse throughout: native pipe `|>`, `.by =` rather than
`group_by()`/`ungroup()`, `join_by()`, `case_match()`, `linewidth` rather than
`size` for lines. Beginner-facing code avoids wrapping logic in custom
functions so that each step is visible and independently runnable.

## Contributing

Corrections and suggestions welcome as
[issues](https://github.com/Zahedasghar/D4D_book/issues).

## Licence

Text and code released for educational use. Datasets remain the property of
their original publishers (PBS, WFP, UNICEF, Alif Ailaan) and are redistributed
here for teaching purposes only.
