# Hi, I'm Md. Rizaful Islam 👋

I'm a final-year **Electrical and Electronic Engineering** student at **Jashore University of Science and Technology (JUST)**, Bangladesh.

I work on **machine learning and deep learning for signal processing, time-series modeling and power system fault diagnosis**.

I'm an undergraduate researcher at [**EG Lab**](https://eg-lab.netlify.app/#group), the Energy Grid Research Group at JUST, under the supervision of **Dr. Mehedi Hassan**. My current research focuses on *fault diagnosis in agricultural power systems*.

## 🔬 Current Research

### Undergraduate Thesis

*EMD-Driven Power Allocation and Fault Diagnosis in Agricultural Electrical Systems*

How should a battery and a supercapacitor share sudden changes in power demand? I modeled a grid-connected agricultural microgrid using a year of load and weather data from Jashore. I used empirical mode decomposition (EMD) to separate rapid fluctuations from slower changes.

On the simulated peak day, the maximum rate of change in battery current was **4.0 A/min** with my method, compared with **8.2 A/min** using a 15-minute causal low-pass filter.

I also simulated faults across five subsystems in Simulink. During cross-validation, I kept samples from each of the 18,500 runs together to prevent overlap between training and test data.

### PMSM Inverter Fault Diagnosis

I compared 12 classifiers on a public dataset of inverter faults in permanent magnet synchronous motor (PMSM) drives. I used contiguous blocks with gaps between them so that training and test windows shared no samples.

When I removed the temperature channels, the Extra Trees classifier's macro-F1 dropped from **99.54% to 74.6%**. Temperature alone could identify individual recordings. That raised a question about how much the model had learned about the faults themselves.

<details>
<summary><strong>📄 ICEEICT 2027 · Three conference submissions under review as of December 2026</strong></summary>

- **First author** — Leakage-Free Validation of Machine Learning Models for PMSM Inverter Fault Diagnosis
- **Co-author** — Resilient Design and Operation of a Hybrid AC/DC Solar–HESS Agricultural Virtual Power Plant
- **Co-author** — Impact of Irrigation Pump Loading on Voltage Quality and Hosting Capacity in Rural Feeders

</details>

## 🎯 Research Interests

- Empirical Mode Decomposition (EMD, EEMD and CEEMDAN) for non-stationary signals
- Fault detection and classification in power systems and motor drives
- Battery health estimation and degradation prediction
- Time-series forecasting with CNNs, LSTMs and attention models

## 🛠️ Selected Projects

### [Li-ion Battery Capacity Estimation](https://github.com/rizafulislam/battery-emd-prognostics)

I held out cell B0018 from NASA's battery dataset to compare two 1D convolutional neural networks. Adding EMD reduced the mean absolute error in capacity retention from 3.92 to 2.61 percentage points on Windows. In a Linux rerun, the models were nearly tied.

### [Circuit Breaker Control and Monitoring](https://github.com/rizafulislam/dl2108t02-breaker-control)

In my switchgear lab, I used an Arduino Nano and the original browser dashboard to control a De Lorenzo DL 2108T02 circuit breaker. The dashboard plots commands alongside position feedback. The revised interface was tested offline, and the timing plot shows simulated data.

### [Power System Calculator](https://github.com/rizafulislam/power-system-calculator) · [Download for Windows](https://github.com/rizafulislam/power-system-calculator/releases/latest)

I built an offline desktop application to help check power system calculations by hand. It covers per-unit calculations, transmission lines, fault analysis, symmetrical components, load flow, economic dispatch, stability and power factor correction.

I implemented Newton–Raphson and Gauss–Seidel load flow methods in Python using NumPy. The application displays intermediate calculations, bus admittance matrices, line losses and convergence history so users can follow the solution step by step.

The project includes 39 automated tests, a GitHub Actions build workflow and both portable and installer versions for Windows.

### [Electricity Demand Forecasting in Bangladesh](https://github.com/rizafulislam/bangladesh-load-forecast) · [Live Dashboard](https://rizafulislam.github.io/bangladesh-load-forecast/)

I used Bangladesh Power Development Board data to forecast evening peak demand. Ridge regression had a lower mean absolute error than a weekly baseline at all four forecast horizons I tested. A separate Python model forecasts hourly demand for the next day.

### [Causal and Zero-Phase Filtering](https://github.com/rizafulislam/causal-vs-zero-phase-filtering-dsp)

At 20 Hz, the Butterworth filters I tested introduced about 6 to 21 ms of phase delay, depending on filter order. Filtering forward and backward removed the delay but changed the magnitude response and required future samples.

## ⚡ Engineering Simulations and Software

- [**Power Electronics Converters**](https://github.com/rizafulislam/power-electronics-converters-simulink) — I compared simulated and ideal outputs for converters, rectifiers and an AC voltage controller in MATLAB/Simulink.

- [**Off-grid PV Boost Converter**](https://github.com/rizafulislam/offgrid-pv-microgrid-simulink) — A Simulink model with separate tests for maximum power point tracking and battery disconnect logic.

- [**EMD Signal Explorer**](https://github.com/rizafulislam/emd-signal-explorer) · [Live Demo](https://emd-signal-explorer.streamlit.app/) — A Streamlit application for exploring waveforms, intrinsic mode functions and FFT spectra, with CSV export.

## 💻 Other Projects and Coursework

- [**DataLens**](https://github.com/rizafulislam/DataLens) — A local data exploration application built with Python, Streamlit and Plotly. It supports CSV, Excel and MATLAB files, missing-value and outlier detection, interactive charts and HTML report generation.

- [**Fourier Name Drawing**](https://github.com/rizafulislam/fourier-name-drawing) — Drawing Bangla and English names using Fourier series and rotating epicycles.

- [**Machine Learning and Deep Learning Coursework**](https://github.com/rizafulislam/ml-dl-training-coursework) — Python implementations of regression, classification, clustering, dimensionality reduction, natural language processing and introductory neural networks using scikit-learn and PyTorch.

- [**C Programming Fundamentals**](https://github.com/rizafulislam/c-programming-fundamentals) — A collection of 39 standalone C11 programs from my undergraduate coursework and programming practice, covering arrays, matrices, strings, structures, file handling and other fundamental concepts.

## 📜 Training

- **September 2026** — Power plant training at Ghorashal Training Center, Bangladesh Power Development Board (BPDB).
- **May 2026** — Industrial training in IC design at Ulkasemi Pvt. Ltd.
- **April 2026** — Solar System Planning, Design, Installation and Operation, a 32-hour training program at Daffodil International University.
- **May 2025** — PCB design workshop at JUST with Walton Digi-Tech Industries, TechFrontiers 2025.

## 🧰 Technical Skills

- **Programming and Data Analysis** — Python, NumPy, pandas, Matplotlib, scikit-learn, PyTorch, MATLAB and C.
- **Power System Modeling and Simulation** — MATLAB/Simulink, DIgSILENT PowerFactory, PVsyst and REopt.
- **Hardware and Control** — Arduino, Allen-Bradley Micro850, Connected Components Workbench, oscilloscopes and function generators.

## 🔗 Find Me

[LinkedIn](https://www.linkedin.com/in/rizaful-islam) · [ORCID](https://orcid.org/0009-0008-3885-4761) · [Google Scholar](https://scholar.google.com/citations?user=cNc6N8cAAAAJ) · [ResearchGate](https://www.researchgate.net/profile/Md-Rizaful-Islam)
