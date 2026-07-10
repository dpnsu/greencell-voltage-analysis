# Greencell Voltage Data Analysis

This repository contains a voltage time-series analysis performed as part of the Greencell Mobility internship challenge, focusing on understanding battery behavior through data visualization and statistical analysis.

## Data Overview
The dataset consists of high-frequency voltage readings recorded over time. The signal exhibits repetitive charge–discharge cycles typical of electric vehicle battery operation, with observable degradation trends and transient anomalies.

## Visualisation Review 
- The voltage signal exhibits a strong repetitive cyclic pattern, indicating regular charge–discharge behaviour over time.
- Each cycle shows a rapid voltage drop followed by a relatively slower recovery, characteristic of discharge-dominant operation phases.
- The overall trendline shows a slight downward slope, suggesting gradual voltage degradation across the observed period.
- Periodic deep voltage troughs highlight moments of high load or stress on the system.
- Despite fluctuations, the voltage consistently recovers to high levels, indicating stable operational recovery without permanent failure.

## Analysis Performed
- Voltage vs Timestamp visualisation
- 1000 and 5000 value-based moving averages
- Detection of local peaks and local lows
- Identification of voltage instances below threshold levels
- Detection of accelerating downward discharge slopes

## Files Included
- Jupyter Notebook with full analysis
- CSV files for peaks, lows, low-voltage events, and accelerated drops
- Output plots used for interpretation

## Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- SciPy

This analysis demonstrates how time-series techniques can be applied to EV telemetry data to support battery health monitoring and operational insights.
