RF Low Noise Amplifier (LNA) Design and Analysis

<p align="center">
  <img src="https://img.shields.io/badge/Domain-RF%20Engineering-blue">
  <img src="https://img.shields.io/badge/Language-Python-yellow">
  <img src="https://img.shields.io/badge/Platform-Google%20Colab-orange">
  <img src="https://img.shields.io/badge/Frequency-2.4%20GHz-green">
</p>1. Project Overview

This project focuses on the modelling and performance analysis of a Radio Frequency (RF) Low Noise Amplifier (LNA) operating at 2.4 GHz using Python and Google Colab.

The primary objective is to investigate the fundamental performance characteristics of an RF amplifier through two-port network modelling, S-parameter analysis, noise figure calculations and stability evaluation.

The project uses numerical modelling and visualization to understand RF amplifier behaviour across a frequency range of 1–4 GHz.

2. Design Specifications

Parameter| Specification
Application| RF Receiver Front-End
Operating Frequency| 2.4 GHz
Frequency Sweep| 1–4 GHz
Reference Impedance| 50 Ω
Modelling Approach| Two-Port Network
Simulation Platform| Google Colab
Programming Language| Python

3. Project Objectives

- Develop an RF LNA two-port network model.
- Analyse input and output reflection characteristics.
- Evaluate forward gain and reverse isolation.
- Calculate noise figure using noise parameters.
- Investigate amplifier stability using Rollet's stability factor.
- Study frequency-dependent amplifier performance.
- Visualize RF characteristics using Python.

4. Technologies and Libraries

- Python
- Google Colab
- NumPy
- SciPy
- Matplotlib
- scikit-rf (for future development)

5. Simulation Results

5.1 S-Parameter Analysis

Evaluate the four fundamental S-parameters:

- S11 – Input Reflection Coefficient
- S21 – Forward Transmission Gain
- S12 – Reverse Transmission
- S22 – Output Reflection Coefficient

"LNA S-Parameter Analysis" (results/s_parameters.png)

5.2 Forward Gain Analysis

Evaluate the forward gain response and maximum available gain across the frequency sweep.

"LNA Gain Response" (results/gain_response.png)

5.3 Stability Analysis

Evaluate unconditional stability using Rollet's stability factor and the determinant of the S-parameter matrix.

The conventional two-port stability conditions are:

- K > 1
- |Δ| < 1

"LNA Stability Analysis" (results/stability_analysis.png)

5.4 Noise Figure Analysis

Investigate the amplifier's noise performance using minimum noise figure, equivalent noise resistance and optimum source reflection coefficient.

"LNA Noise Figure" (results/noise_figure.png)

6. Key RF Performance Parameters

Parameter| Description
S11| Input impedance matching
S21| Forward transmission gain
S12| Reverse isolation
S22| Output impedance matching
NF| Noise Figure
K| Rollet Stability Factor
Δ| S-Parameter Matrix Determinant
MAG| Maximum Available Gain

7. Simulation Methodology

1. Define operating frequency and reference impedance.
2. Generate frequency-dependent complex S-parameters.
3. Calculate the S-parameter matrix determinant.
4. Evaluate the Rollet stability factor.
5. Determine maximum available gain where unconditional stability conditions are satisfied.
6. Calculate noise figure using illustrative noise parameters.
7. Generate frequency-response plots.
8. Evaluate amplifier characteristics at the operating frequency.

8. How to Run the Project

Google Colab:

1. Clone or download this repository.
2. Open the ".ipynb" notebook in Google Colab.
3. Install the required dependencies.
4. Execute all cells sequentially.
5. Review the numerical outputs and simulation plots.

9. Repository Structure

RF-Low-Noise-Amplifier-Design-and-Analysis/
│
├── notebooks/
│   └── RF_LNA_Design_Analysis.ipynb
│
├── results/
│   ├── s_parameters.png
│   ├── gain_response.png
│   ├── stability_analysis.png
│   └── noise_figure.png
│
├── README.md
├── requirements.txt
└── LICENSE

10. Limitations

This initial implementation uses illustrative S-parameter and noise-parameter models. It is a theoretical two-port RF modelling exercise and does not represent a complete transistor-level amplifier design.

The results are not experimentally validated and should not be interpreted as measured hardware performance.

11. Future Development

- Transistor-level LNA design and biasing.
- Input and output impedance matching networks.
- Smith Chart analysis.
- Noise and gain optimization.
- Stability enhancement.
- Electromagnetic validation using Keysight ADS or Ansys HFSS.
- Comparison between theoretical, circuit-level and EM simulation results.
- Experimental validation using RF measurement equipment.

12. References and Learning Resources

- "scikit-rf Documentation" (https://scikit-rf.readthedocs.io/)
- "NumPy Documentation" (https://numpy.org/doc/)
- "SciPy Documentation" (https://docs.scipy.org/doc/scipy/)
- "Matplotlib Documentation" (https://matplotlib.org/)
- "Keysight RF Design Resources" (https://www.keysight.com/)

Author

Electronics Systems Undergraduate Student

Interests: RF Engineering | Microwave Engineering | Semiconductor Design | Electronics Systems

---

This project is intended for educational and preliminary RF engineering analysis. Further transistor-level design and experimental validation are planned.
