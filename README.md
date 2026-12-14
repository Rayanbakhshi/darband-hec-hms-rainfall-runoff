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

These observations were obtained from the parameter adjustment exercises conducted for the Darband model.

---

## 5. Model Configuration and Results

The following figures present the main components and results of the hydrological modelling study.

### Basin Model

The HEC-HMS basin model represents the seven subbasins, three river reaches, connecting junctions, and watershed outlet.

![Darband HEC-HMS Basin Model](figures/basin_model.png)

### Watershed Characteristics

The watershed topography and subbasin characteristics provide the geographical and morphometric basis for the hydrological model.

![Darband Watershed Map](figures/watershed_map.png)

### Hydrograph Calibration

The outlet hydrograph was used to compare simulated and observed discharge during the 15 April 2013 rainfall event.

![Observed and Simulated Hydrograph](figures/final_calibration_hydrograph.png)

### Final Calibration Parameters

The final parameter configuration reflects the results of the manual calibration process.

![Final Calibrated Parameters](figures/calibrated_parameters.png)

---

## 6. Repository Contents

The repository contains the HEC-HMS project files, associated model data, GIS-related resources, simulation outputs, and technical documentation.

| File / Directory | Description |
|---|---|
| `Project1_Darband.hms` | Main HEC-HMS project file |
| `Darband.basin` | Basin model configuration |
| `Darband.sqlite` | Project database |
| `Met_1.met` | Meteorologic model configuration |
| `Met_1.dss` | Meteorologic data storage |
| `Control_1.control` | Control specifications |
| `Project1_Darband.gage` | Gage configuration |
| `Project1_Darband.run` | Simulation run configuration |
| `Project1_Darband.dss` | Simulation-related data storage |
| `Project1_Darband.terrain` | Terrain configuration |
| `gis/` | GIS-related project resources |
| `maps/` | Map and spatial resources |
| `results/` | Model results |
| `terrain/` | Terrain-related resources |
| `figures/` | Figures used in this documentation |

Other associated DSS files and supporting project folders are retained to preserve the original HEC-HMS project structure.

---

## 7. Running the Model

The project can be opened and examined in HEC-HMS using the following procedure:

1. Open HEC-HMS.
2. Open the project file `Project1_Darband.hms` from the repository root.
3. Check that the basin model, meteorologic model, gage data, control specifications, and associated DSS records are correctly referenced.
4. Open the saved simulation run.
5. Compute the simulation and inspect the resulting outlet hydrograph.

The repository preserves the project files and their relative folder structure. Keeping these files together is important for maintaining the model's internal references.

---

## 8. Scope and Limitations

This study focuses on the calibration of a single observed rainfall–runoff event, dated 15 April 2013.

The calibration results should be interpreted within the scope of this event-based modelling exercise.

An independent validation using a separate rainfall event is not documented in this project. Therefore, the model should not be considered independently validated.

The available course report also does not provide numerical goodness-of-fit statistics such as Nash–Sutcliffe Efficiency (NSE), Root Mean Square Error (RMSE), or percentage error. No such performance metrics are claimed here.

The final CN values are reported as a subbasin-specific range of 40–95; the individual final values are not tabulated in this documentation.

---

## 9. Software

**Hydrological Modelling Software:** HEC-HMS  
**Study Location:** Darband Watershed, Tehran, Iran  
**Modelling Approach:** Event-based rainfall–runoff simulation and parameter calibration

---

## Academic Context

Engineering Hydrology Course Project

This repository documents the development, calibration, and analysis of an event-based rainfall–runoff model for the Darband watershed using HEC-HMS.

The complete technical report is available in [Darband_Technical_Report.pdf](Darband_Technical_Report.pdf).
