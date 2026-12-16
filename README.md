# Real-Time Motor Vibration Data Acquisition and Health Comparison Using Two Sensors

![Arduino](https://img.shields.io/badge/Arduino-Uno-00979D?style=for-the-badge)
![MATLAB](https://img.shields.io/badge/MATLAB-Data%20Analysis-orange?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Avionics-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

<div align="center">

### M.Tech – Avionics | First Year – Second Semester | Mini Project

**Jawaharlal Nehru Technological University Kakinada (JNTUK)**

</div>

---

## Abstract

This project presents the design and implementation of a real-time motor vibration data acquisition and condition monitoring system using Arduino Uno, two vibration sensors, an L298N motor driver, and MATLAB.

The experimental setup captures vibration measurements from two different locations on a DC motor under healthy and damaged operating conditions. Motor operation is controlled through Pulse Width Modulation (PWM) using a potentiometer, while vibration measurements are continuously acquired and stored on an SD card in CSV format.

The acquired data is processed in MATLAB using Root Mean Square (RMS) analysis, moving-average smoothing, statistical analysis, correlation analysis, and linear regression.

The experimental results demonstrate measurable differences in sensor output characteristics between healthy and damaged motor conditions. The project provides a low-cost experimental platform for studying vibration-based condition monitoring, sensor response characteristics, and motor health assessment.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [System Architecture](#system-architecture)
- [Hardware Components](#hardware-components)
- [Software Requirements](#software-requirements)
- [Hardware Connections](#hardware-connections)
- [Working Principle](#working-principle)
- [Data Acquisition](#data-acquisition)
- [Mathematical Analysis](#mathematical-analysis)
- [MATLAB Data Processing](#matlab-data-processing)
- [Experimental Results](#experimental-results)
- [Key Findings](#key-findings)
- [Avionics Applications](#avionics-applications)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)
- [Conclusion](#conclusion)
- [Author](#author)

---

## Project Overview

| Parameter | Description |
|---|---|
| Project Title | Real-Time Motor Vibration Data Acquisition and Health Comparison Using Two Sensors |
| Project Type | Hardware and Software Integrated Mini Project |
| Academic Programme | M.Tech – Avionics |
| Semester | First Year – Second Semester |
| Domain | Condition Monitoring and Data Acquisition |
| Microcontroller | Arduino Uno |
| Motor | DC Motor |
| Motor Driver | L298N |
| Number of Sensors | 2 |
| Sensor Interface | Analog and Digital |
| Speed Control | PWM |
| Data Storage | SD Card |
| Data Format | CSV |
| Analysis Platform | MATLAB |
| ADC Resolution | 10-bit |
| Sampling Interval | Approximately 100 ms |
| Sampling Frequency | Approximately 10 Hz |
| Motor Conditions | Healthy and Damaged |
| Project Status | Completed |

---

## Problem Statement

Rotating electrical machines experience mechanical vibrations during operation. Changes in vibration characteristics may indicate mechanical imbalance, misalignment, looseness, bearing degradation, or other operational abnormalities.

Continuous monitoring of these vibration characteristics can support early identification of changes in machine condition.

Conventional industrial vibration monitoring systems can be expensive for small-scale academic and experimental applications.

This project investigates a low-cost, dual-sensor vibration monitoring system capable of acquiring, recording, and comparing motor sensor responses under different operating conditions.

---

## Project Objectives

- Develop a real-time vibration data acquisition system.
- Acquire vibration measurements using two independent sensors.
- Control DC motor operation using PWM.
- Record sensor measurements on an SD card.
- Compare healthy and damaged motor conditions.
- Analyse vibration response at different PWM values.
- Calculate RMS vibration characteristics.
- Perform statistical analysis using MATLAB.
- Evaluate sensor sensitivity and response variations.
- Investigate the relationship between PWM and vibration measurements.
- Develop a low-cost motor condition monitoring platform.
- Explore applications in predictive maintenance and avionics health monitoring.

---

## System Architecture

```mermaid
flowchart TD

    A[Potentiometer] --> B[Arduino Uno]
    B -->|PWM Signal| C[L298N Motor Driver]
    C --> D[DC Motor]

    D -->|Mechanical Vibrations| E[Vibration Sensor 1]
    D -->|Mechanical Vibrations| F[Vibration Sensor 2]

    E -->|Analog and Digital Signals| B
    F -->|Analog and Digital Signals| B

    B --> G[SD Card Module]
    G --> H[CSV Data Storage]

    H --> I[MATLAB Data Processing]

    I --> J[RMS Analysis]
    I --> K[Statistical Analysis]
    I --> L[Regression Analysis]
    I --> M[Correlation Analysis]

    J --> N[Motor Health Comparison]
    K --> N
    L --> N
    M --> N

    style A fill:#90CAF9,color:#000
    style B fill:#80CBC4,color:#000
    style C fill:#FFCC80,color:#000
    style D fill:#FFAB91,color:#000
    style E fill:#A5D6A7,color:#000
    style F fill:#A5D6A7,color:#000
    style G fill:#B39DDB,color:#000
    style I fill:#81D4FA,color:#000
    style N fill:#FFD54F,color:#000
```

---

## Hardware Components

| S.No | Component | Quantity | Function |
|---|---|---|---|
| 1 | Arduino Uno | 1 | Data acquisition and motor control |
| 2 | DC Motor | 1 | Experimental rotating machine |
| 3 | L298N Motor Driver | 1 | Motor driving and speed control |
| 4 | Potentiometer | 1 | PWM command adjustment |
| 5 | Vibration Sensor Modules | 2 | Vibration measurement |
| 6 | SD Card Module | 1 | Data logging |
| 7 | SD Card | 1 | Data storage |
| 8 | DC Power Supply/Battery | 1 | Power supply |
| 9 | Computer | 1 | Programming and MATLAB analysis |
| 10 | Breadboard | 1 | Circuit prototyping |
| 11 | Jumper Wires | As required | Electrical connections |

### Arduino Uno

Arduino Uno serves as the central processing unit of the experimental setup.

Its primary functions include:

- Analog sensor data acquisition
- Potentiometer measurement
- PWM signal generation
- Motor driver control
- Timestamp generation
- SD card communication
- CSV data logging

### Vibration Sensors

Two vibration sensor modules are mounted at different locations on the DC motor to capture variations in mechanical vibration response.

The sensor modules provide:

- Analog output (AO)
- Digital threshold output (DO)

The analog outputs are used for quantitative data analysis. The digital outputs are used as threshold indicators.

### L298N Motor Driver

The L298N motor driver interfaces the Arduino Uno with the DC motor.

It enables:

- PWM-based motor control
- Motor direction control
- External motor power supply
- Variable operating conditions

### SD Card Module

The SD card module stores experimental measurements for offline data analysis using MATLAB.

---

## Software Requirements

| Software | Purpose |
|---|---|
| Arduino IDE | Embedded programming |
| MATLAB | Signal processing and statistical analysis |
| Arduino Serial Monitor | Data monitoring and debugging |
| CSV-compatible software | Experimental data inspection |

### Arduino Libraries

- SPI.h
- SD.h

### MATLAB Functions

- readtable()
- mean()
- max()
- min()
- std()
- rms()
- movmean()
- corrcoef()
- polyfit()
- polyval()
- plot()
- scatter()
- bar()

---

## Hardware Connections

### Potentiometer Connections

| Potentiometer | Arduino Uno |
|---|---|
| VCC | 5V |
| GND | GND |
| Middle Pin | A0 |

### Vibration Sensor Connections

| Sensor Terminal | Arduino Uno |
|---|---|
| Sensor 1 VCC | 5V |
| Sensor 1 GND | GND |
| Sensor 1 AO | A1 |
| Sensor 1 DO | D2 |
| Sensor 2 VCC | 5V |
| Sensor 2 GND | GND |
| Sensor 2 AO | A2 |
| Sensor 2 DO | D3 |

### L298N Motor Driver Connections

| L298N Terminal | Connection |
|---|---|
| ENA | Arduino D9 |
| IN1 | Arduino D8 |
| IN2 | Arduino D7 |
| GND | Common GND |
| Motor Output | DC Motor |
| Motor Supply | External DC Supply |

### SD Card Module Connections

| SD Card Module | Arduino Uno |
|---|---|
| VCC | 5V-compatible module supply |
| GND | GND |
| CS | D10 |
| MOSI | D11 |
| MISO | D12 |
| SCK | D13 |

---

## Working Principle

The proposed system operates through five major stages.

### Stage 1 – Motor Speed Control

The potentiometer generates an analog voltage that is measured by the Arduino Uno.

The acquired ADC value is mapped to a PWM command between 0 and 255.

The generated PWM signal is supplied to the L298N motor driver to control the DC motor.

### Stage 2 – Vibration Measurement

During motor operation, mechanical vibrations are detected by two vibration sensor modules positioned at different locations.

Both analog sensor outputs are acquired through the Arduino analog input channels.

### Stage 3 – Data Acquisition

Arduino continuously records the following parameters:

- Timestamp
- Potentiometer ADC value
- Motor PWM command
- Sensor 1 analog output
- Sensor 2 analog output

### Stage 4 – Data Storage

The acquired measurements are stored on an SD card in CSV format at approximately 100 ms intervals.

Separate recordings are collected for healthy and damaged motor conditions.

### Stage 5 – MATLAB Analysis

The acquired CSV files are imported into MATLAB for preprocessing, RMS calculation, statistical analysis, regression analysis, and graphical comparison.

---

## Data Acquisition

### Acquisition Parameters

| Parameter | Value |
|---|---|
| ADC Resolution | 10-bit |
| ADC Range | 0–1023 |
| PWM Resolution | 8-bit |
| PWM Range | 0–255 |
| Sampling Interval | Approximately 100 ms |
| Sampling Frequency | Approximately 10 Hz |
| Number of Analog Vibration Channels | 2 |
| RMS Window Size | 10 samples |
| Moving Average Window | 3 RMS points |
| Storage Format | CSV |

### CSV Data Structure

```csv
Timestamp,PotValue,MotorSpeed,VibSensor1,VibSensor2
```

### Data Description

| Column | Description | Unit |
|---|---|---|
| Timestamp | Acquisition time | ms |
| PotValue | Potentiometer reading | ADC |
| MotorSpeed | Motor PWM command | PWM count |
| VibSensor1 | Sensor 1 analog output | ADC |
| VibSensor2 | Sensor 2 analog output | ADC |

The MotorSpeed column represents the PWM command. Actual motor RPM was not measured independently.

The recorded vibration measurements are raw ADC readings. They are not calibrated acceleration measurements in g or m/s².

---

## Mathematical Analysis

### 1. PWM Calculation

The potentiometer ADC reading is converted into an 8-bit PWM command.

$$
PWM=\frac{ADC_{pot}}{1023}\times255
$$

Where:

- ADCpot = Potentiometer ADC reading
- PWM = Motor control command

### 2. PWM Duty Cycle

$$
Duty\ Cycle=\frac{PWM}{255}\times100
$$

### 3. Mean Value

The arithmetic mean represents the average sensor output.

$$
\mu=\frac{1}{N}\sum_{i=1}^{N}x_i
$$

### 4. Root Mean Square

RMS represents the overall magnitude of the recorded sensor signal.

$$
RMS=\sqrt{\frac{1}{N}\sum_{i=1}^{N}x_i^2}
$$

A window size of 10 samples is used for RMS trend analysis.

### 5. Standard Deviation

Standard deviation measures the variation of sensor readings around their mean.

$$
\sigma=\sqrt{\frac{\sum_{i=1}^{N}(x_i-\mu)^2}{N-1}}
$$

### 6. ADC Range

$$
Range=X_{max}-X_{min}
$$

### 7. Coefficient of Variation

The coefficient of variation measures relative signal variability.

$$
CV=\frac{\sigma}{|\mu|}\times100
$$

### 8. Moving Average

Moving-average smoothing is applied to the calculated RMS values.

$$
MA_k=\frac{1}{M}\sum_{i=0}^{M-1}RMS_{k-i}
$$

A three-point moving-average window is used to improve trend visualization.

### 9. Pearson Correlation Coefficient

The correlation coefficient evaluates the linear relationship between PWM and sensor output.

$$
r=\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}
{\sqrt{\sum(x_i-\bar{x})^2\sum(y_i-\bar{y})^2}}
$$

### 10. Linear Regression

The relationship between PWM and sensor measurements is represented using a first-order regression model.

$$
Y=mX+c
$$

Where:

- X = PWM command
- Y = Sensor output
- m = Regression slope
- c = Regression intercept

### 11. Coefficient of Determination

$$
R^2=1-\frac{\sum(y_i-\hat{y}_i)^2}
{\sum(y_i-\bar{y})^2}
$$

### 12. Normalized Test Duration

The healthy and damaged motor recordings have different durations.

Normalized test duration is used to compare their signal trends.

$$
T_{normalized}=\frac{t-t_{start}}{t_{end}-t_{start}}\times100
$$

---

## MATLAB Data Processing

The experimental data is processed through the following workflow.

```mermaid
flowchart TD

    A[Import CSV Files] --> B[Remove Invalid Measurements]
    B --> C[Timestamp Processing]
    C --> D[Separate Sensor Channels]
    D --> E[10-Sample RMS Calculation]
    E --> F[Moving Average Smoothing]
    F --> G[Normalized Test Duration]

    D --> H[Statistical Analysis]
    D --> I[PWM Correlation Analysis]
    D --> J[Linear Regression]

    G --> K[Healthy vs Damaged Comparison]
    H --> K
    I --> K
    J --> K

    K --> L[Graphical Visualization]
    L --> M[Motor Condition Assessment]
```

### Data Preprocessing

- Import healthy and damaged motor datasets.
- Remove invalid and non-finite measurements.
- Sort measurements according to timestamps.
- Separate Sensor 1 and Sensor 2 measurements.
- Calculate windowed RMS values.
- Apply moving-average smoothing.
- Normalize the test duration.
- Calculate statistical parameters.
- Generate comparative plots.

### Analysed Parameters

- Minimum ADC value
- Maximum ADC value
- ADC range
- Mean value
- Standard deviation
- Root mean square
- Coefficient of variation
- Correlation coefficient
- Regression slope
- Coefficient of determination

---

## Experimental Results

The following results are obtained from the experimental project report.

### 1. Sensor Response Comparison

| Parameter | Sensor 1 | Sensor 2 |
|---|---:|---:|
| ADC Range | 0–1008 | 0–1020 |
| Approximate Mean | 765 | 795 |
| Sensitivity | Moderate | High |
| Stability | More Stable | More Fluctuating |
| Correlation Coefficient | 0.7421 | 0.6815 |
| R² Value | 0.5508 | 0.4643 |

Sensor 1 exhibited a stronger linear relationship with the motor PWM command during the reported experiment.

### 2. Linear Regression Results

#### Sensor 1

$$
Vibration_1=1.2345(PWM)+542.3
$$

$$
R^2=0.5508
$$

#### Sensor 2

$$
Vibration_2=0.9876(PWM)+598.7
$$

$$
R^2=0.4643
$$

The regression results indicate that motor PWM explains part of the variation in the recorded sensor measurements. Other factors, including sensor mounting location and mechanical operating conditions, may also influence the measured response.

### 3. Healthy and Damaged Motor Comparison

| Sensor | Condition | Minimum ADC | Maximum ADC | ADC Range |
|---|---|---:|---:|---:|
| Sensor 1 | Healthy | 0 | 1009 | 1009 |
| Sensor 1 | Damaged | 0 | 1023 | 1023 |
| Sensor 2 | Healthy | 0 | 1020 | 1020 |
| Sensor 2 | Damaged | 0 | 1023 | 1023 |

### 4. Statistical Analysis

| Sensor | Condition | Mean | Standard Deviation | RMS | CV (%) |
|---|---|---:|---:|---:|---:|
| Sensor 1 | Healthy | 852.94 | 309.97 | 907.25 | 36.34 |
| Sensor 1 | Damaged | 460.80 | 446.60 | 640.65 | 96.92 |
| Sensor 2 | Healthy | 751.05 | 341.65 | 824.74 | 45.49 |
| Sensor 2 | Damaged | 350.27 | 413.41 | 540.78 | 118.03 |

### 5. RMS Comparison

| Sensor | Healthy RMS | Damaged RMS | Reduction |
|---|---:|---:|---:|
| Sensor 1 | 907.25 | 640.65 | 29.39% |
| Sensor 2 | 824.74 | 540.78 | 34.43% |

### 6. Coefficient of Variation Comparison

| Sensor | Healthy CV | Damaged CV |
|---|---:|---:|
| Sensor 1 | 36.34% | 96.92% |
| Sensor 2 | 45.49% | 118.03% |

### 7. Standard Deviation Comparison

| Sensor | Healthy STD | Damaged STD |
|---|---:|---:|
| Sensor 1 | 309.97 | 446.60 |
| Sensor 2 | 341.65 | 413.41 |

### Result Interpretation

Both sensors exhibited higher standard deviation and coefficient of variation under the damaged motor condition.

The damaged motor recordings also exhibited lower mean and raw RMS values.

Because the measurements represent uncalibrated ADC outputs, lower raw RMS values cannot independently establish a reduction in physical vibration amplitude.

The increased signal variability provides an important observation for further investigation into vibration-based motor condition monitoring.

---

## Key Findings

- Both sensors detected changes in motor operating conditions.
- Sensor 1 demonstrated a stronger correlation with PWM.
- Sensor 2 exhibited greater relative variability under the damaged condition.
- Sensor mounting locations influenced the measured response characteristics.
- Damaged motor recordings exhibited increased standard deviation.
- The coefficient of variation increased considerably for both sensors.
- RMS analysis provided a convenient method for comparing recorded signal magnitudes.
- Moving-average smoothing improved vibration trend visualization.
- Dual-sensor measurements provided complementary information.
- Arduino-based data acquisition successfully supported offline MATLAB analysis.

---

## How to Run the Project

### Step 1 – Hardware Assembly

- Connect the Arduino Uno with the L298N motor driver.
- Connect both vibration sensors.
- Connect the potentiometer.
- Connect the SD card module.
- Verify the hardware connections and power supply requirements.

### Step 2 – Arduino Programming

- Open Arduino IDE.
- Select Arduino Uno.
- Select the appropriate COM port.
- Open the data acquisition program.
- Upload the program to the Arduino Uno.

### Step 3 – Data Acquisition

- Initialize the SD card.
- Record the healthy motor measurements.
- Vary the PWM command using the potentiometer.
- Record measurements from both vibration sensors.
- Repeat the experiment using the damaged motor condition.
- Store the recordings in separate CSV files.

### Step 4 – MATLAB Analysis

- Transfer the CSV files to the MATLAB working directory.
- Import the healthy and damaged datasets.
- Verify the column names.
- Execute the MATLAB analysis program.
- Generate RMS and statistical comparison graphs.

### Step 5 – Result Evaluation

- Compare the sensor responses.
- Evaluate RMS characteristics.
- Calculate statistical parameters.
- Analyse PWM correlation.
- Compare healthy and damaged motor conditions.

---

## Experimental Dataset

The original MATLAB analysis references the following files.

| Filename | Description |
|---|---|
| Mini.csv | Healthy motor measurements |
| GANI.CSV | Damaged motor measurements |
| mini_proj_doc1.pdf | Experimental project documentation |

### Healthy Motor Dataset Columns

- Time_ms
- Vib_AO1
- Vib_AO2

### Damaged Motor Dataset Columns

- Timestamp
- VibSensor1
- VibSensor2

The original recordings use different column names. The MATLAB import section must match the corresponding CSV headers.

---

## Project Documentation

The complete experimental documentation includes:

- Experimental aim
- Hardware requirements
- Circuit connections
- System block diagram
- Theoretical background
- Arduino source code
- MATLAB analysis code
- Experimental procedure
- Sensor response graphs
- RMS comparison graphs
- Statistical results
- Experimental observations

[View Complete Mini Project Report](mini_proj_doc1.pdf)

---

## Avionics Applications

Vibration monitoring is an important research area in aircraft health management and aerospace maintenance.

The measurement and analysis techniques explored in this project provide a foundation for studying:

- Aircraft electric motor condition monitoring
- UAV propulsion system monitoring
- Aircraft actuator health assessment
- Rotating machinery diagnostics
- Aircraft cooling fan monitoring
- Electromechanical equipment monitoring
- Health and Usage Monitoring Systems (HUMS)
- Condition-Based Maintenance (CBM)
- Predictive maintenance
- Aerospace sensor data acquisition
- Aircraft equipment reliability analysis
- Integrated Vehicle Health Management (IVHM)

The current experimental platform is a laboratory-scale DC motor monitoring system. Aerospace deployment would require calibrated instrumentation, higher sampling rates, environmental testing, and appropriate validation.

---

## Advantages

- Low-cost hardware implementation
- Real-time sensor data acquisition
- Dual-sensor measurement capability
- Adjustable motor operating conditions
- Portable experimental setup
- Independent SD card data storage
- MATLAB-based signal analysis
- Simple hardware architecture
- Expandable monitoring framework
- Suitable for academic research

---

## Limitations

- The vibration measurements are uncalibrated ADC values.
- The approximate sampling frequency is limited to 10 Hz.
- High-frequency vibration components cannot be reliably characterized.
- Actual motor RPM is not independently measured.
- Sensor mounting location influences measurement characteristics.
- ADC saturation may affect the recorded signal.
- Raw RMS values include the sensor signal's DC component.
- The current experiment compares two motor conditions.
- Specific mechanical fault categories have not been independently classified.
- The analysis is performed offline using MATLAB.
- Generalization to other motors requires additional experiments.

---

## Future Enhancements

### Advanced Sensor Integration

- [ ] Calibrated MEMS accelerometers
- [ ] Three-axis vibration measurement
- [ ] Optical RPM measurement
- [ ] Motor current monitoring
- [ ] Temperature monitoring
- [ ] Multi-sensor data fusion

### Advanced Signal Processing

- [ ] Fast Fourier Transform (FFT)
- [ ] Power Spectral Density (PSD)
- [ ] Short-Time Fourier Transform (STFT)
- [ ] Wavelet Transform
- [ ] Envelope Analysis
- [ ] Crest Factor Analysis
- [ ] Kurtosis and Skewness Analysis
- [ ] DC-removed RMS Analysis
- [ ] Higher-frequency data acquisition

### Artificial Intelligence and Machine Learning

- [ ] Support Vector Machine
- [ ] Random Forest Classification
- [ ] Artificial Neural Networks
- [ ] Convolutional Neural Networks
- [ ] LSTM-Based Health Monitoring
- [ ] Automated Anomaly Detection
- [ ] Remaining Useful Life Estimation

### Real-Time Monitoring

- [ ] MATLAB App Designer Dashboard
- [ ] ESP32 Wireless Data Acquisition
- [ ] IoT-Based Condition Monitoring
- [ ] Cloud Data Storage
- [ ] Automatic Fault Notifications
- [ ] Real-Time Health Index
- [ ] Digital Twin Integration

---

## Skills Developed

### Embedded Systems

- Arduino programming
- Analog sensor interfacing
- Digital sensor interfacing
- PWM generation
- SPI communication
- SD card data logging
- Hardware integration

### Signal Processing

- RMS analysis
- Moving-average filtering
- Statistical feature extraction
- Correlation analysis
- Regression analysis
- Signal visualization

### MATLAB

- Experimental data processing
- CSV file handling
- Data preprocessing
- Statistical computation
- Comparative analysis
- Engineering data visualization

### Avionics Engineering

- Sensor instrumentation
- Data acquisition systems
- Condition monitoring
- System health assessment
- Experimental validation
- Engineering documentation

---

## Technologies Used

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-FF6600?style=for-the-badge)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Embedded Systems](https://img.shields.io/badge/Embedded-Systems-green?style=for-the-badge)
![Signal Processing](https://img.shields.io/badge/Signal-Processing-purple?style=for-the-badge)

---

## Project Status

| Development Stage | Status |
|---|---|
| Hardware Selection | Completed |
| Circuit Design | Completed |
| Hardware Integration | Completed |
| Arduino Programming | Completed |
| Dual-Sensor Interfacing | Completed |
| PWM Motor Control | Completed |
| SD Card Data Logging | Completed |
| Healthy Motor Data Collection | Completed |
| Damaged Motor Data Collection | Completed |
| MATLAB Data Processing | Completed |
| RMS Analysis | Completed |
| Statistical Analysis | Completed |
| Correlation Analysis | Completed |
| Regression Analysis | Completed |
| Experimental Documentation | Completed |
| Frequency Domain Analysis | Future Work |
| Machine Learning Classification | Future Work |
| Automated Predictive Maintenance | Future Work |

---

## Conclusion

A real-time motor vibration data acquisition system was successfully developed using Arduino Uno, two vibration sensors, an L298N motor driver, and an SD card module.

Experimental measurements were collected under healthy and damaged motor conditions and subsequently analysed using MATLAB.

The statistical analysis revealed measurable differences in mean, standard deviation, RMS, and coefficient of variation between the two motor conditions.

Sensor 1 exhibited a stronger linear correlation with PWM, while Sensor 2 demonstrated greater relative variability under the damaged condition.

The project demonstrates the feasibility of using a low-cost embedded data acquisition system for comparative motor condition monitoring.

The experimental platform provides a foundation for future research in calibrated vibration analysis, intelligent fault diagnosis, predictive maintenance, and aerospace equipment health monitoring.

---

## Author

### Mangali Madhu Sudhan

**M.Tech – Avionics**

Jawaharlal Nehru Technological University Kakinada (JNTUK)

Kakinada, Andhra Pradesh, India

### Research Interests

- Avionics Systems
- Embedded Systems
- Sensor Fusion
- Data Acquisition Systems
- Aerospace Instrumentation
- Digital Signal Processing
- Predictive Maintenance
- Aircraft Health Monitoring
- Unmanned Aerial Vehicles
- Intelligent Fault Diagnosis

---

## Academic Information

| Particular | Details |
|---|---|
| Programme | Master of Technology |
| Specialization | Avionics |
| Academic Year | First Year |
| Semester | Second Semester |
| Project Category | Mini Project |
| University | JNTU Kakinada |
| Project Domain | Motor Condition Monitoring |
| Implementation | Hardware and Software |

---

## Disclaimer

This project was developed for academic and experimental research purposes. The reported results are based on laboratory measurements obtained from the experimental DC motor setup.

Further calibration, validation, and testing are required before industrial or aerospace applications.

---

<div align="center">

### ⭐ Support This Project

If you find this project useful for your research or learning, consider starring this repository.

**Embedded Systems | Avionics | Signal Processing | Condition Monitoring | MATLAB**

**Developed by Mangali Madhu Sudhan**

</div>
