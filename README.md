# Smart Irrigation System

An Arduino-based automatic irrigation prototype that monitors soil moisture and switches a low-voltage water pump ON when the soil is dry and OFF when the soil is sufficiently moist.

> **Project type:** Engineering mini-project / Design Thinking  
> **Platform:** Arduino Uno or compatible board  
> **Language:** Arduino C++  
> **Core idea:** Water plants only when the soil moisture reading indicates that watering is needed.

## 1. Problem statement

Traditional irrigation may involve fixed watering schedules or manual checks. This can lead to unnecessary watering, wasted time, and inconsistent soil moisture.

**How might we develop an affordable automatic irrigation system that monitors soil moisture and supplies water to plants when required, helping reduce unnecessary water use and manual effort?**

## 2. Objectives

- Measure soil moisture using a sensor.
- Automatically control a low-voltage water pump.
- Reduce unnecessary watering compared with a fixed schedule.
- Build a low-cost prototype using commonly available components.
- Demonstrate a practical application of embedded systems in agriculture.

## 3. How it works

1. The soil-moisture sensor measures the soil condition.
2. Arduino reads the sensor's analog output.
3. The reading is compared with a calibrated threshold.
4. If the soil is dry, Arduino activates the relay and pump.
5. If the soil is moist enough, Arduino deactivates the relay and pump.

The supplied example assumes the sensor's analog reading **increases as the soil becomes drier**, and that the relay module is **active LOW**. Sensor modules and relay boards vary; calibrate and adjust the constants in the source code before use.

## 4. Hardware requirements

| Component | Quantity | Purpose |
|---|---:|---|
| Arduino Uno (or compatible board) | 1 | Reads sensor and controls pump |
| Analog soil-moisture sensor | 1 | Measures soil moisture |
| Single-channel relay module | 1 | Switches pump power |
| Low-voltage DC water pump | 1 | Moves water to the plant |
| Suitable DC power supply | 1 | Powers the pump |
| Jumper wires | As needed | Electrical connections |
| Tubing and water container | 1 each | Delivers and stores water |
| Breadboard (optional) | 1 | Prototyping connections |

## 5. Software requirements

- Arduino IDE
- Arduino board package for the selected board
- USB data cable
- No external Arduino libraries are required by the example sketch

## 6. Pin connections

| Module | Module pin | Arduino / supply |
|---|---|---|
| Moisture sensor | VCC | 5V (or the sensor's rated supply) |
| Moisture sensor | GND | GND |
| Moisture sensor | AO | A0 |
| Relay module | VCC | Supply specified by relay board |
| Relay module | GND | GND |
| Relay module | IN | D7 |

Connect the pump through the relay's **COM** and **NO** contacts using a separate, correctly rated low-voltage pump supply. Follow the relay and pump manufacturers' wiring diagrams. Do not power the pump from an Arduino GPIO pin.

See [`docs/wiring.md`](docs/wiring.md) for additional notes.

## 7. Repository structure

```text
smart-irrigation-system/
├── README.md
├── LICENSE
├── .gitignore
├── src/
│   └── smart_irrigation.ino
└── docs/
    ├── architecture.md
    ├── testing.md
    └── wiring.md
```

## 8. Uploading the code

1. Install and open Arduino IDE.
2. Open `src/smart_irrigation.ino`.
3. Connect the Arduino using a USB data cable.
4. Select the correct board and port.
5. Check the sensor's dry and wet readings in Serial Monitor.
6. Set `DRY_THRESHOLD` to a value between the observed readings.
7. Confirm the relay's ON/OFF logic with the pump disconnected.
8. Upload the sketch and test the complete setup.

## 9. Calibration

Do not assume one threshold works for every sensor or soil type.

- Record the analog reading with the probe in dry soil.
- Record the reading in adequately moist soil.
- Choose a threshold between those readings.
- If your sensor's readings decrease as soil gets drier, change the comparison in the sketch.
- Test several times before leaving the system unattended.

## 10. Expected outcome

| Soil condition | Expected action |
|---|---|
| Below the calibrated moisture level (dry) | Pump ON |
| At or above the calibrated moisture level (moist) | Pump OFF |

The actual readings and performance should be recorded during prototype testing. Do not claim measured water savings unless you have measured and documented them.

## 11. Limitations

- A single sensor represents only the area around its probe.
- Sensor readings depend on soil type, placement, and calibration.
- This basic version does not include internet or mobile-app monitoring.
- The prototype does not independently detect an empty water tank or a blocked pipe.

## 12. Future improvements

- Add multiple moisture sensors for larger plots.
- Add a tank-level sensor and dry-run protection.
- Add a rain sensor or weather-based control.
- Add solar power with an appropriately designed charging system.
- Add IoT monitoring and mobile notifications.
- Use drip irrigation to deliver water near plant roots.

## 13. Safety

- Use a low-voltage DC pump and a suitable, regulated power supply.
- Keep water away from the Arduino, relay board, connectors, and power supply.
- Never connect mains wiring to a breadboard or exposed student prototype.
- Check the relay contact rating and pump current before connecting them.
- Disconnect power before changing wiring.
- Use an enclosure and adult/faculty supervision for physical demonstrations.

## 14. Project team

- Student name: _Add your name_
- USN / Roll number: _Add your ID_
- Department: _Add department_
- College: _Add college_
- Guide: _Add faculty name_
- Academic year: _Add academic year_

## 15. License

This project is provided under the MIT License. See [`LICENSE`](LICENSE).
