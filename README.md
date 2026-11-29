# Predicting Hourly Bike-Share Demand

ITCS 3156 course project by Brian Parker. The project compares an hourly historical baseline, ridge regression, and histogram gradient boosting for hourly Capital Bikeshare rentals. It uses a chronological training, validation, and test split.

## Run in JupyterLab

1. Install the dependencies with `python -m pip install -r requirements.txt` in a Python 3.9 or newer environment.
2. Start JupyterLab from this folder with `jupyter lab`.
3. Open `bike-demand.ipynb` and select **Restart Kernel and Run All Cells**.

The notebook reads `data/hour.csv` from this folder. It prints the date ranges, selected model settings, holdout scores, and peak-demand errors and displays the analysis charts.

## Data attribution

`data/hour.csv` is the unchanged hourly CSV from Hadi Fanaee-T and João Gama's [Bike Sharing dataset](https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset), UCI Machine Learning Repository, [doi:10.24432/C5W894](https://doi.org/10.24432/C5W894). The dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
