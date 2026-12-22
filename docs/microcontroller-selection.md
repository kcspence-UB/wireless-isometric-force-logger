# Microcontroller Selection

## 1. Selection Criteria

The microcontroller must support the processing, communication,
and power management requirements of the wireless force
measurement system.

- Proposed sampling rate: 80 samples/second
- Minimum application data throughput: 960 bytes/second
- Bluetooth Low Energy (BLE) connectivity
- Sufficient GPIO pins for external ADC communication
  and auxiliary system functions.
- Preliminary allocation of 6–8 GPIO pins.
- Final GPIO requirements pending ADC selection
  and system interface design.
- SPI and I2C communication interfaces
- Battery-powered operation
- Compact physical dimensions
- Target component cost: $10 or less

## 2. Candidate Comparison

| Specification | XIAO ESP32-C3 | XIAO nRF52840 | Raspberry Pi Pico 2 W |
|:---|---:|---:|---:|
| Price | $4.90 | $9.90 | $7.00 |
| Architecture | RISC-V | ARM Cortex-M4F | ARM/RISC-V |
| Clock Frequency | 160 MHz | 64 MHz | 150 MHz |
| CPU Cores | 1 | 1 | 2 |
| RAM | 400 KB | 256 KB | 520 KB |
| Flash Memory | 4 MB | 3 MB Total | 4 MB |
| Available GPIO | 11 | 11 | 26 |
| Bluetooth LE | Yes | Yes | Yes |
| Wi-Fi | Yes | No | Yes |
| SPI | Yes | Yes | Yes |
| I2C | Yes | Yes | Yes |
| Logic Voltage | 3.3 V | 3.3 V | 3.3 V |
| Integrated Battery Charger | Yes | Yes | No |
| USB Interface | USB-C | USB-C | Micro-USB |
| Dimensions | 21 x 17.8 mm | 21 x 17.8 mm | 51 x 21 mm |
| PCB Footprint | 374 mm² | 374 mm² | 1,071 mm² |
| Selection Status | Preferred | Alternative | Not Selected |

## 3. Candidate Evaluation

### Candidate A — Seeed XIAO ESP32-C3

**Advantages:**
- Lowest component cost.
- Sufficient processing capability for the proposed sampling rate.
- Integrated Bluetooth Low Energy connectivity.
- Integrated battery charging circuitry.
- Compact physical dimensions.
- Extensive software and development support.

**Disadvantages:**
- Limited number of available GPIO pins.
- External antenna must be accommodated within the enclosure.
- Actual power consumption requires experimental verification.

### Candidate B — Seeed XIAO nRF52840

**Advantages:**
- Designed for low-power wireless applications.
- Integrated Bluetooth Low Energy connectivity.
- Integrated battery charging circuitry.
- Compact physical dimensions.

**Disadvantages:**
- Higher component cost.
- Lower processor clock frequency.
- Less RAM than the other candidates.

### Candidate C — Raspberry Pi Pico 2 W

**Advantages:**
- Dual-core processing capability.
- Greater number of available GPIO pins.
- Largest RAM capacity among the candidates.
- Integrated Bluetooth and Wi-Fi connectivity.

**Disadvantages:**
- Larger physical footprint.
- Requires additional battery charging circuitry.
- Additional processing resources are not currently necessary.

## 4. Preliminary Selection

The Seeed Studio XIAO ESP32-C3 has been selected as the
preferred microcontroller for the first prototype.

The ESP32-C3 provides a favorable balance of component cost,
processing capability, wireless connectivity, physical size,
and power management features.

Its processing resources are expected to be sufficient for
acquiring, calibrating, filtering, timestamping, and transmitting
force measurements at the proposed sampling rate of 80 SPS.

The integrated battery charging circuit is also expected to
reduce the complexity, cost, and physical size of the final
electronic assembly.

The nRF52840 will remain an alternative candidate if subsequent
testing demonstrates that the ESP32-C3 cannot satisfy the
system's power consumption requirements.

Final selection is subject to verification of ADC interface
compatibility, wireless communication reliability, and measured
power consumption.

## 5. Verification Requirements

- [ ] Verify external ADC communication compatibility.
- [ ] Verify reliable data acquisition at 80 SPS.
- [ ] Measure Bluetooth throughput and packet loss.
- [ ] Measure current consumption during operation.
- [ ] Estimate battery runtime.
- [ ] Evaluate antenna placement and enclosure constraints.
- [ ] Confirm final GPIO allocation.

## 6. References

- [Seeed XIAO ESP32-C3 Specifications](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/)
- [Seeed XIAO nRF52840 Specifications](https://www.seeedstudio.com/Seeed-XIAO-BLE-nRF52840-p-5201.html)
- [Raspberry Pi Pico 2 W Datasheet](https://datasheets.raspberrypi.com/picow/pico-2-w-datasheet.pdf)

*Component specifications and prices are preliminary.
System performance remains subject to experimental verification.*
