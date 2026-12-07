# Macroeconomic Drivers of GDP per Capita in West Africa: A Panel Data Analysis

Econometrics course project by Alexander Yang and Taran Venkatesh (UCLA, December 2024).

## Research question

How do population, broad money supply, and inflation affect GDP per capita across six West African economies (Benin, Côte d'Ivoire, Ghana, Niger, Nigeria, and Sierra Leone) from 2010 to 2020?

## Data

`data/westafrica.csv` holds a balanced panel of 6 countries over 11 years (66 observations).

| Column    | Description                                     |
|-----------|-------------------------------------------------|
| `country` | ISO country code (BJ, CI, GH, NE, NG, SL)       |
| `year`    | Observation year (2010 to 2020)                 |
| `gdp`     | GDP per capita, current USD                     |
| `pop`     | Total population                                |
| `bms`     | Broad money supply, % of GDP                    |
| `cpi`     | Inflation, annual % change in consumer prices   |
| `ele`     | Election-year indicator (1 = national election) |

## Methods

1. **Exploratory analysis.** Line plots, scatterplots, boxplots, and mean plots (by country and by year) for each variable.
2. **Pooled OLS.** Baseline model with and without population, plus cluster-robust standard errors.
3. **Fixed effects (within) estimator.** Country fixed effects, verified against a manually demeaned regression.
4. **Random effects (GLS) estimator.**
5. **Model selection.** F-tests for country and time effects (FE vs. pooled), Breusch-Pagan LM test (RE vs. pooled), and Hausman test (FE vs. RE).

We dropped population from the final specifications. It rises almost linearly within every country, so it adds little within-country variation and overlaps heavily with the country effects.

## Key results

| Model                 | `bms`              | `cpi`                 | Notes                                    |
|-----------------------|--------------------|-----------------------|------------------------------------------|
| Pooled OLS            | 71.27*** (18.41)   | 29.86** (14.65)       | CPI loses significance with clustered SEs |
| Fixed effects         | -2.74 (10.72)      | -28.03*** (9.94)      | F-test for country effects: F = 99.2, p < 0.001 |
| Random effects        | -0.99 (10.75)      | -26.15*** (9.93)      | Intercept 1,605.36***                    |

Standard errors in parentheses. \*p<0.1, \*\*p<0.05, \*\*\*p<0.01.

- **Pooled vs. RE:** The Breusch-Pagan LM test rejects the pooled model (p < 0.001), so country-level heterogeneity matters.
- **Time effects:** The F-test for time effects fails to reject (p = 0.84), so year-specific shocks add nothing beyond the pooled model.
- **FE vs. RE:** The Hausman test fails to reject at 5% (p = 0.052), so we prefer random effects. The margin is thin, but FE and RE give nearly identical CPI estimates (-28.0 vs. -26.1), so the inflation finding holds under either model.
- **Takeaway:** Once the model controls for country heterogeneity, higher inflation is associated with lower GDP per capita (about $26 per percentage point). Broad money supply has no significant within-country effect. Large country intercepts (from $606 for Niger to $2,843 for Nigeria) point to unobserved structural factors such as governance, trade policy, industrial capacity, and resource endowments.

## Repository structure

```
.
├── analysis/
│   └── west_africa_panel.Rmd   # Full analysis (R Markdown)
├── data/
│   └── westafrica.csv          # Panel dataset
├── report/
│   └── west_africa_panel.pdf   # Knitted report with all plots and output
└── README.md
```

## Reproducing the analysis

Install the required packages in R:

```r
install.packages(c("ggplot2", "scales", "dplyr", "corrplot", "plm",
                   "gplots", "lmtest", "stargazer", "rmarkdown"))
```

Then knit the report from the repository root:

```r
rmarkdown::render("analysis/west_africa_panel.Rmd")
```

PDF output requires a LaTeX distribution (for example, `tinytex::install_tinytex()`).
