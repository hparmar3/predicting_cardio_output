# Predicting Cardiac Output from Arterial Blood Pressure
## Overview
This project investigates the estimation of cardiac output (CO) and total peripheral resistance (TPR) using arterial blood pressure (ABP) waveforms. The goal is to explore computational approaches for estimating important cardiovascular parameters non-invasively using routinely collected physiological measurements.

Using patient data from the MIMIC II database, this project implements and evaluates multiple cardiac output estimation algorithms, examining their ability to estimate continuous cardiac output from material blood pressure signals.

## Background
Cardiac output is a key measure of cardiovascular function, representing the volume of blood pumped by the heart per minute. Although clinically important, direct measurement of cardiac output often requires invasive procedures, such as thermodilution.

Arterial blood pressure waveforms provide an opportunity to estimate cardiac output through computational models of the cardiovascular system. This project explores these methods using the Windkessel model, which represents the arterial circulation through its resistance and compliance properties.

## Project Objectives
- Process arterial blood pressure waveforms to identify individual cardiac cycles and extract relevant physiological features
- Estimate continuous cardiac output using multiple ABP-based algorithms
- Implement the Liljestrand cardiac output estimation algorithm and compare its performance with other established methods
- Develop an independent implementation of Parlikar et al. (2007) model-based cardiac output estimator
- Estimate total peripheral resistance using computational cardiovascular models
- Evaluate algorithm performance against thermodilution cardiac output measurements
- Investigate difference in algorithm performance across multiple patients

## Methods
### Data Processing
Physiological data from 282 MIMIC II patients were provided for analysis. The dataset includes:
- Arterial blood pressure waveforms sampled at 125 Hz
- Physiological measurements recorded approximately once per minute
- Thermodilution cardiac output measurements used for calibration and performance evaluation

ABP signals and processed to identify individual pulses and extract waveform characteristics, including:
- Pulse pressure (PP)
- Mean arterial pressure (MAP)
- Heart Rate (HR)
- Beat onset times and other waveform features

### Cardiac Output Estimation
Multiple algorithms are evaluated form estimating cardiac output from arterial blood pressure waveforms.

The project focuses on:
- Liljestrand algorithm
- Other ABP-based cardiac output estimation algorithms described by Sun et al. (2009)
- A model-based estimator implemented from Parlikar et al. (2007)
Thermodilution measurements are used for calibration to enable comparison between estimated and measured cardiac output.

### Cardiovascular Modeling
The Windkessel model is used to represent the relationship between arterial pressure, vascular resistance, vascular compliance, and blood flow.

The model provides a theoretical foundation for estimating cardiac output and total peripheral resistance from arterial pressure measurements.

## Performance Evaluation
Algorithm performance is evaluated by comparing estimated cardiac output against thermodilution measurements.

The analysis includes:
- Continuous cardiac output estimation
- Comparison of multiple estimation algorithms
- Evaluation across different patients
- Assessment of total peripheral resistance over time
- Investigation of calibration methods and estimation accuracy

## References
1. Sun, J. X., et al. (2009). <i> The cardiac output from blood pressure algorithms trial</I>. Critical Care Medicine, 37 (1), 72.
2. Sun, J. X., et al. (2005). <i> Estimating cardiac output from arterial blood pressure waveforms: A critical evaluation using MIMIC II database.</I> Computers in Cardiology, 32, 295.
3. Parlikar, T. A., et al. (2007). <i> Model-based estimation of cardiac output and total peripheral resistance</i>. Computers in Cardiology, 34, 379.

## Project Information
<b> Course: </b> BME 580.433-633 - Introduction to Computational Medicine: The Physiome
<b> Semester: </b> Fall 2026

The project was developed as part of a team-based computational medicine assignment focused on cardiovascular modeling, physiological data analysis, and noninvasive cardiac output estimation.
