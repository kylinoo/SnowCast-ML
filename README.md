# SnowCast ML

## Project Overview

As a snowboarder, I often check snow conditions before deciding where to ride. I started SnowCast ML to see whether snowpack observations and weather forecasts could help predict how much snow would be on the ground a few days later. I chose three Tahoe-area resorts I visit often: Mt. Rose Ski Tahoe, Heavenly Mountain Resort, and Palisades Tahoe.

## Research Objectives

Predict snow depth **one and three days ahead** at monitoring stations associated with the three resorts. Compare those predictions with a persistence baseline that assumes snow depth stays the same. All depths and errors are in inches unless stated otherwise.

## Data Sources

The repository includes the six CSV snapshots used for the results below.

| Data | Coverage | What it contains |
| --- | --- | --- |
| [USDA NRCS SNOTEL](https://www.nrcs.usda.gov/programs-initiatives/sswf-snow-survey-and-water-supply-forecasting-program) | Daily, 2015-01-01 to 2026-11-23 | Snow depth, snow water equivalent (SWE), daily and accumulated precipitation, and average, maximum, and minimum air temperature |
| [Open-Meteo Previous Runs](https://open-meteo.com/en/docs/previous-runs-api), ECCC GEM Global | Hourly, 2024-01-01 to 2026-11-23 | Temperature, precipitation, snowfall, rain, relative humidity, wind speed, and shortwave radiation, with fixed leads of 1–7 days. The notebook uses leads 1–3. |

The SNOTEL station IDs are `652:NV:SNTL` for Mt. Rose, `518:CA:SNTL` for Heavenly Valley, and `784:CA:SNTL` for Palisades Tahoe. The original USDA CSV headers include a notice about possible revisions and a known air-temperature sensor bias.

The Meteorological Service of Canada, Environment and Climate Change Canada, provided the GEM Global forecasts via Open-Meteo. The JSON responses were converted to CSV with UTC and Pacific time columns. The data providers' terms apply to their respective datasets. [Open-Meteo data terms](https://open-meteo.com/en/license) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · [ECCC data terms](https://eccc-msc.github.io/open-data/licence/readme_en/)

## Methodology

1. **Prepare the data.** Check timestamps, duplicate records, and missing values. Fill the missing Heavenly temperatures with the previous seven days' rolling average where enough readings are available. Set two missing daily precipitation readings to zero after inspecting nearby observations. Start the forecast analysis on February 1, 2024, after the large January gap.
2. **Align and explore.** Convert forecast timestamps to the stations' fixed UTC−08:00 reporting time and account for hourly interval endings. Aggregate complete hourly forecast windows into daily features for each horizon, then join by station and date. Use trend plots, distributions, and correlations to understand the data.
3. **Build features and split by date.** Use 26 predictors, including current snow depth, SWE, elevation, snow-depth lags, rolling weather, selected forecast summaries, and month indicators. Split approximately 80/20 in chronological order and exclude training targets that reach the test period. Fit scalers on the first 15 features using training data and leave the month indicators as 0 or 1.
4. **Train and compare.** Implement Linear Regression and Ridge Regression with NumPy gradient descent. Use Scikit-learn for the date split, feature scaling, and metrics. Its Linear Regression model serves as a training-MSE reference for the convergence check. The reported predictions come from the hand-coded models.
5. **Review errors.** After the Ridge experiment, increase Linear Regression training from 5,000 to 20,000 epochs based on training convergence. Inspect training residuals, clip negative depths to zero, and set predicted depth to zero when both current snow depth and forecast snowfall are zero.

## Model Performance

| Horizon | Model | R² | MAE (in) | RMSE (in) |
| --- | --- | ---: | ---: | ---: |
| 1 day | Persistence baseline | 0.959916 | 0.480392 | 1.751750 |
| 1 day | Original Linear Regression | 0.958622 | 1.075645 | 1.779801 |
| 1 day | Original Ridge Regression | 0.955442 | 1.160136 | 1.846923 |
| 1 day | Linear Regression, 20,000 epochs | 0.966090 | 0.918793 | 1.611196 |
| 1 day | 20,000 epochs + nonnegative clipping | 0.970798 | 0.594460 | 1.495181 |
| 1 day | Final model + zero-snow constraint | 0.974699 | 0.397565 | 1.391723 |
| 3 day | Persistence baseline | 0.830064 | 1.171930 | 3.527834 |
| 3 day | Original Linear Regression | 0.874735 | 1.960627 | 3.028868 |
| 3 day | Original Ridge Regression | 0.873407 | 1.978124 | 3.044876 |
| 3 day | Linear Regression, 20,000 epochs | 0.881588 | 1.886772 | 2.944846 |
| 3 day | 20,000 epochs + nonnegative clipping | 0.916488 | 1.087869 | 2.473088 |
| 3 day | Final model + zero-snow constraint | 0.923388 | 0.760032 | 2.368719 |

The final constrained models beat persistence on all three metrics on this test period. The original 3-day Linear Regression model improved RMSE while making the average absolute error worse. Ridge did not improve on Linear Regression under the settings tested.

## Visualizations

**Historical snow depth at the three stations**

![Historical and monthly average snow depth at the three stations](figures/historical-snow-depth.png)

**Correlation and residuals**

![Correlation heatmap for the historical variables](figures/correlation-matrix.png)

![Training residuals for the one-day and three-day models](figures/residual-analysis.png)

**Final test predictions**

![Actual and predicted snow depths by station and horizon](figures/actual-vs-predicted.png)

[Weather data by Open-Meteo](https://open-meteo.com/) · [Snow observations by USDA NRCS](https://www.nrcs.usda.gov/programs-initiatives/sswf-snow-survey-and-water-supply-forecasting-program)

## Forecasting Example

November 20, 2026 was the latest date with complete inputs for both horizons at all three stations. The notebook applies the training scalers, fitted weights, and snow-depth constraints to that snapshot.

| Station | Observed Nov 20 (in) | Forecast Nov 21 (in) | Forecast Nov 23 (in) |
| --- | ---: | ---: | ---: |
| Mt. Rose | 51 | 50.45 | 50.30 |
| Heavenly | 24 | 23.14 | 24.66 |
| Palisades Tahoe | 36 | 37.01 | 40.26 |

This example replays the forecasts using the saved inputs. [Weather data by Open-Meteo](https://open-meteo.com/)

## Installation and Usage

Use Python 3.13. From a terminal with access to this repository, run the following commands.

```sh
git clone https://github.com/kylinoo/SnowCast-ML.git
cd SnowCast-ML
python -m pip install -r requirements.txt
jupyter lab
```

Open [notebooks/SnowCast.ipynb](notebooks/SnowCast.ipynb) and select **Restart Kernel and Run All Cells** to reproduce the results. Jupyter runs the notebook from the `notebooks/` directory so its relative CSV paths resolve. The saved outputs also let you read the results directly on GitHub.

The clone includes all inputs. For source downloads, use the [NRCS Report Generator](https://wcc.sc.egov.usda.gov/reportGenerator/) with the station IDs above, daily start-of-day values, and the fields `SNWD`, `WTEQ`, `PRCP`, `PREC`, `TAVG`, `TMAX`, and `TMIN` in that order. Download each as CSV. For the forecasts, use the [Previous Runs API](https://open-meteo.com/en/docs/previous-runs-api) with `gem_global`, the station coordinates and elevations in [USDA station metadata](https://www.wcc.nrcs.usda.gov/ftpref/support/air_temp_bias/nrcs_air_temp_unbias.html), and Fahrenheit, inches, and mph. Use the included CSV headers as the exact list of variables and lead suffixes. The snapshots use hourly valid times with both UTC and America/Los_Angeles timestamps. Use the committed snapshots for the closest reproduction because providers can revise their records.

## Limitations and Future Improvements

- The test period starts April 27, 2026 and ends in November 2026. It gives limited evidence about peak-winter conditions, and the plots show errors when snow depth changes suddenly.
- The notebook reports several model iterations against the same test period. A separate winter holdout would give a better estimate of performance on new dates.
- Forecast results depend on the quality and availability of the archived weather inputs. The archive provides fixed lead offsets. Exact forecast publication times remain unverified.
- The predictions apply to monitoring stations. Snow depth and riding conditions can vary across a resort. Automated retrieval of live weather and snowpack data remains a future step.

## Technologies Used

Python, JupyterLab, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

## Author and Acknowledgments

Built by Kyle ([kylinoo](https://github.com/kylinoo)). Thanks to USDA NRCS for the SNOTEL observations and to Open-Meteo and Environment and Climate Change Canada for the archived forecasts.
