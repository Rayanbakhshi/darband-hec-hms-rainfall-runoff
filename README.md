# Darband Watershed Rainfall–Runoff Modelling Using HEC-HMS

An event-based hydrological modelling and calibration study of the Darband watershed, Tehran, Iran, using the Hydrologic Modeling System (HEC-HMS).

---

## Technical Report

**[View / Download the Complete Technical Report (PDF)](Darband_Technical_Report.pdf)**

The technical report documents the watershed characteristics, model development, hydrological methods, automated optimisation attempts, manual calibration process, and sensitivity analysis.

---

## 1. Project Overview

This project develops an event-based rainfall–runoff model for the Darband watershed in Tehran, Iran. The model was developed in HEC-HMS and calibrated using rainfall and observed discharge data associated with the storm event of **15 April 2013**.

The rainfall event was recorded at the Kolakchal rain gauge, while the observed flood hydrograph represents discharge at the watershed outlet.

The main objective was to reproduce the observed runoff response by estimating suitable loss, transform, and channel-routing parameters.

The modelling exercise was carried out under the assumption of zero baseflow.

### Study Area and Model Structure

The Darband watershed was discretised into:

- **7 subbasins:** Subbasin1 to Subbasin7
- **3 river reaches:** Reach1, Reach2, and Reach3
- **2 junctions:** Junction1 and Junction2
- **1 watershed outlet:** Break Point 1 / Sink-1

Runoff generated from the individual subbasins is transferred through the connected channel network and routed towards the watershed outlet.

The catchment characteristics were examined using area and morphometric parameters, including flow path length, channel slope, basin slope, relief, relief ratio, and drainage density.

---

## 2. Hydrological Modelling Methods

Three principal hydrological methods were selected to represent the rainfall–runoff processes and channel routing.

| Model Component | Selected Method | Description |
|---|---|---|
| Loss | SCS Curve Number (SCS-CN) | Estimation of rainfall losses and effective rainfall |
| Transform | Snyder Unit Hydrograph | Transformation of effective rainfall into direct runoff |
| Channel Routing | Muskingum | Flood routing through the three river reaches |
| Baseflow | None | Baseflow assumed to be zero |

### Initial Model Parameters

The initial parameter configuration included:

| Parameter | Initial Value |
|---|---:|
| SCS Curve Number (CN) | 70 |
| Snyder Standard Lag | 1.5 h |
| Snyder Peaking Coefficient | 0.60 |
| Muskingum X | 0.20 |

The initial model simulation did not adequately reproduce the observed flood hydrograph, particularly its peak discharge and timing. Parameter calibration was therefore carried out in several stages.

---

## 3. Model Calibration

Calibration was conducted using two approaches: automated optimisation within HEC-HMS and subsequent manual adjustment of the model parameters.

### 3.1 Automated Optimisation

Several optimisation trials were performed to investigate the influence of the main hydrological parameters.

**SCS Curve Number**

Automated optimisation increased the CN values of the two upstream subbasins, Subbasin1 and Subbasin2, to 93.945 and 88.922, respectively. Lower values were obtained for several other subbasins, with values around 54.687 reported for Subbasins 6 and 7.

Although the simulated peak discharge improved, the timing and overall shape of the hydrograph remained unsatisfactory.

**Snyder Standard Lag**

The optimisation algorithm produced considerably larger lag values than the initial assumptions. For example, values of 11.250 h and 9.8176 h were obtained for Subbasins 1 and 2, respectively.

These results shifted the simulated hydrograph towards later times and produced an excessively broad hydrograph. They were therefore rejected.

**Snyder Peaking Coefficient**

The automated optimisation reduced the coefficient to 0.10 for all subbasins. The resulting hydrograph did not provide a satisfactory improvement and this parameter setting was rejected.

**Muskingum K**

The routing optimisation returned an implausible K value of 150 hours, outside the prescribed search interval of 0.1–1.0 hours. This result was rejected and manual calibration was continued.

### 3.2 Manual Calibration

Following the unsuccessful automated optimisation trials, the parameters were adjusted manually through successive simulations and comparisons of the simulated and observed hydrographs.

The main adjustments included:

1. Reducing the Snyder Standard Lag to improve the timing of the simulated peak.
2. Introducing the subbasin-specific CN values obtained during the earlier optimisation analysis.
3. Adjusting the Snyder Peaking Coefficient to modify the simulated peak discharge.
4. Increasing the Muskingum K parameter to improve flood-wave attenuation.
5. Further adjusting the Snyder parameters to obtain a closer match between the simulated and observed hydrographs.

The final manually adjusted parameter values reported in the study are summarised below.

### Final Calibrated Parameters

| Model Component | Parameter | Final Value | Application |
|---|---|---:|---|
| SCS-CN | Curve Number (CN) | 40–95 | Subbasin-specific values |
| Snyder | Standard Lag | 0.35 h | All 7 subbasins |
| Snyder | Peaking Coefficient | 0.30 | All 7 subbasins |
| Muskingum | K | 0.40 h | All 3 reaches |
| Muskingum | X | 0.20 | All 3 reaches |

The final parameter configuration produced a close agreement between the simulated and observed hydrographs in terms of peak magnitude and timing, as reported in the course study.

The observed peak discharge was **10.16 m³/s**, occurring at approximately **10:30**.

---

## 4. Sensitivity Analysis

The effects of the main model parameters were examined during the manual calibration process.

**SCS Curve Number (CN)**

