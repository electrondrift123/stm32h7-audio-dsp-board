# STM32H723 + CS4270 Mixed Signal Audio DSP Development Platform

![KiCad Version](https://img.shields.io/badge/KiCad-9.0-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![PCB Layers](https://img.shields.io/badge/Layers-6-orange)
![Status](https://img.shields.io/badge/Status-Development-yellow)

## About

This project is a high-performance, 6-layer mixed-signal DSP development platform designed for real-time audio applications such as guitar effects pedals, synthesizers, and audio processing units. It combines a powerful STM32H723 MCU with a high-fidelity Cirrus Logic CS4270 codec, offering professional-grade audio quality with extensive connectivity options.

## Key Features

- **Microcontroller**: STM32H723VGT6 (Cortex-M7 @ 550MHz)
- **Audio Codec**: Cirrus Logic CS4270 (24-bit, 192kHz, 105dB SNR)
- **PCB**: 6-layer stack-up with controlled impedance
- **Connectivity**:
  - USB-C with High-Speed PHY (480 Mbps)
  - 3.5mm stereo audio input (line/instrument)
  - 3.5mm stereo audio output (line/headphone)
  - UART, SPI, I2C breakouts
  - GPIO headers for expansion
- **Power**: USB-C power (5V) or external 5-12V DC input
- **Memory**: External QSPI Flash (optional)



## Hardware Specifications

### PCB Stack-up (6 Layers)

| Layer | Type | Impedance | Purpose |
|-------|------|-----------|---------|
| 1 | Signal | 50Ω | Components, routing |
| 2 | GND | - | Ground plane (continuous) |
| 3 | Signal | 50Ω/90Ω | High-speed routing (USB, etc.) |
| 4 | Power | 50Ω | Power distribution + GND fill |
| 5 | GND | - | Ground plane |
| 6 | Signal | 50Ω | Components, routing |
