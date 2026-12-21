# Load Cell Selection

## 1. Selection Criteria

The load cell must satisfy the following system design objectives:

- Operating force range: 35–1,000 lbf
- Target system accuracy: ±2 lbf
- Target force resolution: 0.1 lbf
- Tensile force measurement capability
- Total prototype budget: approximately $100
- Compatibility with a low-noise data acquisition system

## 2. Candidate Comparison

| Specification | Phidgets FRC4166 | Phidgets FRC4167 | Keli DEFY-2000 |
|:---|---:|---:|---:|
| Price | $50.00 | $60.00 | $62.50 |
| Rated capacity (lbf) | 1,102 | 2,205 | 2,000 |
| Rated output (mV/V) | 2.0 | 2.0 | 3.0 |
| Nonlinearity (lbf) | 0.55 | 1.10 | 0.60–1.00 |
| Hysteresis (lbf) | 0.55 | 1.10 | 0.60 |
| Repeatability error (lbf) | 0.55 | 1.10 | Unverified |
| Output impedance (Ω) | 350 | 350 | 352 ± 3 |
| Capacity utilization at 1,000 lbf | 90.7% | 45.4% | 50.0% |
| Environmental protection | IP68 | IP68 | IP65 |
| Eye bolts included | No | No | Yes |
| Selection status | Eliminated for full-range design | Backup | Leading candidate |

## 3. Preliminary Evaluation

### Candidate A — Phidgets FRC4166
- Lowest purchase price.
- Higher force-to-voltage sensitivity than the FRC4167.
- Insufficient nominal capacity headroom for the intended full-range application.

### Candidate B — Phidgets FRC4167
- Greater nominal capacity headroom.
- Well-documented manufacturer specifications.
- Lower force-to-voltage sensitivity and larger absolute sensor error limits.

### Candidate C — Keli DEFY-2000
- Higher rated output of 3 mV/V.
- Adequate nominal capacity headroom for further evaluation.
- Eye bolts included, reducing potential hardware costs.
- Excitation voltage compatibility, repeatability and accuracy variant require verification.

## 4. Preliminary Selection

The Keli DEFY-2000 is the leading candidate due to its relatively high electrical sensitivity, rated capacity and competitive cost.

Final selection is pending verification of excitation voltage requirements, repeatability, the measurement error budget and mechanical assembly safety. No candidate has yet been validated against the ±2 lbf system accuracy requirement.

## 5. References

- [Phidgets FRC4166 Specifications](https://www.phidgets.com/?prodid=1322)
- [Phidgets FRC4167 Specifications](https://www.phidgets.com/?prodid=1323)
- [Keli DEFY-2000 Product Listing](https://sandiegoscale.com/products/keli-defy-2000lb-s-beam-load-cell)
- [Keli DEFY Series Datasheet](https://www.accus.com.tw/proimages/pdf/DEFY.pdf)

*Specifications and prices are preliminary and subject to verification.*
