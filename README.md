# Precision Measurement Module (PMM)

An embedded precision measurement module designed for the acquisition and processing of low level analogue signals.

The module is based on the Texas Instruments ADS1262 32-bit delta-sigma ADC and an STM32 microcontroller.
The initial application focuses on wide dynamic range measurement, with an emphasis on low-noise signal acquisition, temperature compensation and measurement calibration.

## Project Status

- Schematic design in progress
- Completed power supply design


## Planned Features

### Precision Analogue Measurement
- ADS1262 32-bit delta-sigma ADC
- Low-level differential voltage measurement
- Programmable gain and sampling rate
- Configurable ADC input channels
- Analogue input filtering and overvoltage protection
- Digital filtering and noise reduction

### Measurement
- Target capability to resolve microvolt level differential signals

### Temperature Compensation and Calibration
- External shunt temperature measurement for resistance compensation
- Onboard temperature monitoring for thermal drift characterisation
- Multipoint measurement and temperature calibration
- Gain and offset error compensation
- Calibration parameters stored in non-volatile memory

### Power Supply and Protection
- Low noise bipolar analogue power supply
- Dedicated analogue and digital voltage regulators
- Power supply filtering and noise suppression
- Transient protection consideration
- Automatic selection between external and USB power

### Microcontroller and Communication
- STM32-based processing (STM32L452CET6)
- SPI communication with the ADS1262
- Galvanically isolated CAN communication
- USB interface for configuration and calibration

### PCB Design
- Four layer PCB with a dedicated ground plane
- Separated analogue and digital component placement
- Low noise analogue signal routing
- Electromagnetic compatibility considerations

## Intended Applications
- Precision electrical measurement
- Research and development

## Development Tools
- KiCad
- LTspice
- STM32CubeIDE
