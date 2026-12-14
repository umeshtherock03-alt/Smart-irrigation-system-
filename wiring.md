# Wiring and connection guide

## Sensor to Arduino

| Sensor pin | Arduino Uno |
|---|---|
| VCC | 5V, if supported by the sensor |
| GND | GND |
| AO | A0 |

Use the sensor manufacturer's rated supply voltage. Some sensor boards support 3.3 V only.

## Relay control to Arduino

| Relay pin | Connection |
|---|---|
| VCC | Relay board's specified supply |
| GND | GND |
| IN | D7 |

Some relay boards are active LOW and others active HIGH. Confirm the board's behavior before connecting the pump.

## Pump power circuit

Use the relay's COM and NO terminals to switch one conductor of a separate, correctly rated low-voltage DC pump supply. Follow the relay module and pump documentation for the exact terminal arrangement and current rating.

**Safety:** Do not connect the pump to an Arduino I/O pin. Do not use exposed mains wiring. Keep all electronics dry and disconnect power before modifying the circuit.
