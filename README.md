<p align="center">
  <img src="./assets/telemetry-banner.svg" alt="SafeVel ESP32 Accident-Detection Telemetry Firmware" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCU-ESP32_DevKit-b45309?style=flat-square&logo=espressif&logoColor=white" alt="ESP32" />
  <img src="https://img.shields.io/badge/Build-PlatformIO-f97316?style=flat-square&logo=platformio&logoColor=white" alt="PlatformIO" />
  <img src="https://img.shields.io/badge/Language-C%2B%2B_%2F_Arduino-0ea5e9?style=flat-square" alt="C++" />
  <img src="https://img.shields.io/badge/Status-Educational_Prototype-dc2626?style=flat-square" alt="Prototype" />
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=flat-square" alt="MIT" />
</p>

> **Safety Notice:** SafeVel is strictly an **educational prototype**, **not** a certified automotive safety device, crash detector, or emergency dispatch system. It **never** contacts police, ambulances, or emergency services automatically. Outbound alerts are **disabled by default** (`SMS_ENABLED = false`, `CAMERA_HTTP_ENABLED = false`) and may only be sent to consenting trusted contacts, prefixed with `SAFEVEL TEST/PROTOTYPE ALERT`.

---

## Hardware & Bus Architecture

```mermaid
flowchart LR
    subgraph SENSORS["Inputs & Sensors"]
        IMU["<b>MPU6050</b><br/>3-axis Accel + Gyro<br/>Addr: 0x68"]
        GPS["<b>NEO-6M GPS</b><br/>9600 baud UART"]
        BTN["<b>SOS Button</b><br/>10k pull-down<br/>(GPIO34 input-only)"]
    end

    subgraph MCU["Main Controller — ESP32 DevKit (src/main.cpp)"]
        DET["detection_engine.h<br/>Threshold Heuristic"]
        LOG["sd_logger.h<br/>CSV Formatter"]
        SMS["sms_alert.h<br/>Cooldown + Trusted List"]
        CAMB["camera_bridge.h<br/>Optional HTTP Trigger"]
    end

    subgraph OUTPUTS["Storage & Alert Peripherals"]
        SD["<b>microSD Module</b><br/>/safevel_events.csv"]
        BUZ["<b>Active Buzzer</b><br/>Transistor driver"]
        GSM["<b>SIM800L GSM</b><br/>Separate 3.7–4.2V / 2A"]
        ECAM["<b>AI Thinker ESP32-CAM</b><br/>Own SD_MMC card<br/>GET /capture"]
    end

    IMU -->|"I2C (GPIO21/22)"| DET
    GPS -->|"UART2 (GPIO16/17)"| LOG
    BTN -->|"Digital (GPIO34)"| DET
    DET --> LOG & SMS & BUZ
    DET -.->|"If CAMERA_HTTP_ENABLED"| CAMB
    LOG -->|"SPI (CS:5 SCK:18 MISO:19 MOSI:23)"| SD
    SMS -->|"UART (GPIO26/27)"| GSM
    CAMB -.->|"Wi-Fi HTTP (optional)"| ECAM
```

---

## Detection & Alert State Flow

```mermaid
stateDiagram-v2
    [*] --> Monitoring
    Monitoring --> ImpactCheck : Sample MPU6050 & SOS GPIO34
    ImpactCheck --> Monitoring : Below thresholds
    ImpactCheck --> HighAlert : G >= 5.5 OR SOS pressed
    ImpactCheck --> ModerateAlert : G >= 3.0 OR Gyro >= 280 dps
    ModerateAlert --> CooldownCheck
    HighAlert --> CooldownCheck
    CooldownCheck --> LogEvent : Always write /safevel_events.csv
    LogEvent --> SoundBuzzer
    SoundBuzzer --> CameraTrigger : Only if CAMERA_HTTP_ENABLED=true
    CameraTrigger --> SendSMS : Only if SMS_ENABLED=true & >=60s cooldown
    SendSMS --> Monitoring
```

### Default Thresholds (`src/config.h`)

| Constant | Default | Purpose |
| :--- | :--- | :--- |
| `IMPACT_G_THRESHOLD` | `3.0f` | Baseline impact trigger (g-force) |
| `HIGH_SEVERITY_G_THRESHOLD` | `5.5f` | Elevated severity classification |
| `GYRO_THRESHOLD_DPS` | `280.0f` | Rotational spike trigger (°/s) |
| `ALERT_COOLDOWN_MS` | `60000UL` | Minimum 60 s gap between alerts |
| `GPS_FIX_STALE_MS` | `15000UL` | Marks GPS coordinates stale after 15 s |
| `SMS_ENABLED` | `false` | Safe default — no outbound GSM traffic |
| `CAMERA_HTTP_ENABLED` | `false` | Safe default — no Wi-Fi capture calls |

---

## Pinout Reference (Main ESP32 DevKit)

| Peripheral | ESP32 Pins | Electrical Requirement |
| :--- | :--- | :--- |
| **MPU6050** | `GPIO21` SDA · `GPIO22` SCL · `3.3V` · `GND` | 3.3V-safe breakout (`0x68`) |
| **NEO-6M GPS** | `GPIO16` RX ← TX · `GPIO17` TX → RX · `GND` | 9600 baud; verify module supply rating |
| **SIM800L GSM** | `GPIO26` RX ← TX · `GPIO27` TX → RX · common `GND` | **Dedicated 3.7–4.2V / 2A supply** + 470–1000µF cap + level shifter |
| **microSD (SPI)** | `CS 5` · `SCK 18` · `MISO 19` · `MOSI 23` · `3.3V` | 3.3V-compatible SPI adapter |
| **SOS Button** | `GPIO34` → `3.3V`, `10kΩ` → `GND` | Input-only pin (no internal pull resistor) |
| **Active Buzzer** | `GPIO25` → transistor driver → `GND` | Never drive high-current buzzers directly |

> Read [`docs/WIRING.md`](docs/WIRING.md) **before** applying power. All boards must share a common ground.

---

## Build, Flash & Test

### 1. PlatformIO (Primary Workflow)
```powershell
pio run
pio run -t upload
pio device monitor -b 115200
```
Library dependencies managed by `platformio.ini`: `adafruit/Adafruit MPU6050 @ ^2.2.6` and `mikalhart/TinyGPSPlus @ ^1.1.0`.

### 2. Optional ESP32-CAM Evidence Node
Flash `camera_node/camera_node.ino` separately to an **AI Thinker ESP32-CAM** (uses `SD_MMC` 1-bit mode on its own card). Confirm `/health` and `/capture` over local Wi-Fi, then set `CAMERA_HTTP_ENABLED = true` and `CAMERA_CAPTURE_URL` in `src/config.h`.

### 3. Host Logic Tests
```powershell
powershell -ExecutionPolicy Bypass -File tests/run_host_tests.ps1
```
Follow [`docs/TEST_PLAN.md`](docs/TEST_PLAN.md) for safe bench testing.

---

## Firmware Modules

```text
├── platformio.ini             # esp32dev / Arduino build config
├── camera_node/
│   └── camera_node.ino        # Separate AI Thinker ESP32-CAM HTTP node
├── src/
│   ├── main.cpp               # Cooperative main loop
│   ├── config.h               # Thresholds, safe defaults, contact slots
│   ├── sensor_types.h         # Shared telemetry structs
│   ├── imu_service.h          # MPU6050 I2C reader
│   ├── gps_service.h          # TinyGPSPlus UART parser
│   ├── detection_engine.h     # Deterministic threshold heuristic
│   ├── sd_logger.h            # /safevel_events.csv writer
│   ├── sms_alert.h            # SIM800L AT-command sender
│   └── camera_bridge.h        # Optional HTTP GET /capture client
├── tests/                     # Deterministic host C++ tests
└── docs/                      # WIRING.md and TEST_PLAN.md
```

---

## Known Limitations

- SMS sending is best-effort (no delivery-report parsing or retry queue).
- Threshold logic cannot infer injuries, confirm collisions, or reliably filter potholes.
- No cloud backend, TLS encryption, authentication, or OTA updates.
- Never commit real Wi-Fi credentials or phone numbers in `src/config.h`.
- Physical hardware verification, GSM delivery, and vehicle mounting have not been certified in this repository.
