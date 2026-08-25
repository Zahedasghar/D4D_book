# Data Analysis with R: A Pakistani Perspective

## 📚 About This Book

A comprehensive guide to learning R for data analysis, with a focus on Pakistani datasets and research contexts. This book takes you from R basics to advanced analysis using real data from Pakistan Demographic and Health Survey (PDHS), MICS Punjab, Alif Ailaan, and World Development Indicators.

## 🎯 Who Is This Book For?

- University students in economics, statistics, social sciences, public health
- Researchers working with Pakistani data
- Policy analysts in government and development organizations
- Data journalists covering Pakistani issues
- Anyone interested in data-driven decision making

## 📖 Book Structure

### Part I: Getting Started (Chapters 1-4)
- Introduction to R and data analysis
- Setting up RStudio, Git, and your workflow
- R programming fundamentals
- Data import/export

### Part II: Data Wrangling with tidyverse (Chapters 5-8)
- Introduction to tidyverse philosophy
- dplyr essentials (10 powerful techniques)
- Advanced data transformation
- Working with text and dates

### Part III: Data Visualization (Chapters 9-12)
- ggplot2 fundamentals
- Advanced visualization techniques
- Publication-ready tables (gt, gtsummary)
- Maps and spatial data

### Part IV: Statistical Analysis (Chapters 13-16)
- Descriptive statistics
- Hypothesis testing
- Linear regression models
- Survey data analysis methods

### Part V: Pakistani Data Sources (Chapters 17-21)
- **Pakistan Demographic and Health Survey (PDHS)**
- **MICS Punjab analysis**
- **Education data (Alif Ailaan)**
- **World Development Indicators**
- **Economic data analysis**

### Part VI: Advanced Topics (Chapters 22-25)
- Reproducible research with Quarto
- Version control with Git/GitHub
- AI-assisted data analysis
- Best practices and workflow optimization

## 🚀 Getting Started

### Prerequisites

- R (version 4.0 or later)
- RStudio Desktop
- Git (optional but recommended)
- No prior programming experience required!

### Installation

1. **Install R**: Download from [r-project.org](https://www.r-project.org/)
2. **Install RStudio**: Download from [posit.co](https://posit.co/download/rstudio-desktop/)
3. **Install Git**: Download from [git-scm.com](https://git-scm.com/)

### Essential R Packages

```r
# Install tidyverse (core data science packages)
install.packages("tidyverse")

# Survey analysis
install.packages("survey")

# Tables and reporting
install.packages(c("gt", "gtsummary", "gtExtras"))

# Reading data formats
install.packages("haven")

# Spatial data
install.packages("sf")

# Additional useful packages
install.packages(c("janitor", "skimr", "modelsummary"))
```

## 📊 Datasets

All example datasets used in the book are available in the `data/` directory:

- `Alifailan.csv` - District-level education infrastructure
- Sample PDHS data (simulated for teaching)
- MICS Punjab data
- World Development Indicators extracts
- Pakistan Bureau of Statistics data

### Accessing Real PDHS Data

1. Register at [DHS Program](https://dhsprogram.com/)
2. Request access to Pakistan surveys
3. Download datasets
4. Place in `data/raw/` directory

## 🛠️ Building the Book

This book is built with [Quarto](https://quarto.org/):

```bash
# Install Quarto
# Visit: https://quarto.org/docs/get-started/

# Render entire book
quarto render

# Preview while editing
quarto preview

# Render specific format
quarto render --to html
quarto render --to pdf
```

## 📁 Repository Structure

```
r_pakistan_book/
├── _quarto.yml              # Book configuration
├── index.qmd                # Preface
├── 01-introduction.qmd      # Chapter 1
├── 02-rstudio-setup.qmd     # Chapter 2
├── ...                      # Other chapters
├── data/
│   ├── Alifailan.csv
│   └── ...
├── figures/                 # Generated plots
├── _book/                   # Rendered output
├── references.bib           # Bibliography
├── custom.scss              # Custom styling
└── README.md               # This file
```

## 🤝 Contributing

Contributions are welcome! You can:

- **Report issues**: [GitHub Issues](https://github.com/yourusername/r-pakistan-book/issues)
- **Suggest improvements**: [Pull Requests](https://github.com/yourusername/r-pakistan-book/pulls)
- **Ask questions**: [Discussions](https://github.com/yourusername/r-pakistan-book/discussions)
- **Share feedback**: Email zahid@example.com

### How to Contribute

1. Fork this repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new example'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Open a Pull Request

## 📝 Citation

If you use this book in your research or teaching, please cite:

```
Asghar, Z. (2024). Data Analysis with R: A Pakistani Perspective.
School of Economics, Quaid-i-Azam University, Islamabad.
https://github.com/yourusername/r-pakistan-book
```

## 📜 License

This book is licensed under [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

**You are free to:**
- Share — copy and redistribute the material
- Adapt — remix, transform, and build upon the material

**Under the following terms:**
- **Attribution** — Give appropriate credit
- **NonCommercial** — Not for commercial purposes
- **ShareAlike** — Distribute under same license

## 🙏 Acknowledgments

This book draws on materials developed for:

- School of Economics, Quaid-i-Azam University workshops
- SDPI Data for Development (D4D) Program trainings
- Various capacity-building sessions for Pakistani researchers

Special thanks to all workshop participants whose feedback shaped this material.

## 📞 Contact

**Author**: Zahid Asghar  
**Affiliation**: School of Economics, Quaid-i-Azam University  
**Email**: zahid@example.com  
**Website**: [zahid.quarto.pub](https://zahid.quarto.pub)  
**GitHub**: [@zahedasghar](https://github.com/zahedasghar)

## 🔗 Useful Links

- [R for Data Science](https://r4ds.had.co.nz/) - Comprehensive tidyverse guide
- [Pakistan Bureau of Statistics](https://www.pbs.gov.pk/) - Official data
- [DHS Program](https://dhsprogram.com/) - Health survey data
- [World Bank Pakistan Data](https://data.worldbank.org/country/pakistan)
- [Alif Ailaan](https://www.alifailaan.pk/) - Education data
- [RStudio Community](https://community.rstudio.com/) - Get help

## 📈 Project Status

- [x] Book structure defined
- [x] Core chapters completed (1, 2, 6, 17)
- [ ] All chapters written
- [ ] Technical review
- [ ] PDF formatting finalized
- [ ] Online version deployed

## ⭐ Star This Repository

If you find this book useful, please consider starring the repository! It helps others discover the resource.

---

*Last updated: November 2024*
