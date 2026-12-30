# Forecast Lab

[Run the live demo](https://ts-forecast-lab.github.io/) · [Quick start](https://ts-forecast-lab.github.io/?guide=quick) · [CSV formats](https://ts-forecast-lab.github.io/?guide=csv) · [Benchmark source and reproduction instructions](https://anonymous.4open.science/r/TimeSeriesForecasting-8ECE/)

Explore nine structural regimes, compare forecast errors and run the forecasting benchmark on a new CSV. The website works without signing in. The full model suites run in your Google Colab runtime. A Google account is required for execution. Both examples run on the free CPU tier, subject to availability.

## Software license

Copyright (c) 2026 TimeSeriesForecasting Team. The [MIT License](LICENSE) applies to the team's original software and accompanying software documentation in both the [TimeSeriesForecasting benchmark](https://anonymous.4open.science/r/TimeSeriesForecasting-8ECE/) and the Forecast Lab web demo and notebook. Keep the copyright and license notice when redistributing the software.

The software license excludes the manuscript, data, benchmark records, third-party code, model weights, model derivatives and outputs. See the [benchmark notices](BENCHMARK_NOTICES.md) and [demo notices](THIRD_PARTY_NOTICES.md). The selected M4, Tourism and NN5 observations are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Users retain their rights in their own files.

## Run a comparison

[Download all 96 TS-PCA results](TS-PCA.csv) from Tables D.1 and D.2. Each row reports the normalized MAE and MSE to three decimals for a full dataset and forecast horizon. The `svd` flag marks the truncated SVD branch. The example below uses a three-channel subset of NN5.

| Task | Try the example | Use your own CSV |
| --- | --- | --- |
| [Univariate · 15 methods](https://colab.research.google.com/github/ts-forecast-lab/ts-forecast-lab.github.io/blob/main/TimeSeriesForecasting.ipynb?hl=en#scrollTo=run-univariate) | M4 Hourly T11 | One series with 19–100,000 observations. Hourly data require at least 32. |
| [Multivariate · 12 methods](https://colab.research.google.com/github/ts-forecast-lab/ts-forecast-lab.github.io/blob/main/TimeSeriesForecasting.ipynb?hl=en#scrollTo=run-multivariate) | NN5 Daily T1–T3 | Two to eight aligned, nonconstant variables with 72–100,000 observations each. |

1. Open a task above. If Colab cannot load the notebook from GitHub, [download the notebook](https://ts-forecast-lab.github.io/TimeSeriesForecasting.ipynb) and use **File → Upload notebook** in [Colab](https://colab.research.google.com/).
2. Run the corresponding cell. Select the example or click **Choose CSV**. Check the selected series, frequency and methods. The default univariate run includes [TimesFM 3.0](https://huggingface.co/google/timesfm-3.0-pytorch/blob/main/LICENSE). Its weights and outputs are restricted to noncommercial, non-production use. Deselect it under **Methods** to skip it.
3. Click **Run**. The first run installs dependencies and may download model weights. Check the number of completed methods and read any warnings before comparing errors.
4. Open the downloaded JSON with **Open run JSON** on the website to review the predictions, scores and charts. The file includes input observations. Keep it private if your data are sensitive.

**TS-PCA requires three or more varying channels.** On a two-column panel, Colab offers the other 11 methods. The NN5 example uses T1–T3. The fixed-parameter TS-PCA adapter fits on days 1–632 of this example. It keeps its transformation, groups, orders and coefficients fixed and updates only the observed lags. The [paper tables](https://ts-forecast-lab.github.io/?panel=NN5) report the full 111-channel panel. The [three-channel example](https://ts-forecast-lab.github.io/?series=nn5&view=examples) uses the quick settings.

**Preview CSV** runs Seasonal Naive or the VAR (TFB) reference locally. A CSV selected in Colab is processed in your Google runtime. The default quick runs use one final forecast origin and three epochs for trainable networks. For the full paper protocol, use the benchmark repository above.

## Versions and maintenance

The published website and notebook are versioned together in [Git history](https://github.com/ts-forecast-lab/ts-forecast-lab.github.io/commits/main/). Record the commit when reporting a run. For a stable copy, save the notebook and the matching software and third-party notices. The notebook bundles the 19 benchmark files needed by the demo and verifies them against recorded hashes. Execution is independent of the review mirror. Package installation and pretrained model downloads still require internet access.

The maintenance plan is to keep the demo URL stable, check the two examples after dependency changes and update the notebook and website together. When reporting a problem to the authors, include the version, task, data shape and a redacted error message. Do not attach private observations.