Increasing CN reduces calculated rainfall losses and increases effective rainfall, generally resulting in greater runoff volume and higher peak discharge.

**Snyder Standard Lag**

Reducing the standard lag produces a sharper and narrower hydrograph and shifts the peak towards earlier times. Increasing the lag broadens the hydrograph and delays the peak.

**Snyder Peaking Coefficient**

This parameter influences the magnitude and shape of the Snyder unit hydrograph and consequently affects the simulated peak discharge.

**Muskingum K**

Increasing K in the routing reaches results in greater attenuation of the flood peak, a broader hydrograph, and a slight delay in peak timing.

These are observations from the calibration exercises for this model, not universal parameter-response rules for every watershed or event.

## Repository contents

Keep the original HEC-HMS project files together and preserve their relative paths. A suggested repository layout is:

```text
.
├── README.md
├── .gitignore
├── Project1_Darband.hms
├── Darband.basin
├── Met_1.met
├── Project1_Darband.gage
├── Project1_Darband.run
├── Control_1.control
├── *.dss
├── Darband.sqlite
├── Project1_Darband.terrain
├── basinStates/
├── data/
├── datavar/
├── ensemble/
├── forecast/
├── frequency/
├── gis/
├── maps/
├── montecarlo/
├── optimizer/
├── results/
├── terrain/
├── figures/
│   ├── basin_model.png
│   ├── hydrograph_calibration.png
│   └── parameter_summary.png
└── docs/
    └── technical_report_redacted.pdf
```

This is a **suggested presentation structure**, not a claim that every listed figure or report is already included. Add only files that actually exist. In this layout, the contents of the original `Project1_Darband` folder are placed directly in the repository root, so `Project1_Darband.hms` remains alongside its companion HEC-HMS files. Preserve all original internal folder names and relative paths.

The original folder also contains generated `.log` and `.out` files and an `.access` file. Review these before publication because diagnostic logs may contain local computer paths or other incidental information. Keep an untouched backup; do not remove or rename files from the original HEC-HMS project. HEC documentation identifies `.log` and `.out` as generated diagnostic files and `.access` as a control file, and warns that external changes can leave project files unsynchronised.

## Opening and running the model

1. Install HEC-HMS. The exact software version used to create this project should be recorded here after checking **Help → About** in HEC-HMS.
2. Download or clone this repository.
3. Open the repository folder in HEC-HMS and select `Project1_Darband.hms` from the repository root.
4. Check that the basin model, meteorologic model, gage data, control specifications, DSS records, terrain, and any GIS or map layers are found correctly.
5. Select the saved simulation run (`Project1_Darband` / the run configured in the project) and compute it.
6. Compare the simulated outlet hydrograph with the observed discharge data. Check the time window, time interval, units, and parameter values before interpreting the result.

The project should be tested from the repository copy, not only from the original computer-specific folder. If HEC-HMS reports missing data, restore the referenced project files or update the paths from within HEC-HMS; do not rename or move individual model files manually.

## Figures and reporting

For a useful technical portfolio entry, include genuine screenshots or exported figures from the model, with captions and units:

1. Basin model map showing the seven subbasins, three reaches, junctions, and outlet.
2. Observed versus simulated outlet hydrograph, with the event date, time axis, and discharge units clearly labelled.
3. A table of the final subbasin-specific CN values and the final Snyder and Muskingum parameters.
4. A short summary of calibration attempts, rejected optimisation results, limitations, and any validation work completed later.

Do not create or imply figures, performance metrics, or validation results that were not actually calculated.

## Data, reproducibility, and limitations

- The model is event-based and the documented calibration uses the 15 April 2013 storm. A separate event is required for an independent validation assessment.
- The available project description does not provide a complete per-subbasin final CN table, the exact HEC-HMS version, or numerical goodness-of-fit metrics. Add these only after verifying them from the saved model and results.
- Before making the repository public, confirm that the rainfall, discharge, DEM, GIS layers, maps, and any course-provided material may be redistributed. If redistribution is not permitted, do not upload those source datasets; provide a description of their provenance and access restrictions instead.
- Remove personal identifiers, student numbers, signatures, private file paths, and other personal information from reports, screenshots, and model metadata before publication.

## Software

- **HEC-HMS:** version to be confirmed from the original installation (`Help → About`).
- **Platform used for the project:** Windows (based on the project environment shown in the submitted screenshot).

## Academic context

Prepared as an Engineering Hydrology course project. The repository documents the modelling workflow and calibration decisions for educational and portfolio purposes; it should not be treated as an independently validated operational flood-forecasting model.

## Author and contact

Add your preferred professional name and a contact method here, or link to your GitHub profile. Do not publish student or other private identifiers.


## Basin Model

The Darband watershed was represented by seven subbasins and three river reaches connected through junctions.

![HEC-HMS basin model showing seven subbasins and three reaches](figures/basin_model.png)

## Watershed Characteristics

The watershed was delineated and characterized using topographic and morphometric parameters.

![Darband watershed map](figures/watershed_map.png)

## Model Calibration and Results

The simulated hydrograph was compared with the observed discharge hydrograph to assess the calibration performance.

![Observed and simulated discharge hydrographs](figures/final_calibration_hydrograph.png)

## Calibrated Model Parameters

The following figure summarizes the final parameter values used in the manually calibrated model.

![Final calibrated HEC-HMS parameters](figures/calibrated_parameters.png)

## Calibration Process

The following figure illustrates selected stages of the manual calibration process.

![Comparison of calibration iterations](figures/calibration_iterations.png)
