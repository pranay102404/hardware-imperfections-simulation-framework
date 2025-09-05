# Hardware Imperfections Impact Analysis

A comprehensive modeling and simulation framework for analyzing the impact of hardware imperfections on system performance. This toolkit provides mathematical models and statistical analysis tools for quantization noise, phase noise, component tolerances, and system-level performance metrics.

## Overview

This framework implements industry-standard models for common hardware imperfections found in electronic systems, including:

- **Quantization Effects**: ADC/DAC modeling using Bennett's quantization theory
- **Phase Noise**: Oscillator phase noise modeling based on Hajimiri-Lee theory  
- **Component Tolerances**: Statistical modeling of component variations
- **System Performance**: Communication and control system analysis

## Features

### 🔢 Quantization Modeling
- Bennett's quantization noise theory implementation
- Support for 8-16 bit ADC/DAC systems
- Theoretical SNR calculations
- Signal quantization and noise addition

### 📡 Phase Noise Analysis
- Power spectral density-based phase noise modeling
- Configurable phase noise profiles
- Time-domain phase noise generation
- Signal corruption analysis

### 📊 Component Tolerance Analysis
- Monte Carlo simulation framework
- Multiple statistical distributions (normal, uniform, log-normal)
- Sensitivity and correlation analysis
- Statistical performance metrics

### 🎯 System Performance Metrics
- Communication system BER analysis (BPSK, QPSK, 16-QAM)
- Control system performance metrics
- Settling time, overshoot, and steady-state error calculations
- Noise gain analysis

## Installation

### Required Dependencies

```python
import numpy as np
import matplotlib.pyplot as plt
import scipy.signal as signal
from scipy import stats
import pandas as pd
import seaborn as sns
```

### Quick Setup

```bash
pip install numpy matplotlib scipy pandas seaborn
```

For Jupyter notebook environments:
```bash
pip install ipython
```

## Usage

### Basic Example

```python
# Initialize framework
from hardware_imperfections import *

# Create a 12-bit quantization model
quantizer = QuantizationModel(bits=12, full_scale=2.0)

# Generate test signal
t = np.linspace(0, 1, 1000)
signal = 0.8 * np.sin(2 * np.pi * 10 * t)

# Apply quantization
quantized_signal = quantizer.quantize_signal(signal)

# Calculate theoretical SNR
snr = quantizer.snr_theoretical(signal_power=0.32)
print(f"Theoretical SNR: {snr:.2f} dB")
```

### Advanced Analysis

```python
# Monte Carlo analysis of RC filter with component tolerances
tolerance_model = ComponentToleranceModel()

def rc_filter_response(R=1000, C=1e-6, frequency=1000):
    omega = 2 * np.pi * frequency
    H = 1 / (1 + 1j * omega * R * C)
    return 20 * np.log10(np.abs(H))

# Define parameters and tolerances
parameters = {'R': 1000, 'C': 1e-6, 'frequency': 1000}
tolerances = {'R': 5, 'C': 10}  # 5% and 10% tolerances

# Run Monte Carlo simulation
results, variations = tolerance_model.monte_carlo_analysis(
    rc_filter_response, parameters, tolerances, num_iterations=1000)

print(f"Response std deviation: {np.std(results):.3f} dB")
```

## API Reference

### QuantizationModel Class

```python
class QuantizationModel:
    def __init__(self, bits=12, full_scale=2.0)
    def quantize_signal(self, signal_in)
    def add_quantization_noise(self, signal_in)
    def snr_theoretical(self, signal_power)
```

**Parameters:**
- `bits`: Number of quantization bits (default: 12)
- `full_scale`: Full-scale range of the quantizer (default: 2.0)

### PhaseNoiseModel Class

```python
class PhaseNoiseModel:
    def __init__(self, carrier_freq=1e9, pn_profile=None)
    def generate_phase_noise(self, time_vector, fs)
    def apply_phase_noise(self, signal, time_vector, fs)
```

**Parameters:**
- `carrier_freq`: Carrier frequency in Hz (default: 1 GHz)
- `pn_profile`: Dictionary of {offset_freq: pn_value} pairs in dBc/Hz

### ComponentToleranceModel Class

```python
class ComponentToleranceModel:
    def generate_variations(self, nominal_value, tolerance_percent, 
                          distribution='normal', num_samples=1000)
    def monte_carlo_analysis(self, system_function, parameters, 
                           tolerances, num_iterations=1000)
```

**Supported Distributions:**
- `normal`: Gaussian distribution (3σ = tolerance)
- `uniform`: Uniform distribution within tolerance bounds
- `lognormal`: Log-normal distribution

### SystemPerformanceAnalyzer Class

```python
class SystemPerformanceAnalyzer:
    def communication_system_ber(self, snr_db, modulation='QPSK')
    def control_system_metrics(self, num, den, disturbance_power=1.0)
```

**Supported Modulations:**
- `BPSK`: Binary Phase Shift Keying
- `QPSK`: Quadrature Phase Shift Keying  
- `16QAM`: 16-Quadrature Amplitude Modulation

## Examples

### Example 1: ADC Resolution Analysis

