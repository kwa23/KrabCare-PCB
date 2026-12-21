# KrabCare PCB

**Master node** PCB design for **KrabCare**, an *Internet of Things*-based water quality monitoring system for vertical (apartment-style) mud crab (*Scylla* spp.) aquaculture.

This repository was created as part of a Bachelor's Thesis in Computer Engineering, School of Electrical Engineering, Telkom University: **"Development of a Water Quality Monitoring System for Vertical Crab Aquaculture"** (*Pengembangan Sistem Monitoring Kualitas Air pada Budidaya Kepiting Sistem Vertikal*). This system is designed for our partner, Benua Seafood TKI.

> This repository contains **hardware (PCB) designs only**. The edge code (Raspberry Pi), backend, web dashboard, and mobile application are located in a separate repository: [mohamadfaisalbashir/krabcare](https://github.com/mohamadfaisalbashir/krabcare).

---

## Brief Background

Mud crabs are highly sensitive to changes in water quality. Unmonitored fluctuations in pH, temperature, and salinity are among the leading causes of high mortality rates during the grow-out period. Manual monitoring cannot detect sudden shifts, especially in commercial farms with numerous tanks.

KrabCare monitors these three parameters automatically and periodically, processing them on the *edge* to determine water quality status (Safe, Warning, Danger) and generate short-term predictions. Farmers can monitor the results through a web dashboard and mobile app, complete with *push notifications*.

## Function of This PCB

This PCB serves as the motherboard for the **master/slave node**, an ESP32 that:

1. reads sensors in its own tank (temperature, pH, salinity),
2. displays the readings on a 20x4 LCD,
3. sends data to a Raspberry Pi 5 via UART as a single-line JSON string per packet (master node only).

The Raspberry Pi 5 then runs Mamdani *fuzzy* classification, *Weighted Linear Regression* (WLR) predictions (15, 30, and 60 minutes), and ammonia (NH3) fraction estimation, forwarding the results to the *cloud* via cellular network.

The PCB consolidates all connections so that the ESP32 and supporting modules can be detached and reattached without rewiring, making troubleshooting much easier.

```
Sensors (pH, temperature, salinity)
        |
   [ Master node PCB: ESP32 + ADS1115 ]  -- LCD 20x4
        |  UART 115200 8N1
   Raspberry Pi 5  (fuzzy, WLR, NH3)
        |  GSM (SIM7600G)
     Backend  ->  Web Dashboard / Mobile App
```

*Slave* nodes (other tanks) use a separate perfboard setup and transmit data to the master node via ESP-NOW. That board is not included in this repository.

## On-Board Components

| Component | Role |
|---|---|
| ESP32 DevKitC V4 (32D) | Master node microcontroller |
| ADS1115 (16-bit ADC, I2C) | Reads analog signals from the pH (A0) and salinity/EC (A1) sensors |
| BSS138 bidirectional level shifter | Bridges 3.3 V (ESP32) and 5 V (ADS1115, LCD) I2C logic levels |
| MP1584 buck module (fixed 5 V output) | Steps down 12 V from the adapter to 5 V for the entire board |
| 12 V DC barrel jack | Power input (12 V 2 A adapter) |
| DS18B20 header + 4.7 kΩ *pull-up* resistor | Temperature sensor, data line on GPIO33 |
| 4-pin I2C LCD header | 20x4 LCD with an I2C *backpack* |
| 3-pin terminal block (UART) | TX2 (GPIO17), RX2 (GPIO16), and GND to the Raspberry Pi 5 |
| 4 M3 mounting holes | Securing the board to the enclosure standoffs |

Sensors used on the master node:

- **pH**: DFRobot Gravity Analog pH Meter Pro V2 (SEN0169-V2)
- **Temperature**: *Waterproof* DS18B20
- **Salinity**: DFRobot Gravity Analog Electrical Conductivity Sensor K=10 (DFR0300-H)

Board dimensions are approximately 96.8 x 89.2 mm.

## Versions and PCB Views

| Version | Status | Notes |
|---|---|---|
| [v2.3.0](KrabCareMS%20v2.3.0) | Not assembled | Redesign following I2C bus and pH reading issues |
| [v2.3.1](KrabCareMS%20v2.3.1) | **Assembled and verified** | ADS1115 and LCD I2C lines branched from a single pair of level shifter channels (LV/HV 1 and 2) |

### v2.3.1 (Assembled and verified)

| Front View | Back View |
| :---: | :---: |
| ![KrabCareMS v2.3.1 Front](assets/v2.3.1-front.png) | ![KrabCareMS v2.3.1 Back](assets/v2.3.1-back.png) |

### v2.3.0 (Not assembled)

| Front View | Back View |
| :---: | :---: |
| ![KrabCareMS v2.3.0 Front](assets/v2.3.0-front.png) | ![KrabCareMS v2.3.0 Back](assets/v2.3.0-back.png) |

### Issues Behind v2.3.x

In the previous version (v2.2.x), the I2C lines to the LCD were routed through channels HV3 (SDA) and HV4 (SCL) of the BSS138 module, separate from the sensor I2C bus. Two issues emerged:

- the I2C connection to the LCD did not work properly,
- pH readings were highly unstable (drinking water read around pH 12).

### Fixes in v2.3.1

Only channels LV/HV 1 and 2 are used. The SDA and SCL lines are branched from those channels directly to both the ADS1115 (sensors) and the LCD. After assembly, the I2C bus functioned properly and pH readings returned to normal.

<!-- TODO: describe the concrete differences between v2.3.0 and v2.3.1 (e.g., branching method or trace routing) -->

## Repository Structure

```
KrabCare-PCB/
├── assets/
│   ├── v2.3.0-front.png
│   ├── v2.3.0-back.png
│   ├── v2.3.1-front.png
│   └── v2.3.1-back.png
├── KrabCareMS v2.3.0/
│   ├── KrabCareMS.kicad_pro
│   ├── KrabCareMS.kicad_sch
│   ├── KrabCareMS.kicad_pcb
│   ├── fp-lib-table
│   └── gerber/          (Gerber and drill files)
├── KrabCareMS v2.3.1/   (same structure)
├── .gitignore
└── README.md
```

## Opening and Manufacturing

- Created with **KiCad 10.0**. Older versions of KiCad may not be able to open these files.
- Custom footprints (MP1584 module and ESP32 DevKitC) are referenced via `fp-lib-table`. Make sure the custom libraries are available at the specified paths.
- For fabrication, use the files inside the `gerber/` folder of your desired version. Re-export them from the `.kicad_pcb` file if you modify the design.

## Operating Notes

- Verify that the MP1584 output is **5 V** using a multimeter before connecting the ESP32, ADS1115, LCD, and sensors.
- UART connection to the Raspberry Pi 5: cross TX to RX, share a common GND, and set parameters to 115200 baud 8N1.
- The pH and salinity sensors must be calibrated before use (three-point pH: 4.01, 6.86, 9.18; single-point salinity: 12.88 mS/cm). Copy the resulting calibration constants into the *firmware*.
- The enclosure used is rated IP66, which is lower than the IP67 target in the initial design.

## Team

Capstone Design Final Project in Computer Engineering, School of Electrical Engineering, Telkom University.

- Nathanael Liongky Pratama
- Mohamad Faisal Bashir
- Prasta Arya Seta

Supervisors: Dr. Purba Daru Kusuma, S.T., M.T. and Faisal Candrasyah Hasibuan, S.T., M.T.

Partner: Benua Seafood TKI

## License

All rights reserved