<div align="center">

# ESP32-FINGERS-LED

**Hand-tracking finger counter that lights up one LED per bent finger on an ESP32.**

Finger detection runs on your PC with **OpenCV + MediaPipe**, and the result is streamed over serial to an **ESP32** (flashed with **PlatformIO**), which drives 4 LEDs — index, middle, ring and pinky — each controlled independently, in real time.

[![Arduino](https://img.shields.io/badge/Arduino-00979C?logo=arduino&logoColor=white)](https://www.arduino.cc)
[![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?logo=platformio&logoColor=white)](https://platformio.org)
[![Platform](https://img.shields.io/badge/platform-ESP32-E7352C?logo=espressif&logoColor=white)](https://www.espressif.com)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-00A67D?logo=mediapipe&logoColor=white)](https://developers.google.com/mediapipe)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

[Features](#features) · [Hardware](#hardware) · [Wiring](#-wiring) · [Getting Started](#-getting-started) · [How It Works](#how-it-works) · [License](#license)

</div>

---

## Features

- ✋ **Real-time finger detection** — MediaPipe Hands tracks 21 hand landmarks from your webcam and detects which fingers are bent
- 💡 **One LED per finger** — index, middle, ring and pinky are controlled independently, so any combination works
- 🔌 **Auto serial port detection** — the Python app finds your ESP32 automatically (CP210x / CH340 / FTDI / native USB)
- 📦 **Compact protocol** — the state of all 4 fingers is bit-packed into a single byte and sent every frame
- 👀 **Live preview** — a camera window with the detected hand skeleton overlay; press `q` to quit

## How it works

```mermaid
flowchart LR
    A[Webcam] --> B["Python app<br>(OpenCV + MediaPipe)"]
    B -- "Serial @ 115200 baud<br>1 byte per frame" --> C["ESP32 firmware<br>(Arduino)"]
    C --> D["4x LED<br>index · middle · ring · pinky"]
```

1. The `python_app` captures your webcam feed, detects hand landmarks with MediaPipe Hands, and determines which fingers are bent.
2. Each frame, the finger states are packed into one byte and sent to the ESP32 over serial.
3. The ESP32 firmware unpacks the bits and switches the matching LED(s) on or off.

## Requirements

- **Python 3.11.x** — required, the MediaPipe version used here doesn't support newer Python versions
- **PlatformIO** — CLI, or the VS Code extension, to build and flash the firmware
- A webcam
- An ESP32 board connected via USB

## Hardware

- Any ESP32 dev board — the project was built and tested on a **DOIT ESP32 DEVKIT V1**. Using a different board? Just change the `board` field in `esp32_firmware/platformio.ini`
- 4x LED
- 4x 220 Ω resistor
- Breadboard + jumper wires

## 🔌 Wiring

Each LED is wired with its own 220 Ω current-limiting resistor between the GPIO pin and the LED anode; all LED cathodes share a common GND.

<table align="center">
  <thead>
    <tr>
      <th>Finger</th>
      <th>LED</th>
      <th>ESP32 pin</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Index</td>
      <td>D1</td>
      <td>GPIO13</td>
    </tr>
    <tr>
      <td>Middle</td>
      <td>D2</td>
      <td>GPIO12</td>
    </tr>
    <tr>
      <td>Ring</td>
      <td>D3</td>
      <td>GPIO14</td>
    </tr>
    <tr>
      <td>Pinky</td>
      <td>D4</td>
      <td>GPIO27</td>
    </tr>
  </tbody>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/schema-dark.png">
    <img src="assets/schema.png" alt="Circuit schematic" width="420">
  </picture>
</p>

## 🚀 Getting started

### 1. Clone the repository

```bash
git clone https://github.com/subarash-ii/esp32-fingers-led.git
cd esp32-fingers-led
```

### 2. Flash the ESP32 firmware

1. Install [PlatformIO](https://platformio.org/install) (CLI or the [VS Code extension](https://platformio.org/install/ide?install=vscode)).
2. Open the `esp32_firmware` folder as a PlatformIO project.
3. If you're not using a DOIT ESP32 DEVKIT V1, edit the `board` value in `esp32_firmware/platformio.ini` to match your board.
4. Connect the ESP32 via USB and build & upload:

```bash
cd esp32_firmware
pio run --target upload
```

5. Wire up the LEDs and resistors according to the [wiring table](#-wiring) and [schematic](assets/schema.png).

### 3. Run the Python application

1. Make sure Python **3.11** is installed:

```bash
python3.11 --version
```

2. Create and activate a virtual environment:

```bash
cd python_app
python3.11 -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Run the app:

```bash
python src/main.py
```

5. Point your webcam at your hand and start bending fingers — the corresponding LEDs on the ESP32 should light up. Press `q` in the camera window to quit.

> [!NOTE]
> On Windows the app opens the camera via DirectShow (`cv2.CAP_DSHOW`). On Linux or macOS you may need to remove that flag or replace it with the backend for your platform.

## ⚙️ Configuration

Tunable values in `python_app/src/main.py`:

| Parameter            | Default   | Description                                    |
|----------------------|-----------|------------------------------------------------|
| Camera index         | `0`       | Change if you have multiple webcams            |
| Serial baud rate     | `115200`  | Must match `monitor_speed` in `platformio.ini` |
| Detection confidence | `0.5`     | `min_detection_confidence` for MediaPipe Hands |
| Tracking confidence  | `0.5`     | `min_tracking_confidence` for MediaPipe Hands  |

## Protocol

One byte per frame, sent at 115200 baud. Each bit corresponds to one finger (`1` = bent, LED on):

| Bit | Value    | Finger | ESP32 GPIO |
|-----|----------|--------|------------|
| 3   | `0b1000` | Index  | 13         |
| 2   | `0b0100` | Middle | 12         |
| 1   | `0b0010` | Ring   | 14         |
| 0   | `0b0001` | Pinky  | 27         |

## Project structure

```
esp32-fingers-led/
├── assets/
│   ├── schema.png          # circuit schematic (light theme)
│   └── schema-dark.png     # circuit schematic (dark theme)
├── esp32_firmware/         # PlatformIO project (ESP32 firmware)
│   ├── src/
│   │   └── main.cpp
│   └── platformio.ini
├── python_app/             # PC-side hand tracking app
│   ├── src/
│   │   └── main.py
│   └── requirements.txt
├── LICENSE
└── README.md
```

## License

Distributed under the [MIT](./LICENSE) license.
