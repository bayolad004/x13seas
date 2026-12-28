# x13seas

### Seasonal Adjustment in Stata Using X-13ARIMA-SEATS

[![Latest Release](https://img.shields.io/github/v/release/bayolad004/x13seas?display_name=tag&label=Latest%20Release)](https://github.com/bayolad004/x13seas/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/bayolad004/x13seas/total?label=Downloads&color=brightgreen)](https://github.com/bayolad004/x13seas/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/bayolad004/x13seas/blob/main/LICENSE)

**x13seas** is a Stata package that provides a convenient interface to
the X-13ARIMA-SEATS seasonal adjustment program developed by the U.S.
Census Bureau. It enables users to perform seasonal adjustment of
monthly and quarterly time series directly within Stata.

The package supports both **SEATS** and **X-11** seasonal adjustment
methods and provides access to a range of modelling options, forecasting
capabilities, diagnostic statistics and output components.

The package is available through the **Stata Statistical Software
Components (SSC) Archive**.

## Installation

Install the package directly from SSC:

``` stata
ssc install x13seas
```

After installation, download and configure the X-13ARIMA-SEATS
executable:

``` stata
x13seas_setup
```

The setup command installs the appropriate X-13 executable for the
supported platform. An internet connection is required during setup.

## Main Features

-   **SEATS and X-11:** Choose between the two major seasonal adjustment
    methods.
-   **Automatic ARIMA selection:** Use automatic model identification or
    specify an ARIMA model.
-   **Transformation options:** Apply automatic transformation,
    logarithmic transformation or no transformation.
-   **Regression effects:** Account for trading-day and Easter effects,
    among other regression specifications.
-   **User-supplied regressors:** Include external regressors and
    holiday variables.
-   **Forecasting:** Generate forecasts beyond the observed sample.
-   **Outlier detection:** Identify and report detected outliers.
-   **Diagnostic statistics:** Retrieve model selection criteria and
    seasonal diagnostics.
-   **Graphical outputs:** Visualise the original and seasonally
    adjusted series.
-   **Saved reports:** Retain X-13 reports, specifications and output
    tables.

## Main Commands

### 1. Seasonal adjustment

``` stata
x13seas varname [if] [in] [, options]
```

### 2. X-13 installation

``` stata
x13seas_setup
```

## Examples

First, declare the time-series structure of your data.

For monthly data:

``` stata
tsset date, monthly
```

For quarterly data:

``` stata
tsset date, quarterly
```

### Default SEATS adjustment

``` stata
x13seas sales
```

### X-11 seasonal adjustment

``` stata
x13seas sales, x11
```

### Specify an ARIMA model

``` stata
x13seas sales, arima("(0 1 1)(0 1 1)")
```

### Apply a logarithmic transformation

``` stata
x13seas sales, transform(log)
```

### Include user-supplied regressors

``` stata
x13seas sales, xreg(holiday)
```

### Generate forecasts

``` stata
x13seas sales, forecast(12)
```

### Produce a comparison graph

``` stata
x13seas sales, plot
```

### Save X-13 output files

``` stata
x13seas sales, savedir("x13_results")
```

## Available Options

  -----------------------------------------------------------------------
  Option                              Description
  ----------------------------------- -----------------------------------
  `x11`                               Uses X-11 instead of the default
                                      SEATS method.

  `transform()`                       Specifies `auto`, `log` or `none`.

  `arima()`                           Specifies a user-defined ARIMA
                                      model.

  `regvars()`                         Specifies regression effects.

  `aictest()`                         Specifies effects to test using
                                      AIC.

  `noaictest`                         Disables automatic AIC testing.

  `nooutlier`                         Disables automatic outlier
                                      detection.

  `xreg()`                            Includes user-supplied regressors.

  `xregtype()`                        Specifies the type of user-supplied
                                      regressors.

  `forecast()`                        Specifies the forecast horizon.

  `missing`                           Passes internal missing
                                      observations to X-13 for handling.

  `add()`                             Passes additional X-13
                                      specifications.

  `generate()`                        Specifies the prefix for generated
                                      variables.

  `replace`                           Allows existing generated variables
                                      to be overwritten.

  `plot`                              Produces a comparison graph.

  `savedir()`                         Saves X-13 working files and
                                      output.

  `x13path()`                         Specifies the X-13 executable path.

  `nosummary`                         Suppresses the printed results
                                      summary.
  -----------------------------------------------------------------------

## Generated Variables

By default, the package generates the following variables using the
original variable name as the prefix:

  Variable           Description
  ------------------ -----------------------------------
  `name_final`       Final seasonally adjusted series.
  `name_trend`       Estimated trend component.
  `name_seasonal`    Estimated seasonal component.
  `name_irregular`   Estimated irregular component.
  `name_adjfac`      Seasonal adjustment factors.
  `name_outlier`     Identified outlier type.

For example, applying `x13seas` to `sales` generates:

``` stata
sales_final
sales_trend
sales_seasonal
sales_irregular
sales_adjfac
sales_outlier
```

## Stored Results

The command returns useful estimation results in Stata's `r()`:

  Result           Description
  ---------------- -----------------------------------------
  `r(N)`           Number of observations used.
  `r(aicc)`        Corrected Akaike Information Criterion.
  `r(bic)`         Bayesian Information Criterion.
  `r(qs)`          QS seasonality test statistic.
  `r(qs_p)`        P-value of the QS test.
  `r(arima)`       Selected or specified ARIMA model.
  `r(transform)`   Transformation applied.
  `r(method)`      Seasonal adjustment method.
  `r(coef)`        Estimated regression coefficients.
  `r(forecast)`    Forecast results, when requested.

To inspect the returned results:

``` stata
x13seas sales
return list
```

## Platform Support

The package includes platform-specific executable installation
functionality.

Windows is the tested environment. Although prebuilt X-13 executables
are available for macOS and Linux, these platforms have not yet been
independently verified by the package author.

## Dependencies

-   Stata
-   X-13ARIMA-SEATS executable, installed using `x13seas_setup`

## Acknowledgements

The package's interface and workflow draw inspiration from the R package
`seasonal` developed by Christoph Sax and co-authors.

Seasonal adjustment calculations are performed by X-13ARIMA-SEATS,
developed by the U.S. Census Bureau.

Thanks to Kit Baum for his contributions to the Stata community and for
facilitating the package's inclusion in the SSC Archive.

## Author

**Hamid Adebayo Muili**

GitHub: [@bayolad004](https://github.com/bayolad004)

## Citation

If you use `x13seas` in academic research, please cite the package and
acknowledge its author.

## License

This project is licensed under the MIT License. See the
[LICENSE](LICENSE) file for details.
