# Darband Watershed Rainfall–Runoff Modelling with HEC-HMS

A course-based hydrological modelling project for the Darband watershed in Tehran, Iran. The project develops an event-based rainfall–runoff model in **HEC-HMS** and calibrates its loss, transform, and channel-routing parameters against an observed flood hydrograph.

> **Project status:** Event calibration completed. The model has been calibrated against the 15 April 2013 event; independent validation using a separate storm event has not been documented in this project.

## Project overview

The objective was to construct a hydrological model of the Darband watershed, simulate the rainfall–runoff response to a storm recorded on **15 April 2013**, and calibrate the model using the observed discharge hydrograph at the watershed outlet.

The rainfall event was recorded by the **Kolakchal rain gauge**. The observed discharge hydrograph was provided for the watershed outlet. The model assumes **no baseflow** during the simulation period.

### Model configuration

- **Study area:** Darband watershed, Tehran, Iran
- **Event:** 15 April 2013
- **Rainfall input:** Kolakchal rain gauge
- **Observed flow:** Discharge hydrograph at the watershed outlet
- **Basin discretisation:** 7 subbasins (`Subbasin1`–`Subbasin7`)
- **Channel network:** 3 reaches (`Reach1`–`Reach3`)
- **Flow routing network:** Subbasin contributions are connected through `Junction1` and `Junction2` and routed toward `Break Point 1 / Sink-1` at the outlet
- **Baseflow:** None (zero baseflow assumption)
- **Unit system:** Metric units are used in the project report; confirm the HEC-HMS project unit setting before reusing the model.

## Hydrological methods

| Model component | Method | Role in the model |
|---|---|---|
| Loss | SCS Curve Number (SCS-CN) | Estimates rainfall losses and effective rainfall for each subbasin. |
| Transform | Snyder Unit Hydrograph | Converts effective rainfall to direct runoff hydrographs. |
| Reach routing | Muskingum | Routes and attenuates flow through the three channel reaches. |
| Baseflow | None | Baseflow was set to zero, as specified in the assignment. |

## Calibration approach and reported final parameters

The initial model did not reproduce the observed peak satisfactorily. Calibration was therefore explored in stages, first using the HEC-HMS optimisation tools and then through manual parameter adjustment.

### Automated optimisation trials

The optimisation process was explored for the SCS-CN scale factor, Snyder standard lag, Snyder peaking coefficient, and Muskingum routing parameter `K`. Some automated results were rejected because they were physically implausible or inconsistent with the parameter bounds. Examples documented in the project report include very large Snyder lag values and an optimised Muskingum `K` of 150 hours despite the intended search interval of 0.1–1 hour. These automated values were **not** accepted as final model parameters.

### Manual calibration values

The final manually adjusted values reported for the model are:

| Parameter | Final reported value | Applied to |
|---|---:|---|
| Snyder Standard Lag | 0.35 h | All 7 subbasins |
| Snyder Peaking Coefficient | 0.30 | All 7 subbasins |
| Muskingum `K` | 0.40 h | All 3 reaches |
| Muskingum `X` | 0.20 | All 3 reaches |
| SCS Curve Number (`CN`) | Subbasin-specific values; reported range: 40–95 | Each subbasin |

The observed flood peak is reported as **10.16 m³/s**, with an observed peak time of **10:30**. The project report states that the final manual calibration achieved a close match in peak magnitude and timing. The exact simulated peak value and quantitative goodness-of-fit statistics (for example, NSE, RMSE, or percent error) have not been provided in the available project description and are therefore not claimed here.

### Sensitivity observations recorded during calibration

- Increasing the SCS Curve Number reduces calculated losses and generally increases runoff volume and peak discharge.
- Reducing Snyder Standard Lag produces a narrower, sharper hydrograph and shifts the peak earlier; increasing lag broadens the hydrograph and delays the peak.
- The Snyder Peaking Coefficient affects the height and shape of the unit hydrograph and consequently the simulated peak discharge.
- Increasing Muskingum `K` attenuates the routed flood peak, broadens the hydrograph, and can introduce a small timing delay.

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
