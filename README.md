<div align="center">

# TeleEmpuxo

**Real-time thrust telemetry for rocket motor tests.**<br>
An ESP32 reads a load cell, a desktop app records the burn, and OBS overlays put the numbers on the live stream.

[![License: MIT](https://img.shields.io/badge/license-MIT-ff5252)](LICENSE)
![ESP32](https://img.shields.io/badge/ESP32-HX711-e7352c?logo=espressif&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?logo=python&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-50%20Hz-00b8d4)
![OBS](https://img.shields.io/badge/OBS-overlays-302e31?logo=obsstudio)

[Leia em português](README.pt-BR.md) · [Full manual (pt-BR)](docs/MANUAL.md)

<img src="docs/images/app.png" alt="Desktop app during a burn, with the thrust curve, peak, impulse and event log" width="100%">

<sub>Images on this page were made with a simulated ESP32, not a real motor test.</sub>

</div>

## Why it exists

A static test tells you what a rocket motor really delivers: peak, average thrust, impulse and burn time. TeleEmpuxo measures it with low-cost parts, keeps the raw data and lets the operator run everything from a distance.

## Features

| | |
|---|---|
| 📈 **Live measurement** | Force, peak, impulse and burn time, sent by the ESP32 at up to 50 Hz. |
| 🔥 **Burn detection** | Start and end are detected by a 2.0 N threshold. The session only closes when the operator says so. |
| ⚖️ **Drift compensation** | Linear regression estimates and removes load cell drift while idle. |
| 🎯 **Assisted calibration** | Calibrate the load cell from the app with a known weight. |
| 🚀 **Mission mode** | GO/NO-GO checklist and countdown with hold, resume and scrub. |
| 🎥 **OBS overlays** | A full HUD and a compact one, served by the app itself. |
| 💾 **Records** | CSV with every sample and an automatic PNG chart for each session. |
| 🚦 **Safety signals** | Status LEDs on the ESP32 and a cooldown warning after each burn. |

<table>
<tr>
<td width="70%"><img src="docs/images/overlay.png" alt="Full OBS overlay with gauge, chart, peak and burn time"></td>
<td width="30%"><img src="docs/images/overlay-mini.png" alt="Compact OBS overlay"></td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
  A[Load cell] --> B[HX711]
  B --> C[ESP32<br>filter + LEDs]
  C -- "WebSocket :8765" --> D[Desktop app<br>drift, burn detection, impulse]
  D -- "WebSocket :8766" --> E[OBS overlays<br>served on :8080]
  D --> F[CSV + PNG]
```

## Getting started

**1. Hardware.** ESP32, HX711 module, load cell (5 to 50 kg) and two LEDs.

| ESP32 | Connects to |
|---|---|
| GPIO 15 / GPIO 5 | HX711 DOUT / SCK |
| GPIO 18 / GPIO 19 | Yellow LED (status) / red LED (burn) |
| GPIO 0 | BOOT button, opens the Wi-Fi portal |

**2. Firmware.** Flash [`esp32_telemetria.ino`](esp32_telemetria/esp32_telemetria.ino) with the Arduino IDE. Libraries: HX711 (Bogdan Necula), WebSockets (Markus Sattler), WiFiManager (tzapu) and ArduinoJson. On first boot, use the setup portal to enter your Wi-Fi and the computer's IP.

**3. App.**

```bash
pip install -r requirements.txt
python telemetria_app.py
```

**4. OBS.** Add a browser source with `http://localhost:8080/overlay.html?max=40`, where `max` is the full scale in newtons.

The [manual](docs/MANUAL.md) covers calibration, the test procedure, every overlay parameter and troubleshooting.

## Reading a test

<img src="docs/images/plot.png" alt="Automatic chart with the thrust curve and its rate of change" width="100%">

The chart shows the thrust curve and its rate of change, plus total impulse, average force, peak and burn time.

<details>
<summary><b>Project structure</b></summary>

```
telemetria_app.py    desktop app, WebSocket and HTTP servers
overlay.html         full OBS overlay
overlay_mini.html    compact OBS overlay
esp32_telemetria/    ESP32 firmware
docs/                manual and images
```
</details>

## Safety

Rocket motors can fail violently. Keep everyone outside the risk area before arming, operate from a distance and wait for the cooldown before approaching. A red LED that is off does not prove the motor is safe.

## Known limitations

- There is no automated test suite yet.
- The app's servers have no authentication and accept connections from the local network. Use a trusted network and do not expose the ports to the internet.
- The interface is in Portuguese.

## License

[MIT](LICENSE).
