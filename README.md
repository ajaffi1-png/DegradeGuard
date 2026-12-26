# Supplementary file 2. Code and outputs

Charge-Rate and State-of-Charge Stress Penalties in Linear Day-Ahead Scheduling of Microgrid Batteries and Electric-Vehicle Fleets

- `stress_aware_scheduling.ipynb`: the analysis notebook. Open it in Google Colab or Jupyter and run all cells; no GPU is needed.
- `stress_aware_scheduling_results.zip`: the outputs of one complete run of that notebook (tables, schedules, figures, configuration).

Input data: Open Power System Data, time-series package, version 2020-10-06 (https://doi.org/10.25832/time_series/2020-10-06), file `time_series_60min_singleindex.csv`. The notebook downloads it. No synthetic data are used for the electricity series.

The outputs were produced on 26 December 2026 with Python 3.13, NumPy 2.5.3, pandas 3.0.5 and SciPy 1.18.1.

The copy of the public input file that the notebook stores in its results archive was removed from this archive to keep it small; the notebook downloads it again.


Added on 26 December 2026: Section 3.11 and Table 9 (schedules assessed with the semi-empirical ageing model of Xu et al. 2018, reference [19]): the last notebook cell; its three tables are in `additional_results/`. The parameter values were checked against Table I of that paper (LMO cells); the authors should check the stress-function forms in the cell against the equations of the paper before submission. This run was made in the assistant's workspace, not in Colab.


## Added on 26 December 2026 (Section 3.12, Tables 10 and 11)
- `stress_aware_scheduling_v2.ipynb`: the analysis notebook with one added cell (cell 17) that solves the throughput-only schedule at eight wear multipliers and DegradeGuard at five stress multipliers on every eligible day of 2018 and 2019, finds the wear multiplier that matches the energy cost of DegradeGuard on 2018, compares the two with the ageing model of cell 16, and varies the stress thresholds.
- `additional_results/ext_*.csv`: the outputs of that cell.
