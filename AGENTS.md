# AGENTS.md

Instructions for coding agents and contributors.

## What this is

Generates the R code of Jupyter widget controls from the ipywidgets
model specification. Its output lives in
[jupyter.widgets.controls](https://github.com/tadascience/jupyter.widgets.controls),
built on [jupyter.widgets.base](https://github.com/tadascience/jupyter.widgets.base).
It has no runtime dependency on the kernel.

## How generation works

- `data-raw/jupyterwidgetmodels.R` reads ipywidgets'
  `packages/schema/jupyterwidgetmodels.latest.json` and saves
  `data/jupyterwidgetmodels.rda`. Re-run it to follow a new
  ipywidgets version, and record the version in the commit. Model
  versions must match the widgets front end that users run.
- `R/generate.R`: `generate_dom_widget()`, `generate_style_widget()`
  and their helpers produce code from the templates in
  `inst/template/`.
- After a change, regenerate jupyter.widgets.controls
  (`data-raw/generated.R` there) and check that package too: it is the
  real test of the output.
- Errors about the specification use cli with `error_call`, so that
  they point at the generator call.

## Build and check

```r
devtools::document()   # roxygen2: NAMESPACE and man/
devtools::check()
```

Edit `README.Rmd`, then knit `README.md`. CI runs R CMD check on
Linux, macOS and Windows (`.github/workflows/R-CMD-check.yaml`).

There are no automated tests yet. Add testthat (3rd edition) tests
with new behaviour.
