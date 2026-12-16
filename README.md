# RF-Low-Noise-Amplifier-Design-and-Analysis

RF Low Noise Amplifier (LNA) Design and Analysis

Project Overview

This project explores the modelling and performance analysis of a Radio Frequency (RF) Low Noise Amplifier (LNA) operating at 2.4 GHz using Python and Google Colab.

The objective is to understand important RF amplifier characteristics through two-port network modelling, S-parameter analysis, noise figure calculations and stability analysis.

Objectives

- Model an RF Low Noise Amplifier using complex S-parameters.
- Analyze input and output impedance matching.
- Calculate forward gain and reverse isolation.
- Evaluate amplifier noise figure.
- Investigate unconditional stability using Rollet's stability factor.
- Visualize frequency-dependent RF performance.

Technologies Used

- Python
- Google Colab
- NumPy
- SciPy
- Matplotlib
- scikit-rf (planned extension)

Design Specifications

Parameter| Specification
Operating Frequency| 2.4 GHz
Reference Impedance| 50 Ohms
Frequency Sweep| 1–4 GHz
Model| Two-Port RF LNA
Simulation Environment| Google Colab

Performance Parameters

The project investigates:

1. S11 – Input Reflection Coefficient
2. S21 – Forward Transmission Gain
3. S12 – Reverse Transmission
4. S22 – Output Reflection Coefficient
5. Noise Figure (NF)
6. Rollet Stability Factor (K)
7. Maximum Available Gain (MAG)

Repository Structure

├── notebooks/
│   └── RF_LNA_Design_Analysis.ipynb
├── results/
├── README.md
├── requirements.txt
└── LICENSE

How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Install the required Python libraries.
4. Execute all notebook cells.
5. Analyze the generated RF performance plots.

Important Technical Note

This initial implementation uses illustrative S-parameter and noise-parameter models. It is intended for educational and preliminary RF engineering analysis.

It does not represent a fabricated or experimentally validated transistor-level amplifier.

Future development will include actual transistor models, biasing circuits, impedance matching networks, noise optimization and electromagnetic validation.

Future Improvements

- Transistor-level LNA modelling.
- Smith Chart-based impedance matching.
- Noise and gain optimization.
- Stability enhancement.
- ADS/HFSS simulation comparison.
- Experimental validation using RF measurement equipment.

Author

Electronics Systems Undergraduate Student

Domain: RF Engineering | Microwave Engineering | Semiconductor Design
