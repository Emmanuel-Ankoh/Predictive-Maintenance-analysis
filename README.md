# Predictive Maintenance Analysis for Industrial Pumps

## Overview
This project analyzes sensor data from an industrial manufacturing system to identify patterns preceding equipment failure. The goal is to enable proactive maintenance and reduce unplanned downtime.

## Dataset
 Source: AI4I 2020 Predictive Maintenance Dataset (UCI Machine Learning Repository)
 Records: 10,000 operational cycles
 Features: Air temperature, process temperature, rotational speed, torque, tool wear

## Key Findings
 Failed machines operate at ~200 rpm higher rotational speed than healthy machines
 Failure events show ~5 Nm higher torque** on average
 Tool wear beyond **200 minutes** correlates with increased failure risk
 Temperature differential (process minus air) is **~3K higher** during failures

## Deliverables
`predictive_maintenance_analysis.ipynb` - Complete Python code with EDA and anomaly detection
 `sensor_analysis.png` - Visualization comparing healthy vs. failed machine parameters
 `predictive_maintenance_report.txt` - Professional summary with recommendations

## Tools Used
 Python (Pandas, NumPy, Matplotlib, Seaborn)
 Google Colab

## How to Run
1. Clone this repository
2. Open the `.ipynb` file in Jupyter Notebook or Google Colab
3. Run all cells sequentially

## Author
Emmanuel Ankoh - Master's in Mathematical Engineering, University of L'Aquila

## Date
April 2026
