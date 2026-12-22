
# Engineering Design Log

## Entry 001 — December 21, 2026

### Objective

Establish the initial project scope and performance requirements for a wireless isometric force measurement system.

### Work Completed

- Defined the intended application and system functionality.
- Established a measurement range of 35–1,000 lbf.
- Established an absolute measurement accuracy target of ±2 lbf.
- Developed a preliminary system architecture.
- Created the GitHub repository and requirements specification.

### Engineering Analysis

The maximum allowable measurement error relative to the required maximum force is:

2 lbf / 1,000 lbf × 100% = 0.2%

The required operating range ratio is:

1,000 lbf / 35 lbf = 28.57:1

The accuracy requirement applies across the entire specified measurement range.

A preliminary sampling frequency of 80 Hz corresponds to a sampling interval of 12.5 ms. The final sampling frequency will be determined after evaluating signal bandwidth and intended force analysis capabilities.

### Preliminary Design Decisions

- Investigate strain-gauge tension load cells.
- Investigate Bluetooth Low Energy for wireless communication.
- Use a smartphone as the primary user interface.
- Avoid an integrated display to minimize device size.

### Open Questions

- Required load cell capacity and accuracy.
- ADC effective resolution and noise performance.
- Required signal bandwidth.
- Mechanical safety requirements.
- Battery life and power consumption.
- Prototype cost.

### Next Steps

1. Identify at least three candidate tension load cells.
2. Compare manufacturer datasheets.
3. Evaluate sensor error contributions.
4. Calculate expected electrical output at minimum and maximum applied force.
5. Determine signal acquisition requirements.

## 2026-12-21 — Load Cell Evaluation

### Progress
- Compared three S-type load cell candidates.
- Identified the Keli DEFY-2000 as the preliminary
  preferred candidate.
- Established a low-voltage excitation design objective
  of 5 V or less.

### Outstanding Technical Questions
- Minimum supported excitation voltage.
- Exact nonlinearity specification.
- Repeatability error.
- Zero balance tolerance.
- Availability of calibration documentation.
- Cable modification limitations.
- Mechanical mounting requirements.

### Action Taken
Contacted the manufacturer requesting additional
technical specifications.

### Status
Awaiting manufacturer response. Final sensor selection
and ADC compatibility evaluation remain pending.