```python
# Compare different ADC resolutions
bits_range = range(8, 17)
snr_values = []

for bits in bits_range:
    quantizer = QuantizationModel(bits=bits)
    snr = quantizer.snr_theoretical(0.32)
    snr_values.append(snr)
    print(f"{bits}-bit ADC: {snr:.2f} dB SNR")
```

### Example 2: Phase Noise Impact

```python
# Custom phase noise profile
pn_profile = {
    1e3: -85,    # 1 kHz: -85 dBc/Hz
    10e3: -105,  # 10 kHz: -105 dBc/Hz
    100e3: -125, # 100 kHz: -125 dBc/Hz
    1e6: -145    # 1 MHz: -145 dBc/Hz
}

pn_model = PhaseNoiseModel(carrier_freq=2.4e9, pn_profile=pn_profile)

# Generate clean signal
fs = 1e6
t = np.linspace(0, 1e-3, int(fs * 1e-3))
clean_signal = np.exp(1j * 2 * np.pi * 1e5 * t)

# Apply phase noise
noisy_signal = pn_model.apply_phase_noise(clean_signal, t, fs)
```

### Example 3: Communication System BER

```python
analyzer = SystemPerformanceAnalyzer()

# Calculate BER vs SNR
snr_range = np.linspace(0, 20, 21)
ber_bpsk = [analyzer.communication_system_ber(snr, 'BPSK') for snr in snr_range]
ber_qpsk = [analyzer.communication_system_ber(snr, 'QPSK') for snr in snr_range]

# Plot results
plt.semilogy(snr_range, ber_bpsk, label='BPSK')
plt.semilogy(snr_range, ber_qpsk, label='QPSK')
plt.xlabel('SNR (dB)')
plt.ylabel('Bit Error Rate')
plt.legend()
plt.grid(True)
```

## Visualization

The framework includes comprehensive visualization capabilities:

```python
# Generate all analysis plots
create_visualizations()
```

**Generated Plots:**
- Quantization effects comparison
- Phase noise spectral profile  
- Component tolerance distributions
- BER performance curves
- Parameter correlation analysis
- Cumulative distribution functions

## Analysis Results

### Key Metrics Generated

1. **Quantization Analysis**
   - SNR vs. bit resolution
   - Quantization step sizes
   - Theoretical performance limits

2. **Phase Noise Analysis**  
   - RMS phase error
   - Integrated phase noise
   - Signal degradation metrics

3. **Component Tolerance Analysis**
   - Response mean and standard deviation
   - Sensitivity coefficients
   - Confidence intervals

4. **System Performance**
   - Control system settling time, overshoot
   - Communication system BER
   - Noise gain analysis

### Sample Output

```
QUANTIZATION ANALYSIS:
   12-bit ADC: SNR = 72.07 dB, Step = 0.000488
   
COMPONENT TOLERANCE ANALYSIS:
   Response std: 0.322 dB
   Sensitivity to R: -0.475
   Sensitivity to C: -0.897
   
RECOMMENDATIONS:
   • Use ≥12-bit ADCs for high-dynamic-range applications
   • Implement tighter tolerance on resistance (±2%) vs capacitance (±10%)
```

## Mathematical Background

### Quantization Theory
Based on Bennett's quantization noise model:
- Quantization noise power: σ²q = q²/12
- Theoretical SNR: SNR = 6.02N + 1.76 dB (N = number of bits)

### Phase Noise Theory  
Implements Hajimiri-Lee phase noise model:
- Power spectral density approach
- Time-domain noise generation via inverse FFT
- Signal multiplication in complex domain

### Statistical Analysis
- Monte Carlo simulation with configurable iterations
- Multiple probability distributions
- Correlation and sensitivity analysis

## Performance Optimization

### Best Practices

1. **Memory Usage**: For large Monte Carlo simulations, consider chunked processing
2. **Computational Efficiency**: Use vectorized NumPy operations
3. **Visualization**: Reduce plot complexity for large datasets

### Typical Performance

- **Quantization Model**: ~1ms for 1000 samples
- **Phase Noise Generation**: ~10ms for 1000 samples  
- **Monte Carlo Analysis**: ~100ms for 1000 iterations
- **Complete Analysis**: ~2-5 seconds

## Contributing

### Code Structure

```
hardware_imperfections.py
├── QuantizationModel        # ADC/DAC quantization effects
├── PhaseNoiseModel         # Oscillator phase noise
├── ComponentToleranceModel # Statistical component analysis  
├── SystemPerformanceAnalyzer # System-level metrics
├── create_visualizations() # Plotting functions
└── generate_analysis_report() # Results summary
```

### Testing

Run the complete analysis to verify functionality:

```python
# Execute all models and generate report
exec(open('hardware_imperfections.py').read())
```

## License

This code is provided for research and educational purposes. Please cite appropriately when used in academic work.

## References

1. Bennett, W.R. "Spectra of quantized signals" Bell System Technical Journal, 1948
2. Hajimiri, A. & Lee, T.H. "A general theory of phase noise in electrical oscillators" IEEE Journal of Solid-State Circuits, 1998
3. Proakis, J.G. "Digital Communications" McGraw-Hill, 2000

## Contact

For questions, issues, or contributions, please refer to the project documentation or contact the development team.

---

**Note**: This framework is designed for educational and research purposes. For production applications, additional validation and testing may be required.