# Smart Candle Sensor

A design for a DIY Zigbee 3.0 sensor that watches a candle and tells your smart
home whether it is lit or out, so you can get an alert when one is left burning
at bedtime, for too long, or while nobody is home.

> [!IMPORTANT]
> **This is a design that has not been built yet.** The flame detection has been
> tested only on a computer, with simulated signals. The circuit, the Zigbee
> firmware and the pairing steps have not been tried on real hardware, so expect
> to adjust things if you build one.

> [!WARNING]
> This is a reminder, not a fire-safety device. Never leave candles unattended,
> and keep your smoke alarms working.

## Contents

- [Project status](#project-status)
- [How it works](#how-it-works)
- [Building one](#building-one)
- [Exposed entities](#exposed-entities)
- [Troubleshooting](#troubleshooting)
- [Repository layout](#repository-layout)
- [Contributing](#contributing)

## Project status

| Part | Status |
|---|---|
| Design and parts list | Done |
| Flame detection | Passes its [tests](#test-the-flame-detection) with simulated candles, sunlight and lamps |
| Circuit | Not built |
| Zigbee firmware | Written, not tried on a board |
| ZHA and Zigbee2MQTT | Not tested |
| Enclosure | Not designed |

## How it works

```mermaid
flowchart LR
  C([Candle]) -- near-infrared light --> P[Phototransistor<br>and filter]
  C -. heat .-> T[IR thermometer<br>optional]
  P --> E[ESP32-C6<br>flame detection]
  T -.-> E
  E -- Zigbee 3.0 --> Z[ZHA or<br>Zigbee2MQTT]
  Z --> H[Home Assistant]
```

- A **near-IR phototransistor** (with daylight filter) watches the flame. The
  firmware looks for both **brightness** and the characteristic **0.3–15 Hz
  flicker** of a flame, which rejects sunlight and mains-powered lamps.
- An optional **MLX90614 IR thermometer** measures the flame / jar glass
  temperature as a second opinion (any 2 of 3 signals ⇒ lit).
- An **ESP32-C6** reports the state over Zigbee as standard clusters, so it
  should work with **ZHA** directly and with **Zigbee2MQTT** through an external
  converter. It runs from USB power and also acts as a Zigbee router.

Full rationale, algorithm and alternatives: **[docs/design.md](docs/design.md)**.

## Building one

### Hardware (about US$15–25)

| Part | Example |
|---|---|
| MCU | Seeed Studio XIAO ESP32C6 |
| IR sensor | Vishay TEFT4300 phototransistor + 22 kΩ, 10 kΩ, 1 µF |
| Thermometer (optional) | MLX90614ESF-**DCI** (5° FOV) / GY-906-DCI |
| Power | Any USB-C 5 V supply |

See [hardware/wiring.md](hardware/wiring.md) for the schematic and mounting
(sensor 20–40 cm from the candle, aimed at the flame, never above it).

### Firmware

1. Arduino IDE with **esp32 by Espressif** core **≥ 3.2**.
2. Library: **Adafruit MLX90614** (or set `USE_MLX90614 0` in `config.h`).
3. Tools menu:
   - Board: `XIAO_ESP32C6`
   - Zigbee mode: `Zigbee ZCZR (coordinator/router)`
   - Partition scheme: `Zigbee ZCZR 4MB with spiffs`
4. Open `firmware/candle_sensor/candle_sensor.ino` and upload.

Or with `arduino-cli`:

```sh
arduino-cli compile --upload -p /dev/ttyACM0 \
  --fqbn esp32:esp32:XIAO_ESP32C6:ZigbeeMode=zczr,PartitionScheme=zigbee_zczr \
  firmware/candle_sensor
```

### Test the flame detection

No hardware needed, only a C++ compiler:

```sh
make -C firmware/test
```

### Pair and calibrate

1. Enable pairing in ZHA / Zigbee2MQTT, then power the sensor. The LED blinks
   while joining.
2. With the candle **unlit** and the sensor in place, hold **BOOT** for ~2 s to
   store the dark baseline (LED blinks 3×).
3. Light the candle — within a few seconds the LED turns on and the
   *flame* entity turns **on**.

Hold BOOT for more than 8 s to leave the network. The button works only once the
sensor has joined, not while it is still searching.

## Exposed entities

| Entity | Cluster (endpoint) | Notes |
|---|---|---|
| Flame (binary) | Binary Input (10) | `on` = lit |
| Flame intensity (%) | Analog Input (11) | Relative IR brightness |
| Temperature (°C) | Temperature Measurement (12) | IR thermometer, if fitted |

Zigbee2MQTT: copy `integrations/zigbee2mqtt/candle_sensor.mjs` into your Z2M
`external_converters/` folder and restart.

Home Assistant automation examples:
[integrations/home-assistant/automations.yaml](integrations/home-assistant/automations.yaml).

## Troubleshooting

Nobody has built one yet, so these come from reading the firmware.

**The LED keeps blinking.** The sensor is still looking for a network. Check that
pairing is on, that the coordinator is in range, and that you uploaded with the
**Zigbee ZCZR** mode and partition scheme.

**It never says the candle is lit.** Set `DEBUG_CSV 1` in `config.h`, upload again
and open the Serial Plotter. If the level hardly moves when you light the candle,
move the sensor closer or use a larger R1; see
[Choosing R1](hardware/wiring.md#choosing-r1).

**It says lit when there is no candle.** Store the dark baseline again with the
candle out and the room as it usually is.

**There is no temperature.** The thermometer is optional. If one is fitted, check
its SDA and SCL wires and that `USE_MLX90614` is `1`.

## Repository layout

```text
docs/design.md                         Design document
hardware/bom.csv                       Bill of materials
hardware/wiring.md                     Schematic, pinout, mounting
firmware/candle_sensor/                Arduino sketch (ESP32-C6)
  candle_sensor.ino                    Zigbee device + sampling loop
  FlameDetector.h                      Detection algorithm (portable)
  config.h                             Pins, timings, options
firmware/test/                         Host unit tests for FlameDetector
integrations/zigbee2mqtt/              Z2M external converter
integrations/home-assistant/           Example automations
```

## Contributing

If you build one, please [open an issue](https://github.com/nict41/Smart-candle-sensor/issues)
and say how it went. Readings from a real candle, taken with `DEBUG_CSV 1`, would
help most. [CONTRIBUTING.md](CONTRIBUTING.md) lists what to include, and how to test
firmware changes.

## License

[MIT](LICENSE)
