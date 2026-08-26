# Migration Guide

How to move the existing `D4D_book` repository to this structure.

## What the old repository looked like

```
D4D_book/
├── files.zip              ← 1.4 MB zip committed to the repo
├── data/
│   ├── Alifailan.csv
│   └── pkir.RData
└── docs/                  ← sources AND rendered HTML mixed together
    ├── _quarto.yml
    ├── index.qmd, index.html, index.tex, index.log
    ├── 01-introduction.qmd + .html
    ├── chapter-01-opening.qmd        ← near-duplicate of 01-introduction
    ├── chapter-02-getting-started.qmd
    ├── chapter-02-getting-started (1).qmd   ← literal duplicate
    ├── 06-dplyr-essentials.qmd
    ├── 11-tables-gt-gtsummary.qmd + .rmarkdown
    ├── 17-pdhs-analysis.qmd
    ├── BOOK_STRUCTURE_REFERENCE.md, OVERVIEW.md, PROJECT_SUMMARY.md,
    │   QUICK_START.md, FIX_APPLIED.md      ← five overlapping meta-documents
    └── site_libs/
```

Four problems:

1. **No `_quarto.yml` at the repository root.** It lived in `docs/`, so
   `quarto render` at the root did nothing.
2. **Sources and rendered output in the same folder.** `index.qmd`,
   `index.html`, `index.tex` and `index.log` all sat side by side, which makes
   it impossible to tell what is authored and what is generated.
3. **Only five chapters existed**, against a `_quarto.yml` promising six parts.
   Parts IV and VI had no files at all.
4. **Duplicate and near-duplicate files** — `01-introduction.qmd` versus
   `chapter-01-opening.qmd`, and `chapter-02-getting-started (1).qmd`.

Plus the GitHub Pages 404: rendered output was not where Pages was looking.

## What this version changes

| Old | New |
|---|---|
| `_quarto.yml` in `docs/` | at repository root |
| Sources in `docs/` | sources at root, `docs/` is **generated output only** |
| 5 chapters | 18 chapters + 2 appendices |
| Duplicate chapter files | one canonical file per chapter |
| 5 meta-documents | one `README.md` |
| `files.zip` committed | removed |
| 2 datasets | 15 datasets + shapefiles, all documented |
| No `.Rproj` | `D4D_book.Rproj` with sane defaults |
| Minimal `.gitignore` | covers `_freeze/`, microdata, generated output |

## How to apply it

### Option A — clean replacement (recommended)

```bash
cd /path/to/D4D_book

# Keep a safety branch of the current state
git checkout -b pre-restructure-backup
git push -u origin pre-restructure-backup
git checkout main

# Remove old sources and generated files
git rm -r --cached docs
rm -rf docs
git rm --cached files.zip
rm -f files.zip

# Copy in the new book (unzip the delivered archive here)
cp -r /path/to/D4D_book-restructured/* .
cp /path/to/D4D_book-restructured/.gitignore .

# Verify before committing
quarto render
git add .
git commit -m "Restructure book: root config, 18 chapters, documented datasets"
git push
```

### Option B — side by side

Clone this into a new folder, confirm it renders, then swap. Slower but you
never have a broken `main`.

## Configure GitHub Pages

*Settings → Pages → Source: **Deploy from a branch** → Branch: `main`,
Folder: `/docs`* → Save.

Wait a minute, then check <https://zahedasghar.github.io/D4D_book/>.

### If you still get a 404

- Confirm `docs/index.html` exists after rendering, and that `docs/` is
  actually committed — check `.gitignore` is not excluding it. This project's
  `.gitignore` deliberately does **not** ignore `docs/`.
- Confirm `docs/.nojekyll` exists. Without it GitHub runs Jekyll, which ignores
  folders starting with `_`, and the site loads with no CSS.
- Confirm Pages is pointed at `/docs`, not `/ (root)`.

### The alternative configuration

If you prefer the `gh-pages` branch approach instead:

```yaml
# _quarto.yml
project:
  type: book
  output-dir: .
```

```bash
quarto publish gh-pages
```

Then set Pages to serve from the `gh-pages` branch, root folder. Both work.
What breaks things is mixing them — rendering to a subfolder while Pages serves
from root.

## Content carried over

The old chapters were reviewed and their material folded into the new
structure:

| Old file | Now |
|---|---|
| `index.qmd` | `index.qmd`, rewritten |
| `01-introduction.qmd`, `chapter-01-opening.qmd` | `01-why-r.qmd` |
| `02-rstudio-setup.qmd`, `chapter-02-getting-started.qmd` | `02-installing.qmd`, `03-r-basics.qmd`, `04-projects-and-paths.qmd` |
| `06-dplyr-essentials.qmd` | `07-dplyr-verbs.qmd` |
| `11-tables-gt-gtsummary.qmd` | `12-tables.qmd` |
| `17-pdhs-analysis.qmd` | approach retained; PDHS microdata cannot be redistributed, so the survey-design material moved to `18-where-next.qmd` and the case studies use open data instead |

New material drawn from the `d4d` workshop repository: CPI and food price
pipelines, district MPI analysis, spatial mapping, cleaning of the real messy
spreadsheets, and the join-hazard treatment.

## Outstanding items in the `d4d` repository

These are noted from the workshop repo and are worth addressing separately:

- **`data/PKIR71FL.DTA` is 93 MB and committed to git.** This inflates every
  clone. Purge it with `git-filter-repo` **before** workshop participants clone
  the repository, since rewriting history afterwards forces everyone to
  re-clone.
- **`data/shape_file/` and `data/admn_shp/` are byte-identical duplicates**
  (2.8 MB each). Keep one.
- **`_probe_dir2/` and `_probe_test.txt`** appear to be leftover test
  artefacts.
- **`renv` is not initialised.** Worth doing before the next workshop so
  participants get identical package versions.

## Checklist

- [ ] Backup branch pushed
- [ ] `_quarto.yml` at root, `output-dir: docs`
- [ ] `quarto render` completes without errors
- [ ] `docs/index.html` and `docs/.nojekyll` exist
- [ ] `docs/` committed
- [ ] Pages set to `main` + `/docs`
- [ ] Site loads with CSS intact
- [ ] `files.zip` removed
- [ ] `.Rproj` opens and `here()` resolves to the repository root
