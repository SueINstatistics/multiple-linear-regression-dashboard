# Multiple Linear Regression Dashboard

**Live app: https://sueinstatistics.github.io/multiple-linear-regression-dashboard/**
(runs in your browser, no install; the first load takes about 10 seconds)

An interactive Shiny app for teaching Unit 3, Multiple Linear Regression, of
STAT 462/862 (Statistical Learning). I built it as a companion to my 1-on-1
tutoring notes, so a student can change a setting and see what happens
instead of reading static slides.

| Tab | What you can do |
|---|---|
| Least squares and fit | Change the sample size and noise, and watch the fitted line and residuals update. |
| Sampling distribution of beta-hat | Resample thousands of times and watch the average estimate settle on the true coefficient. |
| What a 95% CI means | Run a Monte Carlo simulation that draws dozens of intervals at once, so "95% confidence" is something you see rather than a definition. |
| F vs t tests | Turn predictors on and off and watch `summary()`, `anova()` and the identity F = t² update. |
| Polynomial and interaction terms | Add a quadratic or interaction term and compare the models with a nested F test. |

## Run it locally

```r
install.packages("shiny")
shiny::runApp("app")
```

## How the live site is built

Every push to `main` runs `.github/workflows/deploy.yml`. It installs R and
the `shinylive` package on a GitHub Actions runner, exports `app/app.R` to a
static WebAssembly site in `_site/`, and publishes it to GitHub Pages.

## License

MIT, see `LICENSE`.
