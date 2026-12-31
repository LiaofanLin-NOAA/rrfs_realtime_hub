# RRFS Real-Time Monitoring & Notes

This repository provides personal technical notes and links to RRFS real-time prototype experiments, monitoring tools, data assimilation diagnostics, and related resources.

**Disclaimer:** These are personal notes on GSL/AVID RRFSv2 prototype real-time experiments and related resources. This is not an official NOAA/GSL project description or documentation.

## RRFSv2 Real-Time Prototype Experiments

- **RRFSv2X**: Baseline real-time prototype, including deterministic and ensemble runs.
  - `/scratch3/BMC/rtwrfruc/RRFSv2X/NCO_dirs/RRFSv2X/exp`
- **RRFSv2b**: Deterministic and ensemble runs, focusing on atmospheric blending.
  - `/gpfs/f6/bil-fire10-oar/world-shared/mhu/rrfsv2b/RRFSv2b/exp`
- **RRFSv2c**: Deterministic experiment focusing on the Noah-MP land surface model; currently uses background-error covariance from the RRFSv2b ensemble.
  - `/gpfs/f6/bil-pmp/world-shared/llin/rrfsv2c/RRFSv2c/exp`
- **RRFSv2s**: Prototype experiment focusing on smoke and dust.
  - `/gpfs/f6/bil-fire2-oar/world-shared/Eric.James/rrfsv2s/RRFSv2s/exp`


## Real-Time Monitoring & Diagnostics (by GSL and Collaborators)

- [LINK](https://rapidrefresh.noaa.gov/hrrr/MPAS/Welcome.cgi?dsKey=mpas_rrfsv2x_ursa) **RRFSv2X Graphics and Change Logs**: Experimental forecast graphics and links to change logs.
- [LINK](https://rrfsx.github.io/workflow_status/) **RRFSv2X and RRFSv2b Workflow Status**: Real-time workflow status for RRFS prototypes.
- [LINK](https://rapidrefresh.noaa.gov/pyDAmonitor/rrfsv2x/mostrecent/) **RRFSv2X pyDAmonitor**: Real-time data assimilation diagnostics, including observation counts, minimization, and JEDI configurations and logs.


## Real-Time RRFSv2c Verification & Graphics (by GSL and Collaborators)

- [LINK](https://rapidrefresh.noaa.gov/hrrr/MPAS/Welcome.cgi?dsKey=mpas_rrfsv2c_gaea) **RRFSv2c Graphics** — Real-time forecast graphics for the RRFSv2c experiment on Gaea.
- [LINK](https://gsl.noaa.gov/mats/) **RRFSv2c Forecast Verification** — Select `RRFSv2C` under **Data Source** in NOAA GSL’s Model Analysis Tool Suite (MATS).  The following are available: 
  - [LINK](https://gsl.noaa.gov/mats/upperair) `Upper Air (RAOBs/AMDAR)`
  - [LINK](https://gsl.noaa.gov/mats/ceil-vis) `Ceiling and Visibility (METAR)`
  - [LINK](https://gsl.noaa.gov/mats/surface) `Surface (METAR)`
  - [LINK](https://gsl.noaa.gov/mats/precipAccum) `24 Hour / Sub 24 Hour Precipitation (StageIV)`
  - [LINK](https://gsl.noaa.gov/mats/precipitation1hr) `1 Hour Precipitation (MRMS)`
  - [LINK](https://gsl.noaa.gov/mats/radar) `Radar (MRMS)`


## Real-Time Monitoring & Diagnostics (Developed/Maintained by Me)

- **RRFS Ensemble Monitor**: Near-real-time monitoring of ensemble statistics for near-surface and soil variables.
  - [LINK](https://liaofanlin-noaa.github.io/rrfs_monitor/) **Current Monitor**: Ensemble spread and extreme values.
  - [LINK](https://liaofanlin-noaa.github.io/rrfs_monitor/time_series.html) **Time Series**: Historical time series of ensemble statistics and extremes.
- **RRFS Workflow Status and Change Logs**: Real-time workflow monitoring and experiment documentation.
  - [LINK](https://liaofanlin-noaa.github.io/workflow_status/) **Workflow Status**: Real-time workflow monitoring for RRFSv2b-enkf, RRFSv2c-det, and RRFSv2s-det.
  - [LINK](https://liaofanlin-noaa.github.io/workflow_status/rrfsv2c_change_log.txt) **RRFSv2c Change Log**: Record of experiment configurations and updates.
- **RRFS Observation Impact Monitor**: Hourly data assimilation diagnostics by RRFS experiment. The monitor currently includes results from the real-time RRFSv2x RRFSv2c experiments, which assimilate only conventional observations, and from one-day retrospective experiments for May 27, 2024, which assimilate conventional observations and satellite data from ATMS, CrIS, and GOES-ABI.
  - [LINK](https://rrfsx.github.io/rrfs_obs_impact/index.html) **Observation Impact**: Compare observation impact, observation counts, and impact per observation by data type over a selected period.
  - [LINK](https://rrfsx.github.io/rrfs_obs_impact/obs_impact_time_series.html) **OMB/OMA Time Series**: Track observation-minus-background (OMB) and observation-minus-analysis (OMA) departures by data type across hourly cycles.
  - [LINK](https://rrfsx.github.io/rrfs_obs_impact/obs_impact_comparison.html) **Experiment Comparison**: Compare observation impact, observation counts, and impact per observation between any two experiments, including real-time and retrospective runs.

Additional experiment notes and change logs may be linked here as they become publicly available.


## Related Resources

- [LINK](https://github.com/LiaofanLin-NOAA/rrfs_monitor) **RRFS Ensemble Monitor Repository**: Source code for the real-time ensemble monitoring webpage.
  - Monitoring data are committed from HPC Ursa every 12 hours. Older commits are retained.
- [LINK](https://github.com/LiaofanLin-NOAA/workflow_status) **Workflow Status Repository**: Source code for workflow status monitoring.
  - Workflow status JSON files are committed from HPC Gaea every 10 minutes. Older commits are removed through force-pushing to limit repository history.
- [LINK](https://github.com/LiaofanLin-NOAA/rrfs_obs_impact) **RRFS Observation Impact Monitor Repository**: Source code and hourly diagnostic text files.
  - Monitoring data are committed from HPC Gaea every 12 hours. Older commits are retained.



