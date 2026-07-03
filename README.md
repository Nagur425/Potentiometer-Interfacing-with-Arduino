# Analog Sensor Reader using Arduino

Reads analog sensor values (e.g., potentiometer, LDR, or similar) via pin A0 and prints them to the Serial Monitor in real time.

## Components
- Arduino Uno
- Analog sensor (potentiometer / LDR / etc.)
- Jumper wires

## Pin Connections
| Sensor Pin | Arduino Pin |
|------------|-------------|
| Signal     | A0          |
| VCC        | 5V          |
| GND        | GND         |

## How It Works
1. Initializes Serial communication at 9600 baud
2. Continuously reads analog value from pin A0
3. Prints the value to Serial Monitor
4. Repeats every 500ms

## Code Summary
Uses `analogRead()` to capture sensor data (range 0–1023) and `Serial.println()` to display it.

## Simulation
Built and tested on [Wokwi](https://wokwi.com).

## Usage
1. Open `sketch.ino` in Arduino IDE or Wokwi
2. Connect sensor to A0 as shown above
3. Upload code
4. Open Serial Monitor (9600 baud) to view readings

## Author
Nagur425
