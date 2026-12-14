
# CMOS Sigma-Delta ADC Design

A transistor-level design and simulation of a Sigma-Delta Analog-to-Digital Converter (ADC) using Cadence Virtuoso and Spectre.

## Performance Results

| Parameter | Simulation Result |
|---|---:|
| SNR | **74.78 dB** |
| ENOB | **12.13 bits** |
| SINAD | **74.78 dB** |
| SFDR | **76.07 dBc** |

## Design Overview

The project includes the following circuit blocks:

### 1. Fully Differential Amplifier (FDA)
- Transistor-level CMOS implementation.
- Differential input and output architecture.
- Analog signal amplification for the modulator.

### 2. Comparator
- Transistor-level comparator design.
- Differential input architecture.
- Used in the quantization stage.

### 3. Flash Quantizer
- Resistor ladder reference generation.
- Parallel comparator-based quantization.
- Thermometer-to-binary encoder.

### 4. Current Steering DAC
- CMOS current-steering architecture.
- Differential feedback outputs.
- Converts digital feedback codes into analog signals.

### 5. Dynamic Element Matching (DWA)
- Dynamic element selection logic.
- Improves DAC element mismatch performance.
- Helps reduce mismatch-related distortion.

### 6. Sigma-Delta Modulator
- Analog loop-filter implementation.
- Quantizer and feedback DAC integration.
- Transistor-level analog circuit simulation.

## Simulation Results

The design was evaluated using Cadence Spectre transient and FFT analyses.

| Analysis | Result |
|---|---|
| Transient response | Simulated |
| Differential input | Simulated |
| Differential output | Simulated |
| FFT spectrum | Obtained |
| SNR | 74.78 dB |
| ENOB | 12.13 bits |

## Tools Used

- Cadence Virtuoso
- Cadence Spectre
- ViVA Waveform Viewer
- CMOS transistor-level design

## Repository Structure

```text
Sigma-Delta-ADC/
│
├── README.md
│
├── Schematics/
│   ├── Sigma_Delta_ADC
│   ├── Fully_Differential_Amplifier
│   ├── Comparator
│   ├── Quantizer
│   ├── Current_Steering_DAC
│   └── DWA
│
├── Simulation_Results/
│   ├── Transient_Response
│   ├── Differential_Output
│   └── FFT_Spectrum
│
└── Documentation/
    └── Design_Notes
```

## Key Achievement

Designed and simulated a CMOS Sigma-Delta ADC using Cadence Virtuoso, achieving:

- **74.78 dB SNR**
- **12.13-bit ENOB**
- **76.07 dBc SFDR**

All reported performance values are based on Cadence Spectre simulation results, not fabricated silicon measurements.

## Author

Hrudul S

B.Tech – Electronics and Communication Engineering
