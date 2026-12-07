# Business or Labor? Social Class Differences in Institutional Confidence, 2018–2024

This STATS 506 project asks whether confidence in major companies and organized labor changed differently in 2018, 2022, and 2024 across self-identified social class.

Data come from the public NORC GSS 1972–2024 cumulative cross section, Release 3a. Estimates use the WTSSNRPS weight together with the GSS variance strata and PSUs. For each institution, a survey-weighted logistic model includes a year-by-class interaction and controls for age, education, sex, and labor-force status, and adjusted probabilities are standardized to a common covariate distribution. Weighting and standardization details are in `diagnostics/`.

Low confidence in major companies rose from 17.9% to 30.2% among lower/working-class respondents and from 10.5% to 18.3% among middle/upper-class respondents. The unadjusted class gap widened by 4.5 points, but its 95% interval (−1.4 to 10.4) includes zero. Changes for organized labor were smaller and less precisely estimated. In 2024 the labor item was part of a wording experiment, so the original wording appeared on only one of two questionnaire forms.

## Reproduce

Install R 4.5 or compatible, [Quarto](https://quarto.org/docs/download/), a working XeLaTeX installation, and R packages `haven`, `survey`, `ggplot2`, and `knitr`. From this project root:

~~~bash
Rscript run_all.R
Rscript R/set_repository_url.R https://github.com/OWNER/REPO
quarto render report/final_report.qmd --to pdf
quarto render report/appendix.qmd --to pdf
~~~

Replace `OWNER/REPO` with this repository's URL; the main report links to it.

The first command downloads the official GSS file if necessary, runs all analysis stages, and generates tables, figures, diagnostics, and session information. See [data/README.md](data/README.md) for a manual download option. The raw data and respondent-level processed file are excluded from Git.

The `R/` scripts cover data acquisition, cleaning, descriptive analysis, regression, sensitivity analysis, figure generation, and validation. The `tables/` and `figures/` directories contain aggregate results; `report/` contains the Quarto sources. The supplementary appendix is available in `submission/`.

## Data source

Davern, M., Bautista, R., Freese, J., Herd, P., & Morgan, S. L. *General Social Survey 1972–2024*, Release 3a and 2024 Release 3a codebook (NORC, 2026). [Official data](https://gss.norc.org/get-the-data/stata.html); [documentation](https://gss.norc.org/get-documentation.html).
