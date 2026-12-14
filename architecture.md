# System architecture

## Functional flow

```text
Soil
  |
  v
Soil-moisture sensor
  |
  | Analog signal
  v
Arduino (A0)
  |
  | Compare reading with calibrated threshold
  v
Digital output (D7)
  |
  v
Relay module
  |
  v
Low-voltage DC pump
  |
  v
Water delivered to plant
```

## Main modules

- **Input:** Soil-moisture sensor produces an analog signal.
- **Controller:** Arduino reads the signal and makes a threshold-based decision.
- **Switching stage:** Relay isolates the controller signal from the pump switching circuit.
- **Output:** DC pump moves water through tubing.

## Design note

This is a basic threshold controller, not a precision soil-moisture measurement instrument. Sensor calibration and suitable placement are necessary.
