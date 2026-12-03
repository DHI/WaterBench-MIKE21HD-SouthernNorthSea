# Hydrodynamic model of the Southern North Sea: MIKE21 model setup, outputs and observation data

## Description

**MIKE 21 Flow Model FM** is a hydrodynamic modeling system based on a flexible mesh approach, used for oceanographic, coastal, and estuarine applications. This repository includes a highly simplified model setup and 2-year simulation results for a region in the Southern North Sea, as well as observational data and code for model validation.

This dataset is part of the **WaterBench** series by DHI, supporting open research on water-related challenges. It is intended for **educational and research purposes only**, such as model validation, parameter calibration, and machine learning applications. The model mesh has been reduced from over 150,000 to ~8,000 elements compared to our operational model, and inputs are coarser in time and space, resulting in increased error (e.g., typical RMSE in water levels increases from ~8 cm to 15–20 cm). **Results must not be used for decision-making.**

Files:

* **README**. Description of dataset with details on citations, data processing, and background information. 
* **WaterBench-MIKE21HD-SouthernNorthSea.zip**: model setup, input data (e.g., boundary conditions), observational data, and code for data exploration and model validation. Wind input is provided separately.
* **MIKE21HD-SouthernNorthSea-output.zip**: 2-years model result files `Area.dfsu` and `Points.dfs0` (~4 GB).
* **MIKE21HD-SouthernNorthSea-input.zip**: wind input data (`wind.dfs2`) for the model (~0.5 GB); place this file in the `input/` folder.

## Changes in v2

* **Corrected boundary data.** The North and South boundary files (`IJV_BC_North_downsampled.dfs1`, `IJV_BC_South_downsampled.dfs1`) were built by joining separate 2022 and 2023 files, which overlap from 25 to 31 December 2022. In v1, the overlapping time steps were wrongly taken from the spin-up period at the start of the 2023 file, resulting in values close to zero on 25 December 2022. In v2, the files have been rebuilt so that the overlapping time steps come from the 2022 file.
* **New simulation results.** The model has been re-run with the corrected boundary data using MIKE 2027. All model results (`Area.dfsu`, `Points.dfs0`, and the extract in `output_sample/`), the log file and the validation figures have been replaced.
* **Observation data reorganised.** Observations are now stored as one `.dfs0` file per station, and a single `stations.csv` file lists all stations. `requirements.txt` has moved to the repository root.


## DOI

10.5281/zenodo.24684155

## Contributors

* Freja Petersen
* Jesper Sandvig Mariegaard

## Publication date

2026-12-03

## Funding

Danish Ministry of Higher Education and Science

## Software

https://github.com/DHI/WaterBench-MIKE21HD-SouthernNorthSea